# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- **Họ và tên:** Nguyễn Thành Liêm
- **MSSV:** 2A202603358
- **Lớp:** K5-L3/L4-Track 2
- **Repo bài nộp:** https://github.com/Liemt0165/K5-L3L4-Track2-DAY19-NguyenThanhLiem-2A202603358-Lakehouse-AI-Data
- **Commit được nộp:** `9ac40f1` (`9ac40f10fe8bfa540cb08cb3af8e8d983cf73fd0` — commit code & log kiểm thử; commit kế tiếp cập nhật trường này trong báo cáo)
- **Python, hệ điều hành và phiên bản dependency thực tế:**
  - Hệ điều hành: Windows (`win32`)
  - Python (`.venv`): `Python 3.12.7`
  - Dependencies: `pytest==8.4.2`, `numpy==2.0.2` (theo [`lab/config/requirements.txt`](../../lab/config/requirements.txt))
  - Kiểm tra tính toàn vẹn (`python lab/tools/check_frozen.py`): `FROZEN OK: 17/17 protected files match.`

## 2. Tóm tắt cách làm

Trong Lab 19, tôi đã hoàn thiện đủ **5 milestone core (CP1–CP5, `TODO 1–6`)** và **phần mở rộng Stretch S1 (`TODO 7`)** trong [`lab/src/template.py`](../../lab/src/template.py) trên bộ dữ liệu tổng hợp LogiX-VN:

1. **Ghim Run Manifest & Time Travel (M1):** Tạo `run_manifest.json` ghim `snapshot_id` cùng `model_id`, `dimension`, `prompt_version`, `index_version`, sau đó truy vấn ngược snapshot v1 sau khi bảng đã cập nhật lên v2 mà không làm rollback con trỏ snapshot hiện tại.
2. **Phân tách Direct Path vs. Catalog (M2):** Kiểm chứng đọc trực tiếp qua đường dẫn metadata (`DirectPathTableReader`) là chỉ đọc (chặn ghi), còn mọi thao tác ghi atomic phải đi qua `LocalIcebergCatalog`.
3. **Xóa logic và xóa vật lý 3 pha (M3):** Theo dõi vòng đời dữ liệu thu hồi qua `logical_delete` → `expire_snapshots(keep_last=1)` → `remove_orphan_files()`.
4. **Re-embed gia tăng & Phân vùng (M4, M5, S1):** Lọc những chunk cần nhúng lại theo khóa `(chunk_hash, model_id, dimension)` để giữ song song vector 64d và 128d khi cutover; áp dụng `bucket(4, depot_id)` + `truncate(2, region)` để bỏ qua file ngay ở tầng Manifest; và nâng cấp bảng v2 → v3 để quan sát `_row_id` cùng sidecar JSON mô phỏng Puffin Deletion Vector.

**Giới hạn mô phỏng:** Engine [`lakehouse_engine.py`](../../lab/src/lakehouse_engine.py) lưu metadata/manifest bằng JSON và dữ liệu bằng JSONL (không phải file Iceberg/Parquet/Puffin nhị phân chuẩn để DuckDB hay Spark đọc trực tiếp); `bucket_transform` dùng MD5 thay cho Murmur3; và `DeterministicMrlEmbedder` là test double tạo vector xác định từ SHA-256 token để kiểm số lần gọi chứ không chạy model `Qwen3-Embedding-0.6B` thật.

## 3. Kết quả và bằng chứng

- **Code bài làm:** [`lab/src/template.py`](../../lab/src/template.py) (`TODO 1`–`7`)
- **Log & manifest đã lưu:**
  - Core autograder: [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt) (`8 passed, 2 deselected in 1.48s`)
  - Edge cases & FROZEN: [`lab/results/pytest-edge.txt`](../../lab/results/pytest-edge.txt) (`20 passed in 5.36s`)
  - Stretch S1: [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt) (`2 passed, 8 deselected in 0.59s`)
  - Run manifest (M1): [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json)

### M1 — Time Travel và Run Manifest

- **Hàm triển khai:** `build_run_manifest`, `run_time_travel_proof` trong [`lab/src/template.py`](../../lab/src/template.py)
- **Lệnh kiểm tra:**
  - `.\.venv\Scripts\python.exe lab\tools\test_lab.py lab\tests\autograder -v -m "not stretch"` → `test_m1_run_manifest_pins_snapshot_model_prompt_and_index` & `test_m1_time_travel_reconstructs_v1_from_manifest_without_rollback` **PASSED** (xem [`pytest-core.txt`](../../lab/results/pytest-core.txt))
