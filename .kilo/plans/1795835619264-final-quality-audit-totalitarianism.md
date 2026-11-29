# FINAL QUALITY AUDIT — NGUỒN GỐC CỦA CHỦ NGHĨA TOÀN TRỊ

**Dự án**: The Origins of Totalitarianism – Hannah Arendt (bản dịch VNCH pre-1975)
**Thư mục làm việc**: `translation-project-arendt/`
**Mục tiêu**: Audit → FIX → RE-AUDIT → VERIFY DOCX cho toàn bộ 13 chương, đảm bảo DOCX hoàn chỉnh, chính xác, không lỗi dịch, cấu trúc, định dạng hoặc kỹ thuật.

---

## Bối cảnh hiện tại (từ progress.json + audit files)

- **Tổng 18 mục**: front_matter + 4 prefaces + part_one_intro + ch01-ch13
- **Hoàn tất (HOAN_TAT)**: ch01, ch02, ch03, ch04, ch05, ch06, ch10, ch11, ch12, ch13 + front_matter
- **Đang dịch (translating)**: ch08 (34/219 đoạn), ch09 (0/176 đoạn)
- **structure_verified (chưa dịch v2)**: preface_first_edition, preface_part_one, preface_part_two, preface_part_three, part_one_intro, ch07
- **Master DOCX**: `09_docx/V2-Origins-of-Totalitarianism-MASTER.docx` (654/892 footnotes)
- **Ch08/ch09**: chưa có bản dịch đầy đủ, docx_status = PENDING

## Các vấn đề đã biết từ audit (cần khắc phục trong plan này)

### Critical (ch12) — từ FULL_13_CHAPTER_AUDIT.md
1. Embedded PAGE artifacts trong footnote definitions
2. Inline footnote definitions trong body (fns ¹, ²)
3. Duplicate paragraphs (lines 86-88 ≈ 118-120)
4. English fragments: `preceded`, `giuramento`, `stakes`, `circumscribe`, `counter`, `fantastique`, `altogether`, `autonomous`, `turns out`
5. Cyrillic artifact: `строго speaking`
6. 39 placeholder footnotes (UNVERIFIED)
7. Footnotes 72, 154, 158 thiếu body anchor

### Systemic (tất cả chương)
1. VNCH orthography: `được` passive overuse, `cái` classifier overuse, `rất` vs `quá`, `chính phủ` → `chánh phủ`
2. Cross-page continuity chưa xác thực (14 high-severity trong ch12, 28 trong ch13, 8 trong ch04)
3. Heading detection thiếu (parser tìm thấy 0 heading trong hầu hết chương)
4. Duplicate paragraphs trong ch03, ch05, ch06, ch07, ch10, ch11
5. front_matter + 4 prefaces + part_one_intro thiếu file dịch v2

---

## Hàng mục audit (8 tiêu chí Quality Gate + cấu trúc DOCX)

| # | Tiêu chí | Phương pháp kiểm tra |
|---|----------|---------------------|
| A1 | Encoding | UTF-8, NFC, no BOM, LF; đọc đúng tiếng Việt |
| A2 | Orthography | 0× từ miền Bắc không phù hợp; chuẩn VNCH theo ARENDT_TERMINOLOGY.md |
| A3 | Đồng bộ đoạn | src paragraphs = vi paragraphs; ID khớp 1-1 |
| A4 | Đồng bộ cước chú | markers có defs, không orphan/duplicate, thứ tự 1..N |
| A5 | Không fabricate | Không bịa số trang, trích dẫn; `[ND: ...]` nếu bổ sung |
| A6 | Văn phong tự nhiên | Không dịch máy từng từ; S7 (hiểu ngay), S9 (không cấu trúc ngoại ngữ) |
| A7 | DOCX tồn tại | File `09_docx/V2-CNN_<slug>.docx` sinh bởi build script |
| A8 | DOCX cước chú & bố cục | Footnotes.Count = notes; 9pt, A4, placement đúng đoạn văn |
| B1 | Cấu trúc chương | Thứ tự 1-13 chính xác, không lặp, không mất |
| B2 | Chú thích | Superscript, không chèn nhầm vào thân bài, đúng vị trí |
| B3 | Định dạng | Heading phân cấp, thụt đầu dòng, ngắt trang nhất quán, không ký tự rác |

---

## Quy trình thực hiện (7 giai đoạn)

### Giai đoạn 1: Xác định bản DOCX cuối cùng và nguồn tương ứng
- Xác nhận DOCX cuối cùng: `09_docx/V2-Origins-of-Totalitarianism-MASTER.docx` và các chapter DOCX trong `09_docx/`
- Liệt kê tất cả file nguồn TXT trong `04_translation/v2/` và progress.json
- Xác định chương nào thiếu file dịch v2 (front_matter, 4 prefaces, part_one_intro)
- **Kết quả**: Danh sách nguồn + DOCX cần audit

