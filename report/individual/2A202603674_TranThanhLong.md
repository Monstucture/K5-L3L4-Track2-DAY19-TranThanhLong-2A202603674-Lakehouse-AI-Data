# Báo cáo cá nhân — Lab 19

Đổi tên thành MSSV_HoTen.md. Thay hướng dẫn bằng phần trình bày của bạn; không dùng AI viết thay báo cáo hoặc tạo kết quả.

## 1. Thông tin

- Họ và tên: Trần Thanh Long
- MSSV: 2A202603674
- Lớp: L3 - Track 2
- Repo bài nộp:
- Commit được nộp: 
- Python, hệ điều hành và phiên bản dependency thực tế: python3.12.10 , Windows 11

## 2. Tóm tắt cách làm

Lab 19 thực hành quản trị dữ liệu Lakehouse cho AI/RAG trên engine mô phỏng Iceberg cục bộ (`LocalIcebergCatalog`, `../../lab/src/template.py`):

- **M1 (Time Travel & Run Manifest):** Ghim đầy đủ `snapshot_id`, `model_id`, `dimension`, `prompt_version` và `index_version` vào `../../lab/results/run_manifest.json` để đọc lại đúng phiên bản dữ liệu cũ (`1.5%`) mà không cần rollback `current_snapshot`.
- **M2 (Direct Path & Catalog):** Chặn ghi trực tiếp vào file vật lý (`DirectPathWriteBlockedError`) và bắt buộc ghi qua `LocalIcebergCatalog` với cơ chế kiểm tra phiên bản nguyên tử (`compare_and_swap`).
- **M3 (Delete-But-Still-There):** Phân tách rõ xóa logic (ẩn khỏi latest nhưng vẫn đọc được ở snapshot cũ), `expire_snapshots` (ngắt truy cập qua catalog) và `remove_orphan_files` (xóa vật lý file không còn tham chiếu).
- **M4 (Hash-Keyed Incremental Re-Embed):** Dùng khóa `(chunk_hash, model_id, dimension)` để chỉ re-embed phần thay đổi (8 → 2 → 8 lần gọi) và giữ song song vector 64d/128d (18 hàng) khi cutover chiều MRL.
- **M5 (Partition Pruning) & Stretch S1 (v2→v3):** Áp dụng `bucket(4, depot_id)` + `truncate(2, region)` để cắt tỉa 3/4 file ngay ở tầng manifest; nâng cấp bảng lên format v3 với `_row_id` và sidecar JSON mô phỏng Puffin deletion vector.
- **Giới hạn mô phỏng:** Engine lưu bảng bằng JSON/JSONL cục bộ thay vì Parquet/Avro phân tán, và `DeterministicMrlEmbedder` sinh vector tất định từ hash thay cho mô hình embedding thực tế.

## 3. Kết quả và bằng chứng

Dẫn đến code `../../lab/src/template.py` và log đã tạo trong `../../lab/results`. Không thay hướng dẫn bằng số mẫu của đề nếu chưa chạy ra kết quả đó.

### M1 — Time Travel và Run Manifest

- Lệnh kiểm tra: `python.exe lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m1" -v`
- Log: [../../lab/results/run_manifest.json](../../lab/results/run_manifest.json)
- Commit: `8eac9f8c44bede1471ea9bd97596f9a1c1608366`

Thấy lastest_cod_text cập nhật thành 2%. Số lượng chunk của v1 vs v2 như nhau.
run_manifest.json như 1 hợp đồng tái lập để biết câu trả lời, thời điểm truy vấn của AI từ phiên bản nào. Nên chỉ lưu snapshot chưa đủ cùng một `snapshot_id`, nếu đổi `model_id`, `dimension`, `prompt_version` hoặc `index_version` thì embedding và câu trả lời vẫn có thể khác.

### M2 — Direct Path và Catalog

- Lệnh kiểm tra: `python.exe lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m2" -v`
- Log:
```json
{
  "direct_read_count": 8,
  "direct_write_blocked": true,
  "catalog_count_after_write": 9,
  "catalog_snapshot_advanced": true
}
```
- Commit: `ff84acde6c1e8d504e3f4423f941880d310136fa`