- **Bằng chứng & số liệu quan sát được:**
  - Manifest lưu tại [`run_manifest.json`](../../lab/results/run_manifest.json): `run_id = "run-20261202-1610-001"`, `table = "logix.policy_chunks"`, `snapshot_id = 1001`, `model_id = "Qwen3-Embedding-0.6B-LocalZeroKey"`, `dimension = 64`, `prompt_version = "ops-assistant-v2.3"`, `index_version = "cosine-mrl64-v1"`.
  - `snap_v1 = 1001`, `snap_v2 = 1002`, `current_snapshot_after_time_travel = 1002`, `read_did_not_rollback = True`.
  - `historical_cod_text` (snapshot `1001`): chứa `1.5%` (`"Chinh sach thu ho COD LogiX-VN v1: Phi dich vu COD ap dung la 1.5% gia tri don hang tai 12 buu cuc Ha Noi."`).
  - `latest_cod_text` (snapshot `1002`): chứa `2.0%` (`"Chinh sach thu ho COD LogiX-VN v2: Phi dich vu COD cap nhat thanh 2.0% gia tri don hang ap dung tu thang 12/2026."`).
  - `historical_chunk_hashes`: đủ `8` SHA-256 hash của corpus v1.
- **Giải thích:**
  - Chỉ lưu `snapshot_id` (`1001`) mới tái lập được tập văn bản đầu vào (`1.5%`), nhưng để tái lập đúng hoàn toàn một lượt chạy RAG cũ cần ghim đồng bộ cả `model_id`, `dimension` (`64`), `prompt_version` và `index_version` trong `run_manifest.json`.
  - Lệnh `table.read_rows(snapshot_id=1001)` chỉ đọc `manifest-list` gắn với snapshot `1001` ở chế độ chỉ đọc và không tạo catalog commit mới, nên `current-snapshot-id` vẫn giữ nguyên ở `1002` (`2.0%`) — khác với `rollback_to_snapshot` vốn ghi một metadata version mới để đổi con trỏ snapshot hiện tại.

### M2 — Direct Path và Catalog

- **Hàm triển khai:** `run_direct_vs_catalog_drill` trong [`lab/src/template.py`](../../lab/src/template.py)
- **Lệnh kiểm tra:**
  - `.\.venv\Scripts\python.exe lab\tools\test_lab.py lab\tests\autograder -v -m "not stretch"` → `test_m2_direct_path_blocks_writes_and_catalog_commits_atomically` **PASSED** (xem [`pytest-core.txt`](../../lab/results/pytest-core.txt))
- **Bằng chứng & số liệu quan sát được:**
  - `direct_read_count = 8`
  - `direct_write_blocked = True` (`DirectPathTableReader.write_rows(...)` ném `PermissionError`)
  - `catalog_count_after_write = 9`
  - `catalog_snapshot_advanced = True`
- **Giải thích:**
  - `DirectPathTableReader` mở trực tiếp tệp `metadata_path` để đọc dữ liệu (tương tự `iceberg_scan(path)`), không đi qua cơ chế khóa và kiểm soát phiên bản nên mọi thao tác ghi đều bị chặn để tránh xung đột làm hỏng bảng.
  - Ngược lại, `LocalIcebergCatalog` đóng vai trò Control Plane: giữ khóa writer (`_catalog_lock`), kiểm tra `expected_version` qua `compare_and_swap` (optimistic concurrency control) và thay con trỏ `catalog.json` nguyên tử bằng `os.replace`, nhờ đó ghi thêm dòng thứ 9 an toàn và tăng snapshot lên `1002`.

### M3 — Delete-But-Still-There

- **Hàm triển khai:** `run_delete_but_still_there_drill` trong [`lab/src/template.py`](../../lab/src/template.py)
- **Lệnh kiểm tra:**
  - `.\.venv\Scripts\python.exe lab\tools\test_lab.py lab\tests\autograder -v -m "not stretch"` → `test_m3_logical_delete_hides_from_latest_but_keeps_prior_snapshot_and_file` & `test_m3_expire_snapshots_and_orphan_cleanup_physically_purge_recalled_file` **PASSED** (xem [`pytest-core.txt`](../../lab/results/pytest-core.txt))
