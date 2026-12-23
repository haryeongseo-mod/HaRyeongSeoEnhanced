# Mod Cập Nhật Không Chính Thức Hạ Linh Tê

![Mod Cập Nhật Không Chính Thức Hạ Linh Tê](site/readme-banner.zh-CN.jpg)

[한국어](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | **Tiếng Việt**

Mod làm phong phú thêm câu chuyện của Hạ Linh Tê.
"Hoạt Hiệp Truyện" là trò chơi của Obb Studio. Xin nói rõ: mod này không phải sản phẩm chính thức mà là mod fan không chính thức.

**Trang tải về: https://haryeongseo-mod.github.io/HaRyeongSeoEnhanced/**

## Nội dung mod

- Khoảng 550.000 chữ cốt truyện riêng và tuyến kết duyên để làm quen và thắt chặt duyên phận với Hạ Linh Tê
- Trận chiến mới, bối cảnh chiến đấu mới và kỹ năng quần chiến
- Võ học bí kíp, vật phẩm và kỹ năng độc quyền mới
- Nhân vật mới, biểu cảm mới, v.v.

## Cài đặt

1. Tải trình cài đặt tiếng Việt `HRS-Installer-VI.exe` tại trang [phiên bản mới nhất](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/releases/latest).
2. Tắt "Hoạt Hiệp Truyện" rồi chạy trình cài đặt.
3. Xác nhận thư mục game rồi bấm "Cài đặt". Trình cài đặt sẽ tự động tải và cài phiên bản mới nhất.
4. Khởi động game.

Đây là trình cài đặt dành riêng cho tiếng Việt: giao diện hiển thị tiếng Việt, và khi cài đặt, ngôn ngữ của mod sẽ được đặt sang tiếng Việt (`Language = vi` trong `BepInEx\config\hrs.modlocale.cfg`). Bản Việt hóa của game ghi đè lên mục ngôn ngữ phồn thể, nên mod không tự nhận ra tiếng Việt.

Nếu trình cài đặt không tải được, hãy tải `HaRyeongSeoEnhanced.zip` ở cùng trang, **giải nén toàn bộ** rồi chạy "하령서 모드 설치기.exe" bên trong. Cách này không tự đặt ngôn ngữ của mod; sau khi chạy game một lần, hãy mở `BepInEx\config\hrs.modlocale.cfg` và sửa thành `Language = vi`.

Nếu xuất hiện thông báo "Windows đã bảo vệ PC của bạn", hãy bấm "Thông tin thêm", sau đó bấm "Vẫn chạy". Nếu có thông báo không thể ghi vào thư mục game, hãy bấm chuột phải vào trình cài đặt và chọn "Chạy với tư cách quản trị viên".

## Cập nhật và gỡ cài đặt

- Cập nhật: chạy lại trình cài đặt và bấm "Cập nhật". Trình cài đặt tải về trước bản v1.3.0 vẫn dùng được, nhưng bạn nên tải lại vì trình cài đặt mới chỉ tải những tệp đã thay đổi.
- Gỡ cài đặt: bấm "Gỡ cài đặt" trong trình cài đặt. Tệp lưu game (save) sẽ không bị xóa.

## Ngôn ngữ khác

Hiện các ngôn ngữ ngoài tiếng Hàn vẫn đang được tiếp tục hoàn thiện. Rất mong cộng đồng cùng tham gia đóng góp.

Sau khi điền vào các tệp dịch, chữ của mod sẽ hiển thị bằng ngôn ngữ đó:

1. Mở `mods\HaRyeongSeoEnhanced\Locale\` trong thư mục game, rồi vào thư mục của ngôn ngữ tương ứng: `zh-CN` là tiếng Trung giản thể, `zh-TW` là tiếng Trung phồn thể, `ja` là tiếng Nhật, `en` là tiếng Anh.
2. Điền bản dịch vào cột `translation` trong `Strings.csv`; cột `korean` là nguyên văn tiếng Hàn. `LuaText.csv` chứa các đoạn văn bản ngắn như tên nhân vật.
3. Lưu CSV ở định dạng UTF-8 rồi khởi động game. Ô để trống sẽ hiển thị nguyên văn tiếng Hàn. Chỉnh sửa khi game đang chạy cũng sẽ có hiệu lực từ câu thoại kế tiếp.

Mod sẽ tự chọn thư mục theo ngôn ngữ của game; khi đã cài bản patch tiếng Nhật hoặc tiếng Anh thì dùng `ja` hoặc `en`. Nếu muốn chỉ định thủ công, hãy đặt `Language` trong `BepInEx\config\hrs.modlocale.cfg`, ví dụ `Language = zh-CN`. Hướng dẫn chi tiết xem tại [Locale/README.md](Locale/README.md).

Bản gốc của các tệp dịch nằm trong thư mục [Locale](Locale) của repository này. Khi cập nhật mod, thư mục `Locale` sẽ bị thay thế, vì vậy hãy lưu bản dịch của bạn ở nơi khác. Chúng tôi hoan nghênh bạn gửi bản dịch qua [Pull Request](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/pulls) và sẽ đưa vào phiên bản kế tiếp. Nếu không tiện gửi PR, bạn cũng có thể tải tệp CSV lên mục [Issues](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/issues).

## Lưu ý

- Mod này có quy mô lớn, dùng chung với các mod khác có thể phát sinh sự cố. Những mod khác được chọn trong trình cài đặt sẽ bị chuyển vào Thùng rác khi cài đặt.
- Nên bắt đầu một ván chơi mới.

## Gợi ý khi chơi

1. Tháng Sáu năm thứ nhất, đến nhà bếp
2. Sau đó đi làm thêm ở hậu sơn
3. Đến Không Động Phái du học

Chơi theo thứ tự này là có thể trải nghiệm tuyến truyện Hạ Linh Tê!

## Về việc sử dụng AI

- Mod này có sử dụng AI trong việc viết mã và làm một phần hình ảnh, video.
- Hình ảnh, âm nhạc và lời thoại của game gốc không bị thay thế bằng nội dung do AI tạo ra.
- Toàn bộ nội dung cốt truyện gốc vẫn được giữ nguyên trong game; mod chỉ bổ sung cốt truyện mới liên quan đến Hạ Linh Tê.
- Nếu phía nhà sản xuất yêu cầu, nội dung có thể được chỉnh sửa hoặc ngừng phát hành.

## Gặp sự cố

Vui lòng để lại phản hồi tại [Issues](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/issues) và đính kèm tệp `BepInEx\LogOutput.log` trong thư mục game, việc này rất hữu ích cho việc tìm nguyên nhân.

## Phần mềm bên thứ ba

Tệp cài đặt bao gồm BepInEx, plugin Binarizer và NAudio. Giấy phép của từng thành phần nằm trong thư mục `licenses` của tệp cài đặt.

## Về repository này

Repository này chỉ chứa trang tải về, các tệp dịch và các bản phát hành. Trang tải về nằm trong thư mục `site`, các tệp dịch nằm trong thư mục `Locale`. Mã nguồn của phần chính mod không được công khai.
