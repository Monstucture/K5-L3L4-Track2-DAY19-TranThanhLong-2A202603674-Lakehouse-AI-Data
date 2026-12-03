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
``` code
{
  "direct_read_count": 8,
  "direct_write_blocked": true,
  "catalog_count_after_write": 9,
  "catalog_snapshot_advanced": true
}
```
- Commit: 

Khi ghi qua `LocalIcebergCatalog`, mỗi lần commit sẽ tạo một file metadata mới bất biến (`v{N+1}.metadata.json`), rồi kiểm tra `expected_version` qua `compare_and_swap` để tráo con trỏ một cách nguyên tử — tránh ghi đè ngầm và tăng `snapshot_id` an toàn

### M3 — Delete-But-Still-There

Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Sau delete: latest không có chunk, snapshot cũ và file vẫn còn. Sau expire: API qua catalog không đọc snapshot cũ. Sau cleanup: file thu hồi không còn.

### M4 — Hash-Keyed Incremental Re-Embed

Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Số lần gọi lần lượt là 8, 2 và 8; tổng 18 hàng vector, đồng thời có 64d và 128d.

### M5 — Partition Pruning

Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Plan có 4 file, bỏ qua ít nhất 2 file và trả đúng CHUNK-COD-01A, CHUNK-COD-01B.

### Stretch S1: v2→v3 (tùy chọn, +5)

Nếu làm S1, dẫn log hai test stretch, snapshot 8/7 dòng, row ID và sidecar JSON mô phỏng deletion vector. Điểm +5 ghi riêng ngoài 100 điểm core; nếu bỏ qua, ghi rõ.

## 4. Quyết định kỹ thuật

Chọn một quyết định ảnh hưởng kết quả, giải thích đầu vào/đầu ra và đánh đổi. Phân biệt khái niệm production với phần engine mô phỏng.

## 5. Khó khăn và cách xử lý

Ghi lỗi thực tế, cách tái hiện, sửa đổi và kiểm tra lại.

## 6. Tự đánh giá và sử dụng AI

Đối chiếu từng CP với docs/RUBRIC.md, nêu phần chưa đạt. Ghi công cụ AI, mục đích sử dụng và việc bạn đã tự kiểm chứng.

## 7. Tài liệu tham khảo

Liệt kê nguồn và phần tham khảo, hoặc ghi không dùng nguồn ngoài.