- **Bằng chứng & số liệu quan sát được:**
  - Sau `logical_delete(["CHUNK-RECALL-01"])`: `present_in_latest = False`, `present_in_prior_snapshot = True`, `physical_file_exists_after_delete = True`.
  - Sau `expire_snapshots(keep_last=1)`: `prior_snapshot_readable_after_expire = False` (đọc snapshot cũ ném `KeyError`), `physical_file_exists_after_expire_before_orphan = True`.
  - Sau `remove_orphan_files()`: `physical_file_exists_after_orphan_cleanup = False`, `removed_orphan_files` chứa file dữ liệu của chunk thu hồi (ví dụ `data/part-f078a677d4.jsonl` trong lượt chạy kiểm tra).
- **Giải thích:**
  - **Pha 1 (`logical_delete`):** Tạo snapshot mới không còn tham chiếu `CHUNK-RECALL-01` nên truy vấn latest không còn thấy dòng này, nhưng snapshot trước đó vẫn giữ tham chiếu và file `data/part-*.jsonl` vẫn nằm nguyên trên đĩa.
  - **Pha 2 (`expire_snapshots(keep_last=1)`):** Gỡ các snapshot cũ khỏi `metadata["snapshots"]`, làm API đọc snapshot cũ qua Catalog bị từ chối (`KeyError`), nhưng file vật lý vẫn chưa bị xóa.
  - **Pha 3 (`remove_orphan_files()`):** Quét các snapshot còn sống để xác định các file không còn được tham chiếu và `unlink()` khỏi ổ đĩa — lúc này dữ liệu thu hồi mới bị xóa vật lý hoàn toàn (quan trọng khi xử lý dữ liệu nhạy cảm/PII).

### M4 — Hash-Keyed Incremental Re-Embed

- **Hàm triển khai:** `reembed_incremental` (và `run_hash_keyed_reembed_drill`) trong [`lab/src/template.py`](../../lab/src/template.py)
- **Lệnh kiểm tra:**
  - `.\.venv\Scripts\python.exe lab\tools\test_lab.py lab\tests\autograder -v -m "not stretch"` → `test_m4_incremental_reembed_only_embeds_changed_content_hashes` & `test_m4_vector_coexistence_preserves_old_and_new_mrl_dimensions` **PASSED** (xem [`pytest-core.txt`](../../lab/results/pytest-core.txt))
- **Bằng chứng & số liệu quan sát được:**
  - `initial_embed_calls = 8` (v1, `dimension=64`)
  - `incremental_embed_calls = 2` (v2, `dimension=64` — chỉ 2 chunks đổi hash thuộc `POL-COD-01`)
  - `cutover_dim128_calls = 8` (v2, `dimension=128`)
  - `total_embedding_rows = 18` (`8 + 2 + 8`)
  - `has_both_dim64_and_dim128 = True`
- **Giải thích:**
  - Dùng khóa tổng hợp `(chunk_hash, model_id, dimension)` để kiểm tra các embedding đã có: khi cập nhật corpus v1 → v2 chỉ `2/8` chunks thuộc `POL-COD-01` đổi SHA-256 nên `reembed_incremental` bỏ qua 6 chunks giữ nguyên nội dung và chỉ gọi `embedder.embed` đúng `2` lần.
  - Vì giữ nguyên toàn bộ `existing_embeddings` theo dạng append-only, khi nâng chiều MRL từ `64` lên `128`, 8 vector `128d` mới được thêm vào bên cạnh `10` dòng `64d` cũ (`8 + 2 + 8 = 18` dòng), giúp tồn tại song song hai tập vector để cutover an toàn và có thể rollback nếu cần.

### M5 — Partition Pruning

- **Hàm triển khai:** `run_partition_pruning_drill` trong [`lab/src/template.py`](../../lab/src/template.py)
- **Lệnh kiểm tra:**
  - `.\.venv\Scripts\python.exe lab\tools\test_lab.py lab\tests\autograder -v -m "not stretch"` → `test_m5_partition_pruning_skips_non_matching_depot_and_region_files` **PASSED** (xem [`pytest-core.txt`](../../lab/results/pytest-core.txt))
- **Bằng chứng & số liệu quan sát được:**
  - Tạo 4 file theo 4 bưu cục (`HN-CG`, `HN-DD`, `SG-Q1`, `DN-HC`) với `partition_spec={"depot_buckets": 4, "region_truncate": 2}`.
  - Khi lọc `region_prefix="HN"`, `depot_id="HN-CG"`:
    - `total_files = 4`
    - `files_scanned = 1`
    - `files_pruned = 3`
    - `matched_chunk_ids = ["CHUNK-COD-01A", "CHUNK-COD-01B"]`
