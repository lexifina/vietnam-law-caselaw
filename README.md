# Vietnam law: court decisions (án lệ và bản án)

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Vietnam's case law, which global-law reads at `vietnam/national/caselaw/`.

The precedents (án lệ) adopted by the Council of Judges of the Supreme People's Court (Hội đồng Thẩm phán Tòa án nhân dân tối cao), and the judgments and decisions the courts have put forward as precedent sources (nguồn án lệ: Tòa án nhân dân tối cao, its appellate courts, the high courts and provincial courts), as the Supreme People's Court publishes them on its precedent site, anle.toaan.gov.vn. One file and one commit per document, in date order (a precedent is dated the day the Council of Judges adopted it, a judgment the day it was given), each commit credited to the court. Names are in Vietnamese as published. The text is the text layer of the published PDF, except for 111 documents published only as scans (the precedents and some judgments): their text is read by OCR, and each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`). OCR text is checked (the document's own number, a Vietnamese vocabulary test, a date that fits the case number) and held when it fails; scans not yet read are held too. Protected matters (minors, marriage and family, sexual offences, health, asylum) are left out. Layout: `an-le/<year>/<number>.md` for precedents and `<court>/<year>/<number>.md` for judgments, each with YAML front matter (court, date, number, url, source).

Currently: 2,340 documents from 1900-01-01 to 2026-05-21 (80.4% of the 2,909 documents anle.toaan.gov.vn publishes: 90 precedents and 2,819 precedent-source judgments); 527 held back as protected, 9 scans without a text layer waiting.

Not yet included: the court judgments portal congbobanan.toaan.gov.vn (published anonymised judgments of all courts), which does not answer connections from Lexifina's host.

| Court | Documents here |
|---|---:|
| Án lệ (Hội đồng Thẩm phán Tòa án nhân dân tối cao) | 43 |
| Tòa án nhân dân tối cao | 114 |
| Tòa Phúc thẩm Tòa án nhân dân tối cao tại Hà Nội | 13 |
| Tòa Phúc thẩm Tòa án nhân dân tối cao tại Thành phố Hồ Chí Minh | 28 |
| Tòa Phúc thẩm Tòa án nhân dân tối cao tại Đà Nẵng | 30 |
| Tòa án nhân dân cấp cao tại Hà Nội | 359 |
| Tòa án nhân dân cấp cao tại Thành phố Hồ Chí Minh | 775 |
| Tòa án nhân dân cấp cao tại Đà Nẵng | 558 |
| Toà án Quân sự trung ương | 7 |
| Tòa án nhân dân | 1 |
| Tòa án nhân dân thành phố Bắc Giang | 1 |
| Tòa án nhân dân thành phố Cao Bằng | 1 |
| Tòa án nhân dân thành phố Cao Lãnh | 2 |
| Tòa án nhân dân thành phố Cà Mau | 2 |
| Tòa án nhân dân thành phố Cần Thơ | 2 |
| Tòa án nhân dân thành phố Huế | 1 |
| Tòa án nhân dân thành phố Hà Nội | 16 |
| Tòa án nhân dân thành phố Hưng Yên | 1 |
| Tòa án nhân dân thành phố Hải Dương | 1 |
| Tòa án nhân dân thành phố Hải Phòng | 7 |
| Tòa án nhân dân thành phố Hồ Chí Minh | 6 |
| Tòa án nhân dân thành phố Kom Tum | 1 |
| Tòa án nhân dân thành phố Lao Cai | 1 |
| Tòa án nhân dân thành phố Long Xuyên | 2 |
| Tòa án nhân dân thành phố Nam Định | 1 |
| Tòa án nhân dân thành phố Nha Trang | 1 |
| Tòa án nhân dân thành phố Phan Rang - Tháp Chàm | 1 |
| Tòa án nhân dân thành phố Quảng Ngãi | 3 |
| Tòa án nhân dân thành phố Sa Đéc | 1 |
| Tòa án nhân dân thành phố Tam Điệp | 1 |
| Tòa án nhân dân thành phố Thái Nguyên | 2 |
| Tòa án nhân dân thành phố Vũng Tàu | 2 |
| Tòa án nhân dân thành phố Đà Lạt | 1 |
| Tòa án nhân dân thành phố Đà Nẵng | 13 |
| Tòa án nhân dân tỉnh An Giang | 13 |
| Tòa án nhân dân tỉnh Bà Rịa - Vũng Tàu | 12 |
| Tòa án nhân dân tỉnh Bình Dương | 12 |
| Tòa án nhân dân tỉnh Bình Phước | 1 |
| Tòa án nhân dân tỉnh Bình Thuận | 2 |
| Tòa án nhân dân tỉnh Bạc Liêu | 2 |
| Tòa án nhân dân tỉnh Bắc Giang | 4 |
| Tòa án nhân dân tỉnh Bến Tre | 2 |
| Tòa án nhân dân tỉnh Cao Bằng | 3 |
| Tòa án nhân dân tỉnh Cà Mau | 3 |
| Tòa án nhân dân tỉnh Gia Lai | 1 |
| Tòa án nhân dân tỉnh Hoà Bình | 5 |
| Tòa án nhân dân tỉnh Hà Tĩnh | 2 |
| Tòa án nhân dân tỉnh Hưng Yên | 1 |
| Tòa án nhân dân tỉnh Hải Dương | 3 |
| Tòa án nhân dân tỉnh Khánh Hoà | 3 |
| Tòa án nhân dân tỉnh Long An | 2 |
| Tòa án nhân dân tỉnh Lào Cai | 1 |
| Tòa án nhân dân tỉnh Lâm Đồng | 7 |
| Tòa án nhân dân tỉnh Lạng Sơn | 2 |
| Tòa án nhân dân tỉnh Nam Định | 1 |
| Tòa án nhân dân tỉnh Nghệ An | 4 |
| Tòa án nhân dân tỉnh Ninh Thuận | 2 |
| Tòa án nhân dân tỉnh Quảng Ninh | 1 |
| Tòa án nhân dân tỉnh Quảng Trị | 2 |
| Tòa án nhân dân tỉnh Sóc Trăng | 4 |
| Tòa án nhân dân tỉnh Sơn La | 1 |
| Tòa án nhân dân tỉnh Thanh Hoá | 3 |
| Tòa án nhân dân tỉnh Tiền Giang | 1 |
| Tòa án nhân dân tỉnh Trà Vinh | 3 |
| Tòa án nhân dân tỉnh Tuyên quang | 3 |
| Tòa án nhân dân tỉnh Tây Ninh | 5 |
| Tòa án nhân dân tỉnh Vĩnh Long | 3 |
| Tòa án nhân dân tỉnh Vĩnh Phúc | 1 |
| Tòa án nhân dân tỉnh Yên Bái | 2 |
| Tòa án nhân dân tỉnh Điện biên | 3 |
| Tòa án nhân dân tỉnh Đắk Lắk | 4 |
| Tòa án nhân dân tỉnh Đồng Nai | 6 |
| Tòa án nhân dân tỉnh Đồng Tháp | 5 |
| Tòa án nhân dân huyện An Biên | 1 |
| Tòa án nhân dân huyện An Minh | 1 |
| Tòa án nhân dân huyện An Phú | 8 |
| Tòa án nhân dân huyện Ba Tơ | 1 |
| Tòa án nhân dân huyện Bình Lục | 1 |
| Tòa án nhân dân huyện Bình Xuyên | 1 |
| Tòa án nhân dân huyện Bến Cầu | 1 |
| Tòa án nhân dân huyện Bố Trạch | 1 |
| Tòa án nhân dân huyện Châu Phú | 2 |
| Tòa án nhân dân huyện Châu Thành | 4 |
| Tòa án nhân dân huyện Châu Thành A | 1 |
| Tòa án nhân dân huyện Chương Mỹ | 1 |
| Tòa án nhân dân huyện Chợ Mới | 1 |
| Tòa án nhân dân huyện Cái Bè | 1 |
| Tòa án nhân dân huyện Cẩm Giàng | 1 |
| Tòa án nhân dân huyện Cẩm Mỹ | 1 |
| Tòa án nhân dân huyện Diễn Châu | 1 |
| Tòa án nhân dân huyện Duyên Hải | 1 |
| Tòa án nhân dân huyện Dĩ An | 1 |
| Tòa án nhân dân huyện Gia Bình | 1 |
| Tòa án nhân dân huyện Giồng Trôm | 2 |
| Tòa án nhân dân huyện Gò Công Tây | 2 |
| Tòa án nhân dân huyện Hoài Nhơn | 1 |
| Tòa án nhân dân huyện Hoài Đức | 1 |
| Tòa án nhân dân huyện Hoằng Hoá | 1 |
| Tòa án nhân dân huyện Hà Quảng | 1 |
| Tòa án nhân dân huyện Hàm Thuận Bắc | 2 |
| Tòa án nhân dân huyện Hưng Hà | 3 |
| Tòa án nhân dân huyện Hương Trà | 1 |
| Tòa án nhân dân huyện Hướng Hoá | 1 |
| Tòa án nhân dân huyện Hạ Lang | 1 |
| Tòa án nhân dân huyện Hớn Quản | 1 |
| Tòa án nhân dân huyện Kim Bảng | 1 |
| Tòa án nhân dân huyện Kinh Môn | 5 |
| Tòa án nhân dân huyện Kon Plông | 1 |
| Tòa án nhân dân huyện Kỳ Anh | 1 |
| Tòa án nhân dân huyện Long Điền | 1 |
| Tòa án nhân dân huyện Lý Nhân | 2 |
| Tòa án nhân dân huyện Lý Sơn | 1 |
| Tòa án nhân dân huyện Lăk | 1 |
| Tòa án nhân dân huyện Lương Sơn | 1 |
| Tòa án nhân dân huyện Lạc Sơn | 5 |
| Tòa án nhân dân huyện Lộc Bình | 2 |
| Tòa án nhân dân huyện Lộc Ninh | 1 |
| Tòa án nhân dân huyện Mường Ảng | 1 |
| Tòa án nhân dân huyện Mỏ Cày Bắc | 2 |
| Tòa án nhân dân huyện Ngọc Hiển | 1 |
| Tòa án nhân dân huyện Nông Cống | 1 |
| Tòa án nhân dân huyện Nậm Pồ | 10 |
| Tòa án nhân dân huyện Phong Điền | 1 |
| Tòa án nhân dân huyện Phù Cừ | 4 |
| Tòa án nhân dân huyện Phú Bình | 2 |
| Tòa án nhân dân huyện Phú Lương | 1 |
| Tòa án nhân dân huyện Phú Riềng | 1 |
| Tòa án nhân dân huyện Phú Xuyên | 1 |
| Tòa án nhân dân huyện Quảng Xương | 2 |
| Tòa án nhân dân huyện Quỳnh Phụ | 3 |
| Tòa án nhân dân huyện Si Ma Cai | 1 |
| Tòa án nhân dân huyện Sơn Hà | 1 |
| Tòa án nhân dân huyện Sơn Tịnh | 1 |
| Tòa án nhân dân huyện Tam Nông | 5 |
| Tòa án nhân dân huyện Thanh Sơn | 1 |
| Tòa án nhân dân huyện Thuận An | 2 |
| Tòa án nhân dân huyện Thuận Châu | 1 |
| Tòa án nhân dân huyện Thuận Nam | 3 |
| Tòa án nhân dân huyện Tháp Mười | 1 |
| Tòa án nhân dân huyện Thông Nông | 3 |
| Tòa án nhân dân huyện Thạch Hoá | 1 |
| Tòa án nhân dân huyện Thạch Thành | 1 |
| Tòa án nhân dân huyện Thọ Xuân | 1 |
| Tòa án nhân dân huyện Tiền Hải | 1 |
| Tòa án nhân dân huyện Tràng Định | 1 |
| Tòa án nhân dân huyện Trấn Yên | 2 |
| Tòa án nhân dân huyện Trần Đề | 1 |
| Tòa án nhân dân huyện Tánh Linh | 2 |
| Tòa án nhân dân huyện Tân Biên | 1 |
| Tòa án nhân dân huyện Tân Phú | 1 |
| Tòa án nhân dân huyện Tân Thạnh | 1 |
| Tòa án nhân dân huyện Tân Uyên | 1 |
| Tòa án nhân dân huyện Tủa Chùa | 1 |
| Tòa án nhân dân huyện Việt Yên | 1 |
| Tòa án nhân dân huyện Vĩnh Cửu | 1 |
| Tòa án nhân dân huyện Vĩnh Hưng | 1 |
| Tòa án nhân dân huyện Vĩnh Thạnh | 1 |
| Tòa án nhân dân huyện Vạn Ninh | 4 |
| Tòa án nhân dân huyện Vị Xuyên | 4 |
| Tòa án nhân dân huyện Xuân Trường | 2 |
| Tòa án nhân dân huyện Yên Lạc | 1 |
| Tòa án nhân dân huyện Yên Sơn | 1 |
| Tòa án nhân dân huyện Đan Phượng | 1 |
| Tòa án nhân dân huyện Điện Biên | 2 |
| Tòa án nhân dân huyện Điện Biên Đông | 1 |
| Tòa án nhân dân huyện Đoan Hùng | 1 |
| Tòa án nhân dân huyện Đông Anh | 5 |
| Tòa án nhân dân huyện Đầm Dơi | 1 |
| Tòa án nhân dân huyện Đầm Hà | 1 |
| Tòa án nhân dân huyện Đức Hoà | 2 |
| Tòa án nhân dân quận 1 | 2 |
| Tòa án nhân dân quận 11 | 2 |
| Tòa án nhân dân quận 2 | 1 |
| Tòa án nhân dân quận 6 | 2 |
| Tòa án nhân dân quận 7 | 3 |
| Tòa án nhân dân quận 8 | 1 |
| Tòa án nhân dân quận Ba Đình | 1 |
| Tòa án nhân dân quận Bình Thạnh | 2 |
| Tòa án nhân dân quận Bình Tân | 1 |
| Tòa án nhân dân quận Cẩm Lệ | 2 |
| Tòa án nhân dân quận Gò Vấp | 2 |
| Tòa án nhân dân quận Hai Bà Trưng | 2 |
| Tòa án nhân dân quận Hoàng Mai | 1 |
| Tòa án nhân dân quận Hải An | 2 |
| Tòa án nhân dân quận Liên Chiểu | 1 |
| Tòa án nhân dân quận Ninh Kiều | 1 |
| Tòa án nhân dân quận Thanh Khê | 3 |
| Tòa án nhân dân quận Thủ Đức | 1 |
| Tòa án nhân dân quận Tân Bình | 2 |
| Tòa án nhân dân thị xã Bình Long | 1 |
| Tòa án nhân dân thị xã Bình Minh | 1 |
| Tòa án nhân dân thị xã Hồng Ngự | 1 |
| Tòa án nhân dân thị xã Long Mỹ | 1 |
| Tòa án nhân dân thị xã Sông Cầu | 1 |
| Tòa án nhân dân thị xã Thái Hòa | 1 |
| Tòa án nhân dân thị xã Thủ Dầu Một | 1 |
| Tòa án nhân dân thị xã Tây Ninh | 2 |
| Tòa án nhân dân thị xã Vĩnh Châu | 1 |
| Tòa án nhân dân thị xã Đông Hà | 1 |
