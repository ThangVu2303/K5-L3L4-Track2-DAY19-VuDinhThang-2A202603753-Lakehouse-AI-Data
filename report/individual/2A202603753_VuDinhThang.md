# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Vũ Đình Thắng
- MSSV: 2A202603753
- Lớp: K5 · L3/L4 · Track2 · Day19
- Repo bài nộp: K5-L3L4-Track2-DAY19-VuDinhThang-2A202603753-Lakehouse-AI-Data
- Commit được nộp: nội dung báo cáo `70f065b`; commit cuối là HEAD của `main`
- Môi trường: Python 3.11.9, Windows 11, numpy 2.0.2, pytest 8.4.2

## 2. Tóm tắt cách làm

Checkpoint: M1–M5 và S1 đã cài đặt. Kết quả test: core 8/8, stretch 2/2, edge + FROZEN 20/20; `check_frozen.py`: FROZEN OK 17/17.

Bài lưu corpus LogiX-VN vào bảng có snapshot. Ở M1, run manifest ghim snapshot cùng model, dimension, prompt và index, sau đó corpus được cập nhật lên v2 và snapshot cũ được đọc lại theo manifest. M3 tách việc xóa thành ba bước: xóa logic, expire snapshot và dọn file mồ côi. M4 chỉ tính vector cho khóa (chunk_hash, model_id, dimension) chưa có. M2 và M5 quan sát vai trò của catalog và partition pruning.

Giới hạn: engine lưu metadata bằng JSON và dữ liệu bằng JSONL, không phải bảng Iceberg thật. Embedder sinh vector xác định từ hash của token, không tải Qwen, nên kết quả M4 chỉ chứng minh số lần gọi chứ không nói gì về chất lượng truy hồi.

## 3. Kết quả và bằng chứng

### M1 — Time Travel và Run Manifest

- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q`
- Code: [template.py](../../lab/src/template.py), hàm `build_run_manifest` và `run_time_travel_proof`
- Commit: `02c8912`
- Log: [pytest-core.txt](../../lab/results/pytest-core.txt); nhóm test này: 2 đạt

| Quan sát | Kết quả chạy |
|---|---|
| snap_v1 (ghim trong manifest) | 1001 |
| snap_v2 | 1002 |
| CHUNK-COD-01A ở snapshot cũ | phí COD 1.5% |
| CHUNK-COD-01A ở latest | phí COD 2.0% |
| Current snapshot sau time travel | 1002 (`read_did_not_rollback = True`) |

Manifest được ghi ra đĩa trước khi corpus đổi, rồi đọc lại để lấy `snapshot_id`. Như vậy bài chứng minh một tiến trình khác, không còn biến trong bộ nhớ, vẫn tìm được đúng đầu vào cũ. Các trường model, dimension, prompt và index cũng cần thiết, vì chỉ có snapshot thì chưa đủ để tái lập một lượt chạy.

`read_rows(snapshot_id=...)` chỉ tra snapshot trong metadata, theo manifest list tới data file rồi đọc, không commit gì. Do đó current snapshot vẫn là 1002. Rollback là thao tác khác: nó commit metadata mới với `current-snapshot-id` trỏ về snapshot cũ.

Manifest: [run_manifest.json](../../lab/results/run_manifest.json).

### M2 — Direct Path và Catalog

- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q`
- Code: [template.py](../../lab/src/template.py), hàm `run_direct_vs_catalog_drill`
- Commit: `4e3e036`
- Log: [pytest-core.txt](../../lab/results/pytest-core.txt); nhóm test này: 1 đạt

| Quan sát | Kết quả chạy |
|---|---|
| Số dòng đọc trực tiếp | 8 |
| Ghi trực tiếp | bị chặn (`PermissionError`) |
| Số dòng sau khi ghi qua catalog | 9 |
| Snapshot tiến lên | True |

Direct reader chỉ biết một file metadata tại thời điểm mở, nên đọc được nhưng không có nơi để công bố phiên bản mới một cách an toàn. Catalog giữ con trỏ tới metadata hiện hành. Khi commit, nó so phiên bản mong đợi với phiên bản hiện tại (compare-and-swap) dưới khóa writer, rồi thay file catalog bằng `os.replace`. Nếu writer khác đã commit trước thì lần ghi bị từ chối. Cơ chế này chạy trên filesystem cục bộ, không phải REST Catalog phân tán.

### M3 — Delete-But-Still-There

- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q`
- Code: [template.py](../../lab/src/template.py), hàm `run_delete_but_still_there_drill`
- Commit: `13d8e1c`
- Log: [pytest-core.txt](../../lab/results/pytest-core.txt); nhóm test này: 2 đạt

| Quan sát | Kết quả chạy |
|---|---|
| Sau delete: chunk có trong latest / snapshot cũ | False / True |
| Sau delete: file vật lý còn | True |
| Sau expire: đọc được snapshot cũ | False (`KeyError`) |
| Sau expire: file vật lý còn | True |
| Sau orphan cleanup: file vật lý còn | False |

- **Xóa logic:** tạo snapshot mới không còn tham chiếu manifest của chunk thu hồi. Snapshot cũ và file không đổi.
- **Expire:** bỏ snapshot cũ khỏi metadata, nên đọc nó báo `KeyError`. File vẫn còn trên đĩa.
- **Dọn orphan:** xóa các file trong `data/` và `puffin/` không được snapshot nào còn sống tham chiếu. Lúc này file thu hồi mới mất.

Chunk thu hồi được commit riêng để nằm một mình trong một data file. Nếu nó chung file với chunk khác, engine v2 sẽ tạo position delete, còn data file vẫn được tham chiếu và không bị dọn. Với yêu cầu xóa vĩnh viễn, khi đó phải ghi lại file trước. Vì vậy DELETE thành công chưa có nghĩa là dữ liệu đã được xóa vật lý.

### M4 — Hash-Keyed Incremental Re-Embed

- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q`
- Code: [template.py](../../lab/src/template.py), hàm `reembed_incremental`
- Commit: `c875725`
- Log: [pytest-core.txt](../../lab/results/pytest-core.txt); nhóm test này: 2 đạt

| Quan sát | Kết quả chạy |
|---|---|
| Số lần embed: v1 64d / v2 64d / v2 128d | 8 / 2 / 8 |
| Tổng hàng vector | 18 |
| Có cả 64d và 128d | True |

`chunk_hash` cho biết nội dung có đổi hay không, còn model và dimension cho biết vector thuộc không gian nào. Thiếu dimension trong khóa thì lượt 128d sẽ bị coi là đã có và không được tính. Ở v2 chỉ hai chunk COD đổi nội dung nên chỉ gọi embedder 2 lần, dù đầu vào vẫn đủ 8 chunk.

Tổng 18 = 8 (v1, 64d) + 2 (chunk đổi, 64d) + 8 (v2, 128d). Giữ hàng cũ giúp index cũ vẫn phục vụ trong lúc chuyển sang 128d và vẫn tái lập được lượt chạy cũ. Cái giá là tốn chỗ lưu, và khi truy vấn phải lọc theo model, dimension và hash còn hiệu lực.

### M5 — Partition Pruning

- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q`
- Code: [template.py](../../lab/src/template.py), hàm `run_partition_pruning_drill`
- Commit: `7578bf4`
- Log: [pytest-core.txt](../../lab/results/pytest-core.txt); nhóm test này: 1 đạt

| Quan sát | Kết quả chạy |
|---|---|
| Tổng file / quét / bỏ qua | 4 / 1 / 3 |
| Chunk trả về | CHUNK-COD-01A, CHUNK-COD-01B |

Mỗi bưu cục được ghi thành một file, và manifest lưu bucket cùng tiền tố vùng của file đó:

| File | Bucket | Vùng | Kết quả |
|---|---|---|---|
| HN-CG | 1 | HN | quét |
| HN-DD | 0 | HN | bỏ qua vì khác bucket |
| SG-Q1 | 0 | SG | bỏ qua vì khác bucket và vùng |
| DN-HC | 3 | DN | bỏ qua vì khác bucket và vùng |

Ba file bị loại chỉ bằng thông tin trong manifest. Nếu chỉ lọc vùng HN thì HN-DD vẫn phải quét. Hai giá trị khác nhau có thể trùng bucket (HN-DD và SG-Q1 đều là 0), nên sau pruning vẫn phải lọc lại từng dòng. Engine dùng MD5, không phải Murmur3 như Iceberg.

### Stretch S1: v2→v3 (bonus, tách khỏi 100 điểm core)

- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k s1 -q`
- Code: [template.py](../../lab/src/template.py), hàm `run_v2_to_v3_upgrade_drill`
- Commit: `520d46f`
- Log: [pytest-stretch.txt](../../lab/results/pytest-stretch.txt); nhóm test này: 2 đạt

| Quan sát | Kết quả chạy |
|---|---|
| Format version sau nâng cấp | 3 |
| Số dòng snapshot v2 / v3 | 8 / 7 |
| Sidecar JSON mô phỏng deletion vector | có (`puffin/dv-*.json`) |
| Mọi dòng v3 có `_row_id` | True |

Nâng cấp chỉ đổi metadata lên version 3, snapshot v2 vẫn đọc đủ 8 dòng. Khi xóa CHUNK-SLA-04B ở v3, engine ghi sidecar chứa data file được tham chiếu và `_row_id` bị xóa. Lúc đọc snapshot v3, dòng đó bị bỏ qua nên còn 7 dòng, data file không bị ghi lại.