- **Giải thích:**
  - Khi ghi riêng từng nhóm bưu cục, mỗi manifest lưu sẵn thống kê `depot_buckets` (từ `bucket(4, depot_id)`) và `region_prefixes` (từ `truncate(2, region)`).
  - Khi truy vấn lọc `region_prefix="HN"` và `depot_id="HN-CG"`, `explain_pruning` xác định bucket mục tiêu là `1` và prefix `"HN"`. Nhờ đó tầng Manifest loại bỏ ngay `3/4` file (`SG-Q1` và `DN-HC` khác cả prefix lẫn bucket; `HN-DD` cùng prefix `"HN"` nhưng khác bucket `0 != 1`) trước khi đọc dữ liệu, chỉ quét đúng `1` file của `HN-CG`.

### Stretch S1: v2→v3 (tùy chọn, +5)

- **Hàm triển khai:** `run_v2_to_v3_upgrade_drill` trong [`lab/src/template.py`](../../lab/src/template.py)
- **Lệnh kiểm tra:**
  - `.\.venv\Scripts\python.exe lab\tools\test_lab.py lab\tests\autograder -v -m stretch` → `test_s1_iceberg_v2_to_v3_upgrade_creates_puffin_dv_and_preserves_time_travel` & `test_s1_v2_and_v3_time_travel_diff_matches_deleted_chunk` **PASSED** (xem [`pytest-stretch.txt`](../../lab/results/pytest-stretch.txt))
- **Bằng chứng & số liệu quan sát được:**
  - `format_version_after_upgrade = 3`
  - `v2_snapshot_count = 8`, `v3_snapshot_count = 7`
  - `puffin_dv_created = True` (tạo sidecar JSON `puffin/dv-*.json` mô phỏng deletion vector với `"format": "iceberg-v3-puffin-dv"` và `"deleted_row_ids": [8]`)
  - `row_ids_present = True` (các dòng mang `_row_id`)
- **Giải thích:**
  - Sau `upgrade_to_v3()`, bảng nâng lên `format-version: 3` và bật theo dõi row lineage (`_row_id`). Khi gọi `logical_delete(["CHUNK-SLA-04B"])`, thay vì ghi positional delete JSONL như v2, engine ghi sidecar JSON `puffin/dv-*.json` lưu `deleted_row_ids: [8]` mô phỏng Puffin Deletion Vector, đồng thời vẫn đọc song song được snapshot cũ (8 dòng) và snapshot mới (7 dòng mang `_row_id`). Sidecar JSON này chỉ là mô phỏng giáo dục, không phải định dạng Puffin binary chuẩn.

## 4. Quyết định kỹ thuật

- **Quyết định chọn:** Sử dụng khóa tổng hợp 3 thành phần `(chunk_hash, model_id, dimension)` kết hợp giữ nguyên các dòng cũ (`output = list(existing_embeddings)`) trong `reembed_incremental`.
- **Đầu vào / đầu ra:** Đầu vào là danh sách chunks đã gắn `chunk_hash`, danh sách `existing_embeddings`, `embedder`, `model_id` và `dimension`; đầu ra là danh sách hợp nhất chứa cả các bản ghi vector cũ và những bản ghi mới được nhúng cho các khóa chưa tồn tại.
- **Đánh đổi:** Tốn thêm dung lượng lưu trữ khi giữ song song nhiều cấu hình vector trong giai đoạn chuyển đổi (`18` dòng thay vì chỉ giữ `8` dòng mới nhất), nhưng đổi lại giảm mạnh chi phí re-embed khi dữ liệu chỉ sửa cục bộ (`2/8` lần gọi khi v1 → v2) và đảm bảo cutover/rollback không gián đoạn khi nâng chiều MRL `64 → 128`.
- **Phân biệt Production vs. Mô phỏng:** Trong môi trường production sử dụng Iceberg REST Catalog, dữ liệu Parquet, file Puffin binary và query engine thật (như DuckDB Iceberg trong [`iceberg_duckdb_reference.sql`](../../docs/references/duckdb/iceberg_duckdb_reference.sql)) cùng model embedding thật; còn trong Lab 19 dùng `LocalIcebergCatalog` với JSON/JSONL + `os.replace`, `bucket` bằng MD5 và `DeterministicMrlEmbedder` bằng SHA-256 token hash để kiểm soát chính xác hành vi và số lần gọi cục bộ.

## 5. Khó khăn và cách xử lý