Khi ghi qua `LocalIcebergCatalog`, mỗi lần commit sẽ tạo một file metadata mới bất biến (`v{N+1}.metadata.json`), rồi kiểm tra `expected_version` qua `compare_and_swap` để tráo con trỏ một cách nguyên tử — tránh ghi đè ngầm và tăng `snapshot_id` an toàn

### M3 — Delete-But-Still-There

- Lệnh kiểm tra: `python.exe lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m3" -v`
- log:
```json
{
  "present_in_latest": false,
  "present_in_prior_snapshot": true,
  "physical_file_exists_after_delete": true,
  "prior_snapshot_readable_after_expire": false,
  "physical_file_exists_after_expire_before_orphan": true,
  "physical_file_exists_after_orphan_cleanup": false,
  "removed_orphan_files": [
    "data/part-8e780d1174.jsonl"
  ]
}
```
- Commit: `14d54600de353f5264262bead7219c0daa028d2f`

1. Tại sao trong M3 phải nạp `CHUNK-RECALL-01` thành 1 commit/file riêng
   - Vì `recall_file` **chỉ chứa duy nhất** `CHUNK-RECALL-01`, nên khi `logical_delete`, manifest của file đó bị bỏ hoàn toàn khỏi snapshot mới → sau `expire_snapshots`, nó lập tức trở thành orphan và bị `remove_orphan_files()` xóa sạch.
   - **Nếu `CHUNK-RECALL-01` nằm chung file với các chunk hợp lệ khác:** `logical_delete` chỉ tạo thêm delete file (positional delete ở v2 hoặc Puffin DV ở v3) chứ **không** bỏ tham chiếu tới data file chung đó. Khi ấy, `remove_orphan_files()` **vẫn chưa xóa được byte dữ liệu cũ**, mà phải chạy thêm **compaction** (`rewrite_data_files`) để viết lại file sạch không còn dòng đã xóa, rồi mới expire snapshot cũ.
2. File metadata cũ vs. file dữ liệu
   - `remove_orphan_files()` chỉ dọn hai thư mục `data/` và `puffin/`. Các file `metadata/v*.metadata.json` hoặc `snap-*.json` cũ vẫn còn, nhưng chúng chỉ chứa metadata đường dẫn/snapshot, còn **nội dung chunk trong `recall_file` đã bị xóa vĩnh viễn**.

### M4 — Hash-Keyed Incremental Re-Embed

- Lệnh kiểm tra: `python.exe lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m4" -v`
- log:
```json
{
  "initial_embed_calls": 8,
  "incremental_embed_calls": 2,
  "cutover_dim128_calls": 8,
  "total_embedding_rows": 18,
  "has_both_dim64_and_dim128": true
}
```
- Commit: `14d54600de353f5264262bead7219c0daa028d2f`

Hàm `reembed_incremental` kiểm tra trùng lặp theo khóa tổng hợp `(chunk_hash, model_id, dimension)` và giữ lại toàn bộ các hàng vector cũ trong `output` thay vì ghi đè:

1. **`initial_embed_calls = 8` (v1 ở 64d):** Bảng embedding ban đầu rỗng, `logix_corpus_v1.json` có 8 chunk nên cả 8 khóa `(chunk_hash, model_id, 64)` đều chưa tồn tại → gọi `embedder.embed(..., dimension=64)` **8 lần**, tạo **8 hàng** vector 64d.
2. **`incremental_embed_calls = 2` (v2 ở 64d):** `logix_corpus_v2_update.json` có 8 chunk nhưng chỉ **2 chunk đổi nội dung** (`chunk_hash` mới); 6 chunk còn lại giữ nguyên khóa `(chunk_hash, model_id, 64)` nên được bỏ qua → chỉ gọi `embedder.embed` **2 lần**, thêm **2 hàng** 64d.
3. **`cutover_dim128_calls = 8` (cutover MRL lên 128d):** Chạy lại 8 chunk của `v2` với `dimension=128`. Vì `dimension` nằm trong khóa tổng hợp, cả 8 khóa `dimension=128` đều chưa có → gọi `embedder.embed(..., dimension=128)` **8 lần**, thêm **8 hàng** 128d.
4. **`total_embedding_rows = 18` & `has_both_dim64_and_dim128 = true`:** Tổng số hàng là `8 (v1, 64d) + 2 (v2 thay đổi, 64d) + 8 (v2, 128d) = 18` hàng, lưu đồng thời cả vector 64d cũ và 128d mới (vector coexistence) để quá trình chuyển đổi chiều/model diễn ra an toàn không làm gián đoạn truy vấn cũ.