### Giai đoạn 2: Đọc toàn bộ tài liệu và đối chiếu nguyên tác
- Trích xuất text từ từng DOCX chapter (dùng python-docx)
- So sánh với PDF nguyên tác trang bằng trang (pages mapping trong progress.json)
- Kiểm tra: bỏ sót đoạn, dịch thiếu, dịch sai, tự ý diễn giải
- Kiểm tra từ/câu tiếng Anh, Pháp, Đức còn sót trong thân sách (ngoài những trường hợp nguyên tác cố ý giữ lại)
- **Kết quả**: Danh sách lỗi nội dung/dịch thuật theo chương

### Giai đoạn 3: Lập danh sách lỗi, phân loại theo mức độ nghiêm trọng
- **Critical**: làm sai nghĩa, bỏ lỡ đoạn, lỗi encoding, lỗi DOCX không mở được
- **Major**: lỗi orthography VNCH system-wide, lỗi cước chú vị trí, duplicate paragraph
- **Minor**: văn phong cứng, từ miền Bắc cách dùng, lỗi nhỏ không ảnh hưởng nghĩa
- **Kết quả**: Bảng lỗi chi tiết (chapter, loại, vị trí, mô tả, mức độ)

### Giai đoạn 4: Sửa trực tiếp các lỗi đã xác minh
- Chỉ sửa những gì thực sự sai; không ghi đè nội dung chưa xác định lỗi
- Sửa encoding (UTF-8/NFC/LF)
- Sửa orthography VNCH batch (`chính phủ`→`chánh phủ`, `được` passive, `cái` classifier, `rất`→`quá`)
- Sửa ch12: PAGE artifacts, inline fn defs, duplicates, English fragments, Cyrillic, placeholder fns
- Sửa cross-page continuity (nối đoạn bị ngắt trang)
- Sửa heading hierarchy (Roman H2, Arabic H3, ALL-CAPS H4, chapter title)
- **Kết quả**: File TXT và DOCX đã được sửa

### Giai đoạn 5: Chạy lại toàn bộ quy trình audit sau khi sửa
- Chạy lại kiểm tra 8 tiêu chí Quality Gate cho mỗi chương
- Chạy lại kiểm tra cấu trúc DOCX (heading, footnote, layout)
- Chạy kiểm tra kỹ thuật XML bên trong DOCX
- Mở thử DOCX bằng LibreOffice/python-docx
- **Kết quả**: Báo cáo PASS/FAIL từng chương

### Giai đoạn 6: Kiểm tra lại DOCX hoàn chỉnh (không chỉ dữ liệu trích xuất)
- Mở MASTER DOCX và từng chapter DOCX, kiểm tra hiển thị thực tế
- Kiểm tra footnote placement (mỗi footnote `[N]` nằm ở paragraph tương ứng)
- Kiểm tra không có trang trắng, đoạn vỡ, lỗi hiển thị
- **Kết quả**: Xác nhận DOCX hiển thị chính xác

### Giai đoạn 7: Báo cáo cuối cùng và đánh dấu HOAN_TAT
- Danh sách lỗi phát hiện và cách khắc phục
- Kết quả audit từng chương (1–13)
- Kết quả chú thích, cấu trúc, định dạng, Unicode
- Vấn đề còn tồn tại (nếu có)
- Đường dẫn DOCX cuối cùng đã nghiệm thu
- Cập nhật progress.json (status HOAN_TAT chỉ khi 8 tiêu chí PASS)

---

## Điều kiện nghiệm thu (PASS)

Chỉ đánh dấu PASS khi tất cả sau đây đúng:
- Đủ 13 chương và đúng thứ tự
- Không thiếu hoặc trùng nội dung
- Không còn lỗi dịch thuật nghiêm trọng
- Không còn đoạn ngoại ngữ bị bỏ sót (ngoài trường hợp nguyên tác cố ý giữ lại)
- Chú thích chính xác và đúng vị trí (superscript, không chèn nhầm thân bài)
- Cấu trúc tiêu đề, đoạn văn và định dạng hoàn chỉnh
- DOCX mở được và hiển thị chính xác (LibreOffice/python-docx)
- Toàn bộ lỗi đã sửa và kiểm tra lại

**Không được** đánh dấu PASS dựa trên báo cáo tự động hoặc kiểm tra mẫu.

---

## Rủi ro và ràng buộc

- **Không được commit** trừ khi người dùng yêu cầu rõ ràng
- **Không được ghi đè** bản dịch hiện có nếu chưa xác định lỗi
- **Chỉ làm việc trong** `translation-project-arendt/`
- Ch08 và ch09 chưa có bản dịch đầy đủ — cần hoàn tất dịch trước khi audit FINAL, hoặc đánh dấu là PENDING trong báo cáo cuối
- front_matter + 4 prefaces + part_one_intro thiếu file dịch v2 — cần tạo hoặc đánh dấu SKIP

---

## Kết quả giao付 (deliverables)

1. File plan này (`.kilo/plans/1795835619264-final-quality-audit-totalitarianism.md`)
2. Danh sách lỗi chi tiết theo chương (sau giai đoạn 3)
3. Báo cáo PASS/FAIL từng chương (sau giai đoạn 5)
4. Báo cáo cuối cùng với đường dẫn DOCX đã nghiệm thu (sau giai đoạn 7)
5. Cập nhật `progress.json` với status HOAN_TAT cho các chương đạt đủ 8 tiêu chí

---