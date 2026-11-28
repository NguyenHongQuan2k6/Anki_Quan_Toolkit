# Anki Quân Toolkit

Bộ công cụ cá nhân hoá Anki desktop cho người học tiếng Anh, gồm 3 phần:

| Thành phần | Mô tả ngắn | Phiên bản |
|---|---|---|
| **Quân Dashboard** | Giao diện mới cho màn hình chính và màn ôn thẻ: hồ cá koi chuyển động, khung kính mờ, thống kê học tập, game nuôi linh thú pixel | 7.3 |
| **Quân Card Studio** | Xưởng tạo bài tập: điền từ, ngữ pháp, đọc hiểu, che từ, nghe điền từ, video, chép chính tả, trắc nghiệm A B C D, viết tiếp | 1.0 |
| **Bộ thẻ 3000 từ vựng** | 3522 thẻ chia 36 phần, mỗi thẻ có IPA, phát âm, các dạng từ, ví dụ có dịch và cách nhớ | 1.0 |

![Tổng quan](screenshots/00-tong-quan.jpg)

## Mục lục

- [Cài đặt](#cài-đặt)
- [Quân Dashboard](#1-quân-dashboard)
- [Quân Card Studio](#2-quân-card-studio)
- [Bộ thẻ 3000 từ vựng](#3-bộ-thẻ-3000-từ-vựng)
- [Cấu trúc repo](#cấu-trúc-repo)
- [Ghi chú kỹ thuật](#ghi-chú-kỹ-thuật)
- [Hạn chế đã biết](#hạn-chế-đã-biết)

---

## Cài đặt

**Yêu cầu:** Anki desktop 23.10 trở lên (đã thử trên Anki 26.09, Windows và Linux).

### Add-on

1. Tải file trong thư mục [`dist/`](dist):
   - `Quan_Dashboard_v7.3_HoCaKoi.ankiaddon`
   - `Quan_Card_Studio_v1.0.ankiaddon`
2. Trong Anki: **Công cụ → Tiện ích (Add-ons) → Cài từ tệp...** rồi chọn file `.ankiaddon`.
3. Khởi động lại Anki.

Cũng có thể cài từ mã nguồn: chép thư mục `quan_dashboard/` và `quan_card_studio/` vào thư mục `addons21` của Anki (mở bằng **Công cụ → Tiện ích → Xem tệp**).

### Bộ thẻ 3000 từ

**Tệp → Nhập (Import)** → chọn `dist/3000_Tu_vung_thong_dung.apkg`.

Mỗi thẻ có GUID cố định (`qv3000-NNNN`), nên khi nhập bản cập nhật, Anki sẽ cập nhật thẻ cũ thay vì tạo bản trùng, và giữ nguyên tiến độ ôn.

---

## 1. Quân Dashboard

Thay giao diện mặc định của Anki bằng một dashboard dạng kính mờ trên nền hồ cá koi kiểu Nhật.

| Chế độ tối | Chế độ sáng |
|---|---|
| ![Dashboard tối](screenshots/01-dashboard-toi.jpg) | ![Dashboard sáng](screenshots/02-dashboard-sang.jpg) |

![Hồ cá koi chuyển động](screenshots/23-ho-ca-koi-chuyen-dong.gif)

### Tính năng

- **Hồ cá koi động:** cá bơi, lá sen trôi, cánh hoa rơi và mặt nước gợn sóng. Bấm vào chỗ nước trống để thả thức ăn, cá sẽ bơi tới. Nền hồ cũng hiện phía sau thẻ khi ôn bài.
- **Thống kê ở màn hình chính:**
  - lời chào theo buổi và vòng tiến độ mục tiêu ngày;
  - số thẻ đã ôn hôm nay, chuỗi ngày học, tỉ lệ nhớ, số từ đã thuộc;
  - lịch học 12 tháng (heatmap);
  - tiến độ từng bộ thẻ và dự báo số thẻ đến hạn trong 7 ngày tới.
- **Tự đổi theo theme:** sáng và tối có wallpaper và màu thanh công cụ riêng.
- **Tối ưu độ mượt:** dùng kính mờ "giả" thay cho `backdrop-filter`, vòng lặp animation tự giảm tải, và chế độ hồ cá "lite" tự bật trên máy yếu (xem [Ghi chú kỹ thuật](#ghi-chú-kỹ-thuật)).

### Game Linh Thú Pixel

Ôn thẻ để đánh và bắt linh thú. Cứ 15 thẻ ôn được 1 vé đấu trường. Có 62 loài, 10 hệ khắc nhau và 10 bậc hiếm (từ Common tới God). Khung trận đấu nhỏ hiện ở góc màn hình lúc ôn, kèm hiệu ứng âm thanh 8-bit (tắt được).

| Trên dashboard | Đấu trường |
|---|---|
| ![Linh thú trên dashboard](screenshots/03-linh-thu-tren-dashboard.jpg) | ![Đấu trường](screenshots/04-linh-thu-dau-truong.jpg) |
| **Sổ linh thú** | **Cửa hàng** |
| ![Sổ linh thú](screenshots/05-linh-thu-so.jpg) | ![Cửa hàng](screenshots/06-linh-thu-cua-hang.jpg) |

### Cấu hình

Vào **Công cụ → Tiện ích → Quân Dashboard → Cấu hình**. Mô tả đầy đủ có trong [`quan_dashboard/config.md`](quan_dashboard/config.md).

| Khoá | Mặc định | Ý nghĩa |
|---|---|---|
| `name` | `"Quân"` | Tên trong lời chào |
| `daily_goal` | `100` | Mục tiêu số lượt ôn mỗi ngày |
| `wallpaper_style` | `"koi"` | `"koi"` (hồ cá koi) hoặc `"lake"` (hồ đêm dưới trăng) |
| `koi_motion` | `true` | Bật hoặc tắt chuyển động của hồ cá |
| `koi_fish` | `9` | Số cá (tối đa 16) |
| `koi_fps` | `30` | Số khung hình mỗi giây (máy yếu nên đặt 20) |
| `koi_quality` | `"auto"` | `"auto"` tự đo sức máy, `"high"` luôn chạy liên tục, `"lite"` luôn tiết kiệm |
| `koi_in_review` | `true` | Cá bơi phía sau thẻ lúc ôn |
| `wallpaper_dark` / `wallpaper_light` | `""` | Ảnh nền riêng (tên file trong `user_files/` hoặc link `https://`) |
| `glass_blur` | `10` | Độ mờ kính; đặt `0` để tắt hiệu ứng kính |
| `game` / `game_in_review` / `game_sound_in_review` | `true` | Bật game, khung trận đấu lúc ôn, âm thanh |

---

## 2. Quân Card Studio

Xưởng tạo thẻ bài tập, có xem trước trực tiếp ở cả mặt trước và mặt sau, sáng và tối.

Có 3 cách mở:
- nút **Tạo bài tập** trên thanh trên cùng;
- **Công cụ → Tạo bài tập**;
- phím tắt **Ctrl+Shift+E**.

| Xưởng tạo thẻ (đọc hiểu) | Tạo trắc nghiệm |
|---|---|
| ![Xưởng tạo thẻ](screenshots/07-card-studio-xuong-tao-the.jpg) | ![Tạo trắc nghiệm](screenshots/08-card-studio-tao-trac-nghiem.jpg) |

### 10 dạng bài

| Dạng | Cách làm bài | Nhập nhiều cùng lúc |
|---|---|---|
| Kiểm tra từ vựng | Hiện nghĩa (và ảnh), gõ lại từ tiếng Anh, có gợi ý chữ cái đầu | Có (`từ \| nghĩa \| từ loại \| IPA \| ví dụ`) |
| Điền từ vào câu | Đục lỗ từ trong câu, gõ đáp án | Có (mỗi dòng một thẻ) |
| Ngữ pháp | Chia động từ, điền dạng đúng, có gợi ý trong ngoặc | Có |
| Đọc hiểu điền từ | Đoạn văn nhiều chỗ trống, gõ hoặc chọn từ trong ngân hàng từ | |
| Che từ / ẩn từ | Bấm từng từ để lật, dùng để học thuộc mẫu câu, email | |
| Nghe điền từ | Âm thanh tự phát, điền từ còn thiếu | |
| Xem video điền từ | File `.webm` hoặc link YouTube (có thể chọn giây bắt đầu) | |
| Nghe chép chính tả | Gõ lại cả câu, chấm từng từ: đúng, thiếu, thừa | |
| Trắc nghiệm A B C D | Chọn 1 trong 4, có thể trộn đáp án, gắn được ảnh hoặc âm thanh | Có |
| Viết tiếp | Đếm số từ, đánh dấu từ khoá đã dùng, so với bài mẫu | |

### Cú pháp đục lỗ

```text
The meeting has been [postponed/delayed] until next Monday.   ->  chỗ trống, nhiều đáp án đúng
By the time we [arrived::arrive], the train [had left::leave]. ->  gợi ý "(arrive)" cạnh ô trống
```

Thay vì gõ ngoặc vuông, có thể bôi đen chữ rồi bấm **Đục lỗ chữ đang bôi đen**.

Trắc nghiệm nhập hàng loạt có dạng như sau. Dấu `*` đánh dấu đáp án đúng, các câu cách nhau một dòng trống:

```text
The report must be submitted ______ Friday.
*A. by
B. until
C. at
D. on
Giải thích: by + mốc thời gian = trước hạn.
```

Khi ôn: gõ đáp án rồi nhấn **Enter**, thẻ tự lật và tô xanh chỗ đúng, đỏ chỗ sai.

### Ảnh các dạng bài khi ôn

| Kiểm tra từ vựng | Điền từ vào câu |
|---|---|
| ![](screenshots/09-bai-kiem-tra-tu-vung.jpg) | ![](screenshots/10-bai-dien-tu-vao-cau.jpg) |
| **Ngữ pháp** | **Đọc hiểu: chọn từ trong ngân hàng từ** |
| ![](screenshots/11-bai-ngu-phap.jpg) | ![](screenshots/12-bai-doc-hieu-mat-truoc.jpg) |
| **Đọc hiểu: chấm điểm** | **Nghe điền từ** |
| ![](screenshots/13-bai-doc-hieu-mat-sau.jpg) | ![](screenshots/14-bai-nghe-dien-tu.jpg) |
| **Xem video điền từ** | **Che từ / ẩn từ** |
| ![](screenshots/15-bai-xem-video-dien-tu.jpg) | ![](screenshots/16-bai-che-tu.jpg) |
| **Trắc nghiệm A B C D** | **Nghe chép chính tả** |
| ![](screenshots/17-bai-trac-nghiem.jpg) | ![](screenshots/18-bai-nghe-chep-chinh-ta.jpg) |
| **Viết tiếp** | |
| ![](screenshots/19-bai-viet-tiep.jpg) | |

---

## 3. Bộ thẻ 3000 từ vựng

Bộ thẻ gồm 3522 mục, lấy từ tài liệu "3000 từ vựng tiếng Anh thông dụng nhất", được chia thành 36 phần (mỗi phần khoảng 70–130 từ) theo chữ cái. Các từ cùng gốc luôn nằm chung một phần.

![36 phần](screenshots/20-3000-tu-vung-36-phan.jpg)

| Thẻ "break" | Thẻ "remember" |
|---|---|
| ![](screenshots/21-3000-tu-vung-the-break.jpg) | ![](screenshots/22-3000-tu-vung-the-remember.jpg) |

**Mỗi thẻ có:**

- **Mặt trước:** từ, từ loại, phiên âm IPA, nút phát âm (TTS `en_US`).
- **Các dạng từ:**
  - biến thể theo từ loại: V2 / V3 / V-ing / ngôi 3 số ít, số nhiều, so sánh hơn và so sánh nhất;
  - các từ cùng gốc kèm nghĩa (ví dụ suspect → suspicion → suspicious → suspiciously).
- **Ví dụ** kèm bản dịch. Từ đang học được tô sáng trong câu, kể cả dạng bất quy tắc ("broke") và cụm động từ bị tách ("pick you up").
- **Cách nhớ:** tách gốc từ (pro + gress → tiến bộ), cách đọc gần đúng, mẹo phân biệt từ dễ nhầm (quiet / quite, weather / whether, raise / rise).
- **Thẻ ngược (không bắt buộc):** gõ "y" vào trường `AddReverse` để có thêm thẻ VI → EN dạng gõ đáp án.

So với tài liệu gốc, bộ thẻ đã sửa các nghĩa sai hoặc bị thiếu (receipt, truck, sweater, resort, mood...) và khôi phục các mục bị lỗi định dạng (number).

### Tự build lại bộ thẻ

Pipeline nằm trong [`vocab-3000/`](vocab-3000). File PDF gốc không được đưa vào repo.

```bash
pip install anki eng_to_ipa lemminflect
pdftotext -layout "3000-tu-vung.pdf" vocab-3000/raw.txt
cd vocab-3000
python3 parse.py                        # raw.txt -> entries.json (tách từ, từ loại, IPA, nghĩa)
python3 enrich.py                       # nhóm từ cùng gốc, IPA, biến thể, chia 36 phần -> enriched.json
python3 build_deck.py out.apkg          # ghép nội dung gen/*.txt + extras.txt -> .apkg
python3 todo.py 50                      # (tuỳ chọn) liệt kê các mục chưa có nội dung
```

| File | Vai trò |
|---|---|
| `gen/*.txt` | Nội dung từng từ: `số \| ví dụ \| dịch \| cách nhớ \| dạng thêm \| nghĩa sửa`. Ghi `=` ở cột cách nhớ để tự sinh cách nhớ từ tiền tố và hậu tố |
| `extras.txt` | Các dạng từ bổ sung cho những từ không có từ cùng gốc trong danh sách |
| `split.txt` | Những từ bị thuật toán nhóm nhầm vào cùng gốc (ví dụ "shower" không thuộc nhóm "show") |
| `notetype/` | CSS của thẻ và script tô sáng từ trong câu ví dụ |

---

## Cấu trúc repo

```text
.
├── quan_dashboard/          # add-on giao diện + game Linh Thú Pixel
│   ├── __init__.py          # hook vào DeckBrowser, Overview, Reviewer, toolbar
│   ├── dashboard.py         # thống kê, heatmap, dự báo
│   ├── game.py              # logic game, lưu trạng thái trong collection
│   └── web/                 # CSS, JS (koi.js, fx.js, game_*.js), wallpaper
├── quan_card_studio/        # add-on tạo bài tập
│   ├── maker.py             # cửa sổ xưởng tạo thẻ
│   ├── builder.py           # chuyển dữ liệu form thành note
│   ├── notetypes.py         # tạo và cập nhật note type "Quân · ..."
│   ├── tpl/                 # template mặt trước/sau + qc.js, qc.css
│   └── web/maker.html       # giao diện xưởng
├── vocab-3000/              # pipeline build bộ thẻ 3000 từ
├── dist/                    # file .ankiaddon và .apkg đã đóng gói
└── screenshots/
```

## Ghi chú kỹ thuật

- **Kính mờ giả:** `backdrop-filter` rất nặng khi QtWebEngine chạy compositing bằng phần mềm. Thay vào đó, add-on dùng một ảnh nền đã làm mờ sẵn (blur bằng Qt, cache trong `user_files/`) với `background-attachment: fixed`. Kết quả nhìn như kính thật nhưng gần như không tốn GPU.
- **Hồ cá thích ứng:** khi khởi động, `koi.js` đo nhanh sức máy. Trên máy yếu, cá chỉ bơi khi người dùng ngồi yên; khi cuộn, rê chuột hay gõ phím thì canvas dừng, để thao tác luôn mượt.
- **Vòng lặp animation tự nghỉ:** các vòng `requestAnimationFrame` của game và hiệu ứng tự giãn nhịp khi không có gì chuyển động hoặc khi tab bị ẩn.
- **Thẻ dùng chung template:** Card Studio dùng cùng một `qc.js` cho mọi dạng bài. Thứ tự trộn đáp án trắc nghiệm được giữ nhất quán giữa mặt trước và mặt sau. Âm thanh dùng `[sound:]` của Anki làm phương án dự phòng.
- **Kiểm thử:** add-on được chạy trong Anki thật trên `xvfb`, điều khiển bằng một add-on driver để tạo thẻ, ôn thẻ, đo FPS và chụp màn hình. Toàn bộ ảnh trong repo được chụp theo cách này.

## Hạn chế đã biết

- QtWebEngine của Anki không phát được video H.264 (`.mp4`) và âm thanh AAC ngay trên thẻ. Nên dùng `.webm`, `.mp3`, `.ogg`, `.wav`, hoặc link YouTube.
- Nút phát âm dùng giọng đọc của hệ điều hành. Trên Windows cần có giọng English (US): **Settings → Time & language → Speech**.
- Tài liệu gốc có một số từ bị lặp (unexpected, pint, penny...). Bộ thẻ giữ nguyên để đủ số mục.
- Phiên âm chủ yếu theo giọng Mỹ (sinh bằng `eng_to_ipa`). Khoảng 25 cụm từ và từ viết tắt được gõ tay.
- Khoảng 200 từ chức năng (of, the, thứ, tháng, tiền tố) không có mục "Các dạng từ" vì thật sự không có dạng khác.

## Tác giả

**Quân** ([@NguyenHongQuan2k6](https://github.com/NguyenHongQuan2k6)), sinh viên Khoa học Máy tính chuyên ngành AI, Đại học FPT Đà Nẵng.