### M5 — Partition Pruning

- Lệnh kiểm tra: `python.exe lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m5" -v`
- log:
```json
{
  "format_version_after_upgrade": 3,
  "v2_snapshot_count": 8,
  "v3_snapshot_count": 7,
  "puffin_dv_created": true,
  "row_ids_present": true
}
```
- Commit: 

1. **Ghi theo phân vùng (`total_files = 4`):** Bảng `logix.policy_chunks_partitioned` dùng `bucket(4, depot_id)` và `truncate(2, region)`. Dữ liệu `logix_corpus_v1.json` được gom theo `depot_id` thành **4 data file** riêng, mỗi file ghi kèm metadata phân vùng trong manifest.
2. **Cắt tỉa tại manifest (`files_pruned = 3`, `files_scanned = 1`):** Khi gọi `explain_pruning(region_prefix="HN", depot_id="HN-CG")`, engine đối chiếu `depot_buckets` và `region_prefixes` ở tầng manifest nên **bỏ qua 3 file** không khớp mà không cần mở file, chỉ đọc **1 file** phù hợp.
3. **Kết quả (`matched_chunk_ids`):** Từ 1 file được quét, engine lọc đúng `depot_id == "HN-CG"` và tiền tố vùng `"HN"`, trả về đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`.

### Stretch S1: v2→v3 (tùy chọn, +5)

- Lệnh kiểm tra: `python.exe lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "s1" -v` chạy 2 strecht test
- log:
```json
{
  "format_version_after_upgrade": 3,
  "v2_snapshot_count": 8,
  "v3_snapshot_count": 7,
  "puffin_dv_created": true,
  "row_ids_present": true
}
SIDECAR: logix\policy_v2_to_v3\puffin\dv-714bec75f7-0.json
{
  "format": "iceberg-v3-puffin-dv",
  "referenced_data_file": "data/part-a081ca88ad.jsonl",
  "deleted_row_ids": [
    8
  ]
}
```
- Commit: `668d2e5e532d020317f6d0f7bba7c96e8a832e29`

## 4. Quyết định kỹ thuật

- **Quyết định:** Trong `reembed_incremental` (`../../lab/src/template.py`), dùng khóa tổng hợp `(chunk_hash, model_id, dimension)` để phát hiện trùng lặp và khởi tạo `output = list(existing_embeddings)` nhằm **append** các hàng vector mới thay vì ghi đè bảng cũ.
- **Đầu vào / đầu ra:** Đầu vào là danh sách chunk hiện tại (`v1`/`v2`), danh sách embedding hiện có, `model_id` và `dimension` (64 hoặc 128). Đầu ra là danh sách embedding hợp nhất gồm các vector cũ giữ nguyên và các vector mới cho `(chunk_hash, model_id, dimension)` chưa tồn tại (8 → +2 → +8 = 18 hàng, đồng thời có 64d và 128d).
- **Đánh đổi:** Giữ song song hai thế hệ vector giúp cutover an toàn (truy vấn cũ vẫn chạy trong lúc index mới đang dựng) và tiết kiệm chi phí re-embed các chunk không đổi (chỉ gọi 2 lần khi cập nhật v2), đổi lại tốn thêm dung lượng lưu trữ tạm thời cho đến khi dọn các vector phiên bản cũ.
- **Phân biệt production vs. engine mô phỏng:**
  - *Engine mô phỏng trong lab:* Lưu bảng dạng file JSON/JSONL cục bộ (`LocalIcebergCatalog`, `DeterministicMrlEmbedder` sinh vector giả lập từ hash, sidecar JSON `dv-*.json` mô phỏng Puffin Deletion Vector) để minh họa cơ chế bất biến, CAS, time travel và incremental re-embed.
  - *Production:* Dùng định dạng cột Parquet/Lance, metadata Avro/catalog phân tán (REST/Hive/Nessie), Puffin binary deletion vectors chuẩn Iceberg v3, cùng mô hình embedding thực tế (GPU/API) và vector index (HNSW/IVF) tách biệt.

## 5. Khó khăn và cách xử lý

- **Vấn đề 1 — Ghi đè mất vector cũ khi cutover chiều MRL (64d → 128d):** Nếu chỉ kiểm tra theo `chunk_id` hoặc không giữ lại `existing_embeddings`, lần chạy 128d sẽ bỏ qua hoặc làm mất các hàng 64d khiến `has_both_dim64_and_dim128` bị sai.
  - *Xử lý & kiểm tra lại:* Đưa đủ 3 trường `(chunk_hash, model_id, dimension)` vào `seen_keys` và sao chép `existing_embeddings` vào `output` trước khi thêm mới; kiểm tra lại bằng `python.exe lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m4" -v` (2/2 test M4 pass).
