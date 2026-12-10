# PROMPT NGHIÊN CỨU: KIỂM TRA, THỬ NGHIỆM VÀ CHỨNG NHẬN PHƯƠNG TIỆN ĐƯỜNG SẮT ĐÔ THỊ (LOẠI TÀU ĐIỆN NHẸ LRT/TRAM) THEO HỆ THỐNG CỦA TRUNG QUỐC – THAM CHIẾU DỰ ÁN LRT PHÚ QUỐC

> **Cách dùng:** Sao chép toàn bộ phần nằm giữa `=== BẮT ĐẦU PROMPT ===` và `=== KẾT THÚC PROMPT ===` rồi dán vào công cụ AI có khả năng tìm kiếm web / nghiên cứu sâu (Claude Deep Research, ChatGPT Deep Research, Perplexity…). Có thể chỉnh các tham số ở mục 0 trước khi dán.
>
> **Thông tin đối tượng (theo báo chí, cần xác minh thêm):** tuyến LRT Phú Quốc dài khoảng 18 km, 6 ga, nối sân bay quốc tế Phú Quốc với Trung tâm Hội nghị APEC và Nam đảo, đầu tư theo hình thức BOT, dự kiến hoàn thành quý II/2027. Phương tiện do CRRC Đại Liên (中车大连机车车辆有限公司) sản xuất, 14 đoàn tàu, mỗi đoàn 3 toa, tốc độ thiết kế 70–100 km/h. Nguồn: [Tạp chí Công Thương](https://tapchicongthuong.vn/sun-group-ky-ket-voi-tap-doan-xe-lua-crrc--dai-lien--phat-trien-tau-dien-do-thi-lrt-phu-quoc-399884.htm), [VietnamPlus](https://www.vietnamplus.vn/apec-2027-chi-tiet-tuyen-tau-dien-nhe-lrt-dau-tien-tai-phu-quoc-dan-thanh-hinh-post1127993.vnp), [Báo Đầu tư](https://baodautu.vn/tap-doan-xe-lua-hang-dau-trung-quoc-hop-tac-sun-group-phat-trien-tuyen-tau-dien-do-thi-lrt-phu-quoc-d491407.html).
>
> Phần "Gợi ý điểm xuất phát" ở cuối prompt chỉ là đầu mối để AI kiểm chứng, **không phải kết luận**. AI phải tự xác minh hiệu lực và số hiệu từng văn bản, tiêu chuẩn.

---

~~~~text
=== BẮT ĐẦU PROMPT ===

## 0. THAM SỐ NGHIÊN CỨU (có thể chỉnh)

- Đối tượng phương tiện: đoàn tàu điện nhẹ / tàu điện mặt đất hiện đại (轻轨车辆 / 现代有轨电车 / 中低运量城市轨道交通车辆), loại 3 toa (hoặc 3 mô-đun), tốc độ thiết kế 70–100 km/h, chạy trên tuyến đường sắt đô thị (có đoạn trên cao), do nhà sản xuất Trung Quốc (CRRC Đại Liên – 中车大连机车车辆有限公司) chế tạo và XUẤT KHẨU sang Việt Nam cho tuyến LRT Phú Quốc. Các thông số khác (khổ đường, phương thức cấp điện: lưới điện trên cao / ray thứ ba / siêu tụ / pin; sàn thấp hay sàn cao; tải trục) cần được AI tìm hiểu và nêu rõ, vì chúng quyết định bộ tiêu chuẩn và hạng mục thử nghiệm áp dụng.
- Trọng tâm nội dung: KIỂM TRA – THỬ NGHIỆM – CHỨNG NHẬN phương tiện (thử nghiệm linh kiện, thử nghiệm kiểu loại, thử nghiệm xuất xưởng, chạy thử, nghiệm thu, đánh giá an toàn độc lập, chứng nhận sản phẩm). Các nội dung khác (đầu tư, khai thác thương mại) chỉ nêu khi liên quan trực tiếp.
- Phạm vi hệ thống: (1) cơ chế của Trung Quốc đối với phương tiện đường sắt đô thị cùng loại dùng trong nước; (2) thực tiễn thử nghiệm, chứng nhận phương tiện xuất khẩu của nhà sản xuất Trung Quốc (theo tiêu chuẩn IEC/EN hoặc theo yêu cầu nước nhập khẩu); (3) đối chiếu với yêu cầu kiểm tra, chứng nhận của Việt Nam để phục vụ đăng kiểm phương tiện cho tuyến LRT Phú Quốc.
- Thời điểm tham chiếu: văn bản, tiêu chuẩn còn hiệu lực tại thời điểm nghiên cứu.
- Ngôn ngữ đầu ra: tiếng Việt; thuật ngữ chuyên ngành kèm nguyên văn tiếng Trung (chữ Hán giản thể) và tiếng Anh.
- Người đọc: cán bộ đăng kiểm / quản lý nhà nước về đường sắt của Việt Nam, cần biết phương tiện loại này ở Trung Quốc phải qua những phép kiểm tra, thử nghiệm, chứng nhận nào, ai làm, theo văn bản nào, để xác định những hồ sơ, báo cáo thử nghiệm có thể yêu cầu nhà sản xuất cung cấp và những nội dung phải kiểm tra lại tại Việt Nam.

## 1. VAI TRÒ CỦA BẠN

Bạn là chuyên gia về thử nghiệm, chứng nhận và đánh giá an toàn phương tiện đường sắt đô thị, đọc thông thạo tiếng Trung, am hiểu hệ thống quản lý đường sắt đô thị của Trung Quốc, bộ tiêu chuẩn GB/CJ/CJJ/T/CAMET và tiêu chuẩn quốc tế IEC/EN áp dụng cho phương tiện xuất khẩu. Bạn làm việc theo chuẩn mực báo cáo kỹ thuật: mọi khẳng định quan trọng đều có nguồn, phân biệt rõ "bắt buộc theo pháp luật" với "yêu cầu hợp đồng" và "thông lệ ngành".

## 2. MỤC TIÊU NGHIÊN CỨU

Làm rõ toàn bộ chuỗi kiểm tra – thử nghiệm – chứng nhận mà một đoàn tàu điện nhẹ (loại như phương tiện tuyến LRT Phú Quốc) phải trải qua, từ khi thiết kế, chế tạo tại nhà máy ở Trung Quốc đến khi được phép đưa vào vận hành, và duy trì điều kiện an toàn kỹ thuật trong khai thác. Trả lời 3 nhóm câu hỏi:

1. **Dòng chảy kiểm tra – thử nghiệm – chứng nhận:** gồm những bước, cửa kiểm soát (gate) nào; thứ tự; điều kiện đầu vào/đầu ra; tiêu chí đạt/không đạt; kết quả được cấp (báo cáo thử nghiệm, giấy chứng nhận, biên bản, chứng chỉ an toàn).
2. **Vai trò từng bên trong dòng chảy:** ai thực hiện thử nghiệm, ai chứng kiến, ai đánh giá, ai cấp chứng nhận, ai chấp thuận cho vận hành, ai chịu trách nhiệm pháp lý.
3. **Văn bản cần thiết:** văn bản pháp lý làm căn cứ; tiêu chuẩn kỹ thuật cho từng hạng mục thử; hồ sơ, biểu mẫu, chứng chỉ phải lập, nộp hoặc được cấp ở từng bước.

## 3. CÂU HỎI NGHIÊN CỨU CHI TIẾT

### 3.1. Xác định đối tượng và phân loại
- Phương tiện tuyến LRT Phú Quốc thuộc loại nào trong hệ phân loại đường sắt đô thị của Trung Quốc (地铁, 轻轨, 现代有轨电车, 中低运量系统…)? Thông số kỹ thuật chính đã công bố (khổ đường, cấp điện, kết cấu thân xe, sàn, bogie, tải trục, sức chở). Có mẫu tàu nào tương tự của CRRC Đại Liên đang chạy ở Trung Quốc hoặc nước khác không (để làm căn cứ kế thừa kết quả thử nghiệm kiểu loại)?
- Việc phân loại này dẫn đến bộ quy định và tiêu chuẩn nào được áp dụng?

### 3.2. Khung pháp lý và thể chế của Trung Quốc đối với phương tiện đường sắt đô thị
- Cơ quan quản lý: 交通运输部 (运输服务司 / đơn vị phụ trách 城市轨道交通), 住房和城乡建设部 (về xây dựng, tiêu chuẩn CJ/CJJ), chính quyền địa phương (城市轨道交通运营主管部门), 国家市场监督管理总局 / 国家认监委 (CNCA) về chứng nhận, công nhận. Phân biệt với cơ chế của 国家铁路局 đối với đường sắt quốc gia (cấp 型号合格证/制造许可证), và giải thích vì sao/khi nào phương tiện đường sắt đô thị KHÔNG thuộc cơ chế cấp phép đó.
- Các quy chương chủ chốt: quy định quản lý vận hành đường sắt đô thị, quy định về đánh giá an toàn trước khi vận hành ban đầu (初期运营前安全评估), quy định về đánh giá an toàn trước khi vận hành chính thức (正式运营前安全评估), quy định về quản lý thiết bị đường sắt đô thị, nếu có.
- Cơ chế chứng nhận sản phẩm đường sắt đô thị: chứng nhận tự nguyện hay bắt buộc; vai trò của 中国城市轨道交通协会 (CAMET) và tổ chức chứng nhận của hiệp hội (城轨装备认证), CRCC (中铁检验认证中心) đối với sản phẩm đường sắt đô thị; chứng nhận 3C (CCC) đối với linh kiện điện; các chứng nhận khác (phòng cháy, thiết bị chịu áp lực, an toàn tín hiệu SIL).

### 3.3. Các bước kiểm tra – thử nghiệm – chứng nhận (phân tích theo cùng một khuôn)
Với mỗi bước dưới đây, nêu: mục đích; chủ thể thực hiện; bên chứng kiến/giám sát; bên đánh giá/phê duyệt; điều kiện tiên quyết; danh mục hạng mục thử chính; tiêu chuẩn áp dụng (GB/CJ/TB/T/CAMET và IEC/EN tương đương); tiêu chí đạt; kết quả đầu ra; căn cứ pháp lý; thời gian thực hiện điển hình.

1. **Thẩm định thiết kế và quản lý an toàn hệ thống:** quy trình RAMS (EN 50126 / GB/T 21562), phân tích nguy hiểm, hồ sơ an toàn (safety case), mức SIL cho hệ thống liên quan an toàn; vai trò của đánh giá an toàn độc lập (ISA / 独立安全评估).
2. **Thử nghiệm, chứng nhận vật liệu và linh kiện:** bogie, bánh xe, trục, khung bogie, hệ thống phanh, bộ kéo/biến đổi điện, động cơ, hệ thống lưu trữ năng lượng (pin/siêu tụ nếu có), cửa, ghép nối, vật liệu nội thất (phòng cháy), hàn kết cấu (chứng nhận hàn EN 15085 / ISO 3834); phân biệt chứng nhận bắt buộc và tự nguyện.
3. **Thử nghiệm kiểu loại đoàn tàu (型式试验 / type test):** tối thiểu nêu rõ các nhóm: độ bền kết cấu thân xe và khung bogie (tĩnh, mỏi); an toàn va chạm (crashworthiness); động lực học, an toàn chạy, chống trật bánh; thông qua đường cong nhỏ, dốc lớn; kéo và phanh (quãng đường phanh, phanh khẩn cấp, phanh trên dốc, chống trượt); cấp điện và tiêu thụ năng lượng; tương thích điện từ (EMC); tiếng ồn và rung; điều hòa không khí, thông gió; an toàn cháy; đo khổ giới hạn (限界); cân xe, tải trục; hệ thống điều khiển, mạng tàu (TCMS); tín hiệu trên tàu (ATP/ATO/CBTC hoặc hệ thống tương ứng); thử khả năng thoát hiểm, cứu hộ. Thử nghiệm nào làm trên bệ thử, thử nào làm trên đường thử của nhà máy, thử nào phải làm trên tuyến thực tế.
4. **Thử nghiệm xuất xưởng / thử nghiệm thường lệ (例行试验 / routine test) và FAT:** cho từng đoàn tàu; hạng mục; ai chứng kiến (chủ đầu tư, tư vấn giám sát, đơn vị đăng kiểm nước nhập khẩu); giám sát chế tạo tại nhà máy (驻厂监造); giám định đoàn tàu đầu tiên (首列检验/首件鉴定).
5. **Vận chuyển, lắp ráp, chạy thử tại công trường (nước nhập khẩu):** thử nghiệm tĩnh (静态调试), thử nghiệm động (动态调试), chạy thử tích hợp hệ thống (系统联调联试), chạy thử không tải (试运行) – thời gian, quãng đường yêu cầu; thử nghiệm tương thích với hạ tầng (ray, cấp điện, tín hiệu, ke ga).
6. **Đánh giá an toàn và chấp thuận đưa vào vận hành:** ở Trung Quốc, ai đánh giá, ai chấp thuận vận hành ban đầu và vận hành chính thức; hồ sơ phải có. Với phương tiện xuất khẩu, nhà sản xuất Trung Quốc thường cung cấp những hồ sơ, chứng chỉ gì để nước nhập khẩu chấp thuận.
7. **Kiểm tra trong quá trình khai thác:** kiểm tra định kỳ, bảo dưỡng theo cấp (修程), kiểm tra sau sửa chữa lớn, cải tạo; thời hạn kiểm định; giám sát của cơ quan quản lý.

### 3.4. Vai trò từng bên
Lập danh sách các bên tham gia, tối thiểu gồm:
- Phía Trung Quốc: 交通运输部 và cơ quan quản lý đường sắt đô thị địa phương; 国家认监委 (CNCA) và 中国合格评定国家认可委员会 (CNAS); tổ chức chứng nhận (CRCC, tổ chức chứng nhận của CAMET…); phòng thử nghiệm được công nhận (CNAS/CMA), ví dụ 中国铁道科学研究院 và 国家铁道试验中心, các trung tâm thử nghiệm của CRRC, các viện thử nghiệm của trường đại học (西南交通大学, 北京交通大学…); tổ chức đánh giá an toàn độc lập (ISA) trong nước và quốc tế (TÜV, Bureau Veritas, SGS, Lloyd's Register…); nhà sản xuất (CRRC Đại Liên) và nhà cung cấp linh kiện; chủ đầu tư/đơn vị vận hành.
- Phía Việt Nam (để đối chiếu): chủ đầu tư BOT, đơn vị vận hành, tư vấn giám sát, cơ quan đăng kiểm đường sắt, cơ quan quản lý nhà nước về đường sắt đô thị, chính quyền địa phương (đặc khu Phú Quốc và cấp tỉnh theo địa giới hành chính hiện hành – cần xác minh).

Với mỗi bên nêu: tư cách pháp lý, thẩm quyền, trách nhiệm, đầu vào nhận được, đầu ra tạo ra, căn cứ pháp lý.

### 3.5. Văn bản và hồ sơ
- Văn bản pháp lý Trung Quốc: số hiệu, tên gốc tiếng Trung, tên tiếng Việt, cơ quan ban hành, ngày ban hành/hiệu lực, tình trạng hiệu lực, điều khoản liên quan, áp dụng cho bước nào.
- Tiêu chuẩn kỹ thuật: theo từng hạng mục thử ở mục 3.3; đặt song song tiêu chuẩn Trung Quốc và tiêu chuẩn IEC/EN tương đương; nêu tiêu chuẩn nào thường được ghi trong hợp đồng xuất khẩu.
- Hồ sơ của nhà sản xuất: hồ sơ thiết kế, báo cáo phân tích an toàn, kế hoạch thử nghiệm (test plan), quy trình thử (test procedure), báo cáo thử nghiệm kiểu loại, báo cáo thử xuất xưởng từng đoàn, giấy chứng nhận linh kiện, chứng nhận hệ thống chất lượng (ISO 9001, ISO/TS 22163 – IRIS), chứng nhận hàn, giấy chứng nhận xuất xưởng/hợp quy, hồ sơ lý lịch phương tiện, tài liệu vận hành – bảo dưỡng.

## 4. YÊU CẦU VỀ NGUỒN VÀ KIỂM CHỨNG

- Ưu tiên nguồn chính thức: flk.npc.gov.cn; gov.cn; mot.gov.cn; mohurd.gov.cn; samr.gov.cn và cnca.gov.cn; openstd.samr.gov.cn; std.samr.gov.cn; trang của CAMET (camet.org.cn), CRCC (crcc.cn), CRRC và CRRC Đại Liên; cơ sở dữ liệu IEC (iec.ch) và CEN.
- Nguồn Việt Nam: thuvienphapluat.vn, vbpl.vn, trang của Bộ Xây dựng và Cục Đăng kiểm Việt Nam; thông tin dự án từ báo chí chính thống.
- Nguồn thứ cấp (bài báo CNKI, luận văn, tài liệu hội thảo, báo cáo của nhà sản xuất) chỉ dùng để giải thích thực tiễn và phải ghi rõ là nguồn thứ cấp.
- Mỗi khẳng định về nghĩa vụ pháp lý phải trích đến điều, khoản cụ thể.
- Kiểm tra tình trạng hiệu lực từng văn bản và phiên bản tiêu chuẩn (năm ban hành).
- Không suy đoán số hiệu. Nếu không xác minh được, ghi "[CHƯA XÁC MINH]" và nêu cách kiểm chứng.
- Phân biệt rõ: (A) bắt buộc theo pháp luật Trung Quốc; (B) yêu cầu theo hợp đồng/tiêu chuẩn do chủ đầu tư chọn; (C) thông lệ kỹ thuật của nhà sản xuất; (D) yêu cầu bắt buộc của Việt Nam.

## 5. SẢN PHẨM ĐẦU RA YÊU CẦU

**Phần I. Tóm tắt điều hành** (≤ 1 trang): mô hình kiểm tra – thử nghiệm – chứng nhận phương tiện loại LRT/tram của Trung Quốc và những điểm cần lưu ý khi tiếp nhận phương tiện cho Phú Quốc, trong 10–15 gạch đầu dòng.

**Phần II. Đối tượng và khung pháp lý:** phân loại phương tiện; sơ đồ phân cấp văn bản; sơ đồ tổ chức các cơ quan, tổ chức liên quan.

**Phần III. Sơ đồ dòng chảy kiểm tra – thử nghiệm – chứng nhận:**
- Vẽ bằng mã **Mermaid** (`flowchart TD`), dùng `subgraph` cho từng giai đoạn: Thiết kế & an toàn hệ thống → Linh kiện → Thử nghiệm kiểu loại → Chế tạo & thử xuất xưởng (FAT) → Vận chuyển & lắp ráp → Thử tĩnh/động/tích hợp tại tuyến → Đánh giá an toàn & chấp thuận vận hành → Kiểm tra trong khai thác.
- Hình thoi cho điểm quyết định (đạt/không đạt), ghi tên báo cáo/chứng chỉ ở đầu ra mỗi cửa kiểm soát, đánh mã bước (B1, B2…).
- Vẽ thêm **sơ đồ làn bơi (swimlane)** theo các bên (Mermaid `flowchart LR` với subgraph theo từng bên, hoặc `sequenceDiagram`), thể hiện rõ đoạn nào diễn ra tại Trung Quốc và đoạn nào tại Việt Nam.
- Bảng mô tả bước: | Mã bước | Tên bước (VN / 中文) | Địa điểm (TQ/VN) | Chủ thể thực hiện | Bên chứng kiến/giám sát | Bên đánh giá/phê duyệt | Đầu vào | Đầu ra | Tiêu chí đạt | Căn cứ pháp lý | Tiêu chuẩn |

**Phần IV. Ma trận thử nghiệm:** | STT | Hạng mục thử | Loại thử (linh kiện / kiểu loại / thường lệ / tại tuyến) | Tiêu chuẩn TQ | Tiêu chuẩn IEC/EN tương đương | Nơi thử (bệ thử / đường thử nhà máy / tuyến thực tế) | Đơn vị thử | Bên chứng kiến | Báo cáo đầu ra | Có thể kế thừa từ mẫu tàu tương tự? |

**Phần V. Vai trò các bên:**
- Bảng mô tả từng bên (tư cách pháp lý, thẩm quyền, trách nhiệm, căn cứ).
- **Ma trận RACI**: hàng = mã bước, cột = các bên; R (thực hiện), A (phê duyệt/chịu trách nhiệm cuối), C (tham vấn), I (được thông báo).

**Phần VI. Danh mục văn bản:**
- Bảng 1 – Văn bản pháp lý Trung Quốc: | STT | Số hiệu | Tên gốc (中文) | Tên tiếng Việt | Cơ quan ban hành | Ngày ban hành / hiệu lực | Tình trạng | Điều khoản liên quan | Áp dụng cho bước | Link |
- Bảng 2 – Tiêu chuẩn kỹ thuật: | STT | Mã tiêu chuẩn | Tên (中文 / VN) | Phạm vi | Bắt buộc/khuyến nghị | Hạng mục thử | Tương đương IEC/EN | Link |
- Bảng 3 – Hồ sơ, báo cáo, chứng chỉ: | Bước | Tên hồ sơ/chứng chỉ | Bên lập | Bên nhận/cấp | Nội dung chính | Thời hạn hiệu lực | Có cần dịch/hợp pháp hóa khi nộp ở VN? |

**Phần VII. Đối chiếu với Việt Nam cho tuyến LRT Phú Quốc:**
- Yêu cầu kiểm tra, chứng nhận chất lượng, an toàn kỹ thuật và bảo vệ môi trường đối với phương tiện đường sắt đô thị nhập khẩu theo pháp luật Việt Nam hiện hành (Luật Đường sắt mới nhất đang có hiệu lực, nghị định, thông tư và quy chuẩn QCVN về phương tiện đường sắt đô thị) – nêu rõ văn bản nào cần người dùng tự kiểm chứng.
- Bảng so sánh: | Bước trong quy trình TQ | Bước tương ứng ở VN | Cơ quan VN | Hồ sơ TQ có thể sử dụng | Nội dung phải kiểm tra/thử lại tại VN | Khác biệt / rủi ro | Gợi ý |
- Danh sách kiểm tra (checklist) hồ sơ nên yêu cầu nhà sản xuất cung cấp khi đăng kiểm phương tiện nhập khẩu.

**Phần VIII. Thuật ngữ:** bảng Trung – Việt – Anh (tối thiểu 40 thuật ngữ về thử nghiệm, chứng nhận).

**Phần IX. Danh mục nguồn tham khảo:** đánh số, có link, ngày truy cập; đánh dấu nguồn chính thức / thứ cấp.

**Phần X. Hạn chế và điểm chưa xác minh.**

## 6. QUY TẮC TRÌNH BÀY

- Tiếng Việt chuẩn mực, văn phong hành chính – kỹ thuật; thuật ngữ lần đầu xuất hiện ghi kèm chữ Hán và tiếng Anh.
- Bảng dùng Markdown; mã Mermaid đặt trong khối ```mermaid.
- Mỗi khẳng định pháp lý, kỹ thuật có chú thích nguồn dạng [n].
- Không bịa đặt. Khi các nguồn mâu thuẫn, trình bày cả hai và nêu nguồn nào có giá trị pháp lý cao hơn.

## 7. GỢI Ý ĐIỂM XUẤT PHÁT (chỉ để kiểm chứng, không mặc nhiên đúng)

- Trung Quốc – quản lý: 《城市轨道交通运营管理规定》 (交通运输部); 《城市轨道交通初期运营前安全评估管理暂行办法》 và 《城市轨道交通初期运营前安全评估规范》; 国务院办公厅关于保障城市轨道交通安全运行的意见 (2018); quy định về chứng nhận sản phẩm của CNCA; quy tắc chứng nhận sản phẩm đường sắt đô thị của CAMET và CRCC.
- Trung Quốc – tiêu chuẩn phương tiện: GB/T 7928 (地铁车辆通用技术条件); CJ/T 417 (低地板有轨电车车辆通用技术条件); GB/T 14894 (城市轨道交通车辆组装后的检查与试验规则); GB 50157 (地铁设计规范); tiêu chuẩn đoàn thể T/CAMET về phương tiện và thử nghiệm; GB/T 21562 (RAMS); GB/T 24338 (EMC đường sắt).
- Quốc tế (thường dùng cho xuất khẩu): IEC 61133 (thử nghiệm phương tiện sau khi hoàn thành, trước khi khai thác); EN 50126/50128/50129 (RAMS, phần mềm, an toàn); EN 12663 (kết cấu thân xe); EN 15227 (va chạm); EN 14363 (động lực học); EN 13452 / EN 14531 (phanh); EN 45545 (phòng cháy); EN 50121 (EMC); EN 50155 (thiết bị điện tử); IEC 61373 (rung, va đập); EN 15085 (hàn); ISO/TS 22163 (IRIS).
- Việt Nam: Luật Đường sắt; các thông tư về kiểm tra chất lượng, an toàn kỹ thuật và bảo vệ môi trường phương tiện giao thông đường sắt; QCVN về phương tiện đường sắt đô thị; cơ quan đăng kiểm đường sắt (sau sắp xếp bộ máy năm 2025 thuộc Bộ Xây dựng – cần xác minh).

=== KẾT THÚC PROMPT ===
~~~~

---

## Ghi chú cho người dùng

- **Chạy theo từng phần nếu công cụ giới hạn độ dài:** lần 1 chạy mục 3.1–3.3 + Phần III, IV (dòng chảy và ma trận thử nghiệm); lần 2 chạy mục 3.4 + Phần V (vai trò, RACI); lần 3 chạy mục 3.5 + Phần VI (văn bản); lần 4 chạy Phần VII (đối chiếu Việt Nam, checklist hồ sơ).
- **Xem sơ đồ Mermaid:** dán mã vào https://mermaid.live, hoặc mở file `.md` trên GitHub/VS Code/Obsidian.
- **Kiểm chứng:** số hiệu văn bản, tiêu chuẩn ở mục 7 và thông số dự án ở đầu file là gợi ý ban đầu, cần đối chiếu với nguồn chính thức trước khi dùng trong văn bản chính thức.
