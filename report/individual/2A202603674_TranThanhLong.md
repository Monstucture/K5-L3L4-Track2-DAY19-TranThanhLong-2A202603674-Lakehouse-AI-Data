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

Mô tả cách ghim run manifest, đọc snapshot, xóa logic/vật lý và cập nhật vector theo content hash trong Lab 19. Nêu checkpoint đã hoàn thành và giới hạn của engine JSON/JSONL, embedder bằng hash.

## 3. Kết quả và bằng chứng

Dẫn đến code `../../lab/src/template.py` và log đã tạo trong `../../lab/results`. Không thay hướng dẫn bằng số mẫu của đề nếu chưa chạy ra kết quả đó.

### M1 — Time Travel và Run Manifest

- Lệnh kiểm tra: `python.exe lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m1" -v`
- Log: `[./results/run_manifest.json](../../lab/results/run_manifest.json)
- Commit: `8eac9f8c44bede1471ea9bd97596f9a1c1608366`

Thấy lastest_cod_text cập nhật thành 2%. Số lượng chunk của v1 vs v2 như nhau.
run_manifest.json như 1 hợp đồng tái lập để biết câu trả lời, thời điểm truy vấn của AI từ phiên bản nào. Nên chỉ lưu snapshot chưa đủ cùng một `snapshot_id`, nếu đổi `model_id`, `dimension`, `prompt_version` hoặc `index_version` thì embedding và câu trả lời vẫn có thể khác.

### M2 — Direct Path và Catalog

- Lệnh kiểm tra: `python.exe lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k "m1" -v`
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
- Commit: 


Nếu làm S1, dẫn log hai test stretch, snapshot 8/7 dòng, row ID và sidecar JSON mô phỏng deletion vector. Điểm +5 ghi riêng ngoài 100 điểm core; nếu bỏ qua, ghi rõ.

## 4. Quyết định kỹ thuật

Chọn một quyết định ảnh hưởng kết quả, giải thích đầu vào/đầu ra và đánh đổi. Phân biệt khái niệm production với phần engine mô phỏng.

## 5. Khó khăn và cách xử lý

Ghi lỗi thực tế, cách tái hiện, sửa đổi và kiểm tra lại.

## 6. Tự đánh giá và sử dụng AI

Đối chiếu từng CP với docs/RUBRIC.md, nêu phần chưa đạt. Ghi công cụ AI, mục đích sử dụng và việc bạn đã tự kiểm chứng.

## 7. Tài liệu tham khảo

Liệt kê nguồn và phần tham khảo, hoặc ghi không dùng nguồn ngoài.