- **Vấn đề 2 — Nhầm lẫn log giữa các milestone khi tổng hợp báo cáo:** Khi chạy nhiều lần dễ copy nhầm JSON đầu ra của M3 sang M4 hoặc M4 sang M5.
  - *Xử lý & kiểm tra lại:* Chạy lại từng bộ test riêng (`-k "m4"`, `-k "m5"`, `-k "s1"`) và chạy trực tiếp `run_partition_pruning_drill()` / `run_v2_to_v3_upgrade_drill()` trong `../../lab/src/template.py` để đối chiếu đúng số liệu trước khi đưa vào báo cáo.

## 6. Tự đánh giá và sử dụng AI

- **Đối chiếu từng CP với `docs/RUBRIC.md`:**
  - **CP1 / M1 (25/25):** Hoàn thành `build_run_manifest` và `run_time_travel_proof`; 2 test M1 pass, đọc đúng `1.5%` ở v1 và `2.0%` ở v2 trong khi snapshot hiện tại giữ ở v2.
  - **CP2 / M2 (10/10):** Hoàn thành `run_direct_vs_catalog_drill`; test M2 pass (`direct_read_count=8`, `direct_write_blocked=true`, `catalog_count_after_write=9`, `catalog_snapshot_advanced=true`).
  - **CP3 / M3 (25/25):** Hoàn thành `run_delete_but_still_there_drill`; 2 test M3 pass, chứng minh đủ 3 bước: logical delete, `expire_snapshots`, và `remove_orphan_files` xóa sạch file thu hồi.
  - **CP4 / M4 (25/25):** Hoàn thành `reembed_incremental` và `run_hash_keyed_reembed_drill`; 2 test M4 pass (8, 2, 8 lần gọi; 18 hàng; đồng thời có 64d và 128d).
  - **CP5 / M5 (15/15):** Hoàn thành `run_partition_pruning_drill`; test M5 pass (`total_files=4`, `files_pruned=3`, `files_scanned=1`, trả đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`).
  - **Stretch S1 (+5/5):** Hoàn thành `run_v2_to_v3_upgrade_drill`; 2 test stretch pass (snapshot v2=8, v3=7, có `_row_id`, tạo sidecar `dv-*.json`).

  - *Mục đích sử dụng:* Giải thích hành vi của từng milestone (M4, M5, S1) từ kết quả chạy thực tế, đối chiếu tiêu chí `docs/RUBRIC.md` và rà soát phần trình bày báo cáo.
  - *Tự kiểm chứng:* Tự chạy `python.exe lab/tools/check_frozen.py` (`17/17` match) và `python.exe lab/tools/test_lab.py lab/tests/autograder/test_lab.py -v` (`10 passed`), đồng thời đối chiếu từng số liệu JSON với code trong `../../lab/src/template.py`.

## 7. Tài liệu tham khảo