- **Lỗi gặp phải:** Khi chạy `python -m venv .venv` và `pip install -r lab/config/requirements.txt` bằng `python` mặc định của máy (`Python 3.14.9`), gói `numpy==2.0.2` chưa có prebuilt wheel cho Python 3.14 trên Windows nên pip chuyển sang biên dịch từ mã nguồn bằng Meson và thất bại do thiếu trình biên dịch C (`cl`/`gcc`/`clang`).
- **Cách xử lý:** Kiểm tra các phiên bản Python sẵn có trên máy, tạo lại `.venv` từ `Python 3.12.7` (`C:\Users\liemt\miniconda3\envs\ai20k\python.exe`) và cài lại `lab/config/requirements.txt` — pip tải được wheel dựng sẵn `numpy-2.0.2-cp312-cp312-win_amd64.whl` và `pytest-8.4.2` thành công.
- **Kiểm tra lại:** Chạy `.\.venv\Scripts\python.exe lab\tools\check_frozen.py` xác nhận `FROZEN OK: 17/17 protected files match.`, sau đó chạy đầy đủ smoke test, core autograder (`8 passed`), edge/frozen (`20 passed`) và stretch (`2 passed`).

## 6. Tự đánh giá và sử dụng AI

### Đối chiếu Rubric (`docs/RUBRIC.md`)

| Tiêu chí | Điểm tối đa | Tự đánh giá | Trạng thái kiểm thử thực tế |
|---|---:|---:|---|
| CP1 / M1 — Time Travel và Run Manifest | 25 | 25/25 | 2/2 test M1 PASSED |
| CP2 / M2 — Direct Path và Catalog | 10 | 10/10 | 1/1 test M2 PASSED |
| CP3 / M3 — Delete-But-Still-There | 25 | 25/25 | 2/2 test M3 PASSED |
| CP4 / M4 — Hash-Keyed Incremental Re-Embed | 25 | 25/25 | 2/2 test M4 PASSED |
| CP5 / M5 — Partition Pruning | 15 | 15/15 | 1/1 test M5 PASSED |
| Stretch S1 — v2→v3 (tùy chọn) | +5 | +5/+5 | 2/2 test S1 PASSED |

- **Tổng tự đánh giá:** `100/100` điểm core (đạt điều kiện ≥ 75/100 và hoàn thành đủ M1, M3, M4) + `5/5` bonus Stretch S1.

### Sử dụng AI và tự kiểm chứng

- **Công cụ AI đã sử dụng:** Trợ lý AI lập trình trong IDE (Antigravity / Gemini).
- **Mục đích sử dụng:** Hỗ trợ đọc cấu trúc đề bài, xử lý lỗi cài đặt `numpy==2.0.2` trên Python 3.14 bằng cách chuyển sang `.venv` Python 3.12.7, gợi ý triển khai `TODO 1–7` trong [`lab/src/template.py`](../../lab/src/template.py), chạy tổng hợp số liệu và gợi ý dàn ý báo cáo.
- **Cách tự kiểm chứng:** Trực tiếp rà soát lại logic từng hàm trong `lab/src/template.py` đối chiếu với [`lakehouse_engine.py`](../../lab/src/lakehouse_engine.py), chạy kiểm tra `check_frozen.py` và toàn bộ các bộ test `pytest` để đảm bảo log và `run_manifest.json` trong `lab/results/` khớp với kết quả thực thi thực tế.

## 7. Tài liệu tham khảo

- Tài liệu hướng dẫn và quy định trong repo: [`README.md`](../../README.md), [`docs/student_guide.md`](../../docs/student_guide.md), [`docs/exercises.md`](../../docs/exercises.md), [`docs/CHECKPOINTS.md`](../../docs/CHECKPOINTS.md), [`docs/RUBRIC.md`](../../docs/RUBRIC.md), [`docs/RULES.md`](../../docs/RULES.md), [`docs/SUBMISSION.md`](../../docs/SUBMISSION.md).
- Tài liệu kỹ thuật và engine mô phỏng trong repo: [`lab/src/lakehouse_engine.py`](../../lab/src/lakehouse_engine.py), [`docs/references/README.md`](../../docs/references/README.md), [`docs/references/duckdb/iceberg_duckdb_reference.sql`](../../docs/references/duckdb/iceberg_duckdb_reference.sql).
- Tài liệu chuẩn tham khảo được dẫn từ đề: Apache Iceberg Specification (https://iceberg.apache.org/spec/) và Apache Iceberg Puffin Specification (https://iceberg.apache.org/puffin-spec/).