Sidecar ở đây là JSON, không phải Puffin nhị phân. Engine gán `_row_id` ngay khi append ở cả v2, nên việc có row ID sau nâng cấp không chứng minh việc gán bù row lineage như Iceberg thật.

Kiểm tra biên và FROZEN: [pytest-edge.txt](../../lab/results/pytest-edge.txt), 20 đạt.

## 4. Quyết định kỹ thuật

Quyết định: khóa vector theo (chunk_hash, model_id, dimension) và chỉ thêm hàng, không ghi đè.

- **Đầu vào/đầu ra:** nhận danh sách chunk và các hàng vector đã có; trả về toàn bộ hàng cũ cộng các hàng mới cho khóa chưa có.
- **Được:** giảm số lần gọi ở lượt cập nhật từ 8 xuống 2, và cho 64d cùng 128d song song.
- **Mất:** bảng vector tăng dần và cần chính sách dọn. Hai chunk khác `chunk_id` nhưng trùng nội dung dùng chung một hàng, mang `chunk_id` của chunk đầu tiên, nên khi truy vấn phải nối theo hash.
- **So với production:** ngoài hash còn cần kiểm tra ghi đồng thời, dọn vector của dữ liệu bị thu hồi, và cân nhắc đưa phiên bản parser/chunker vào lineage. Bài chỉ dùng danh sách trong bộ nhớ.

## 5. Khó khăn và cách xử lý

Các điểm dễ sai khi làm bài:

- Ở M3, nếu gộp chunk thu hồi vào lần append v1 thì không quan sát được bước xóa file vật lý.
- Ở M4, khởi tạo kết quả bằng danh sách rỗng sẽ làm mất vector cũ khi cutover; cần bắt đầu từ bản sao của `existing_embeddings`.
- Ở M1, đọc `current_snapshot_id` sau khi time travel mới chứng minh được là không rollback.

Diễn biến thực tế:

- Trước khi làm TODO, 8/8 test core chưa đạt như đề đã báo, còn test biên và FROZEN đạt 20/20. Tái hiện bằng cách chạy `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` trên starter. Sau khi hoàn thiện: core 8/8, stretch 2/2, FROZEN vẫn 17/17.
- Trước khi đổi tên mẫu báo cáo, đã tìm các chỗ trong `lab` tham chiếu `MSSV_HoTen.md`. Sau khi đổi, test content scope và FROZEN đạt 18/18.

## 6. Tự đánh giá và sử dụng AI

| Checkpoint | Điểm tối đa | Test | Tự đánh giá |
|---|---|---|---|
| CP1 / M1 | 25 | 2/2 | Hành vi và test đạt; điểm phụ thuộc phần giải thích khi vấn đáp |
| CP2 / M2 | 10 | 1/1 | Hành vi và test đạt; điểm phụ thuộc phần giải thích khi vấn đáp |
| CP3 / M3 | 25 | 2/2 | Hành vi và test đạt; điểm phụ thuộc phần giải thích khi vấn đáp |
| CP4 / M4 | 25 | 2/2 | Hành vi và test đạt; điểm phụ thuộc phần giải thích khi vấn đáp |
| CP5 / M5 | 15 | 1/1 | Hành vi và test đạt; điểm phụ thuộc phần giải thích khi vấn đáp |
| S1 (bonus) | 5 | 2/2 | Hành vi và test đạt; điểm phụ thuộc phần giải thích khi vấn đáp |

### Sử dụng AI

- **Công cụ:** Claude Code.
- **Code:** Claude Code viết phần thân cả 7 TODO trong `template.py` theo yêu cầu của tôi: `build_run_manifest`, `run_time_travel_proof` (M1), `run_direct_vs_catalog_drill` (M2), `run_delete_but_still_there_drill` (M3), `reembed_incremental` (M4), `run_partition_pruning_drill` (M5), `run_v2_to_v3_upgrade_drill` (S1), và ba hàm phụ `_resolve_base_dir`, `_load_chunks`, `_text_of`. Phần `run_hash_keyed_reembed_drill` được đề nối sẵn.
- **Môi trường và bằng chứng:** Claude Code tạo `.venv`, cài dependency, chạy test, tạo log và `run_manifest.json` trong `lab/results`, và tạo các commit theo milestone. Claude Code chạy lại `check_frozen.py`, pytest và các hàm drill để lấy số liệu đối chiếu để viết báo cáo.

## 7. Tài liệu tham khảo

- Tài liệu trong repo: README, student_guide, RUBRIC, docs/references.

- [Iceberg specification](https://iceberg.apache.org/spec/) và [Puffin specification](https://iceberg.apache.org/puffin-spec/): được dẫn trong docs/references. 
