# Những gì dùng lại được từ `fcccodebase` cho case Topic 1

Nguồn đã đọc: `fin_success/README.md`, `AGENTS.md`, `security.md`, `sim-bank/README.md`, tài liệu 5C, mô tả hệ thống (`graphify-out/converted/FCC_Mo_ta_he_thong_*.md`), tiêu đề các báo cáo trong `fccresearch/`. Mã nguồn chỉ tra qua graphify (`explain` / `query`), chưa mở file code.

## Kết luận

**Không nên fork nguyên FCC làm MVP.** FCC là một marketplace tài trợ chuỗi cung ứng xuất khẩu có 4 vai trò, PostgreSQL, MFA, RFQ, webhook HMAC, phí, ESG và OCR hải quan. Case chỉ cần đi trọn **một quyết định vốn lưu động** trên dữ liệu có sẵn. Đề còn ghi rõ: độ phức tạp không tự nó được điểm, và Top 4 sẽ phải *mở rộng chính codebase nộp* tại Hackathon. Vì vậy nên làm **repo mới, gọn**, rồi chép lại **pattern và một số module** của FCC.

## Nên lấy (xếp theo giá trị cho tiêu chí chấm)

| # | Từ FCC | Áp vào case | Bao phủ yêu cầu |
|-|-|-|-|
| 1 | **Kiến trúc `@fcc/domain`**: hàm TypeScript thuần dùng chung cho server và UI. *AI không chấm điểm*, kết quả AI luôn cần người xác nhận, AI lỗi thì có fallback theo luật xác định | Lõi deterministic: B(k), buffer, 10 điều kiện Phụ lục A, số tiền/chi phí/điểm. LLM chỉ để giải thích, hỏi đáp và soạn checklist/tờ trình, trên số đã tính | "Meaningful AI, reliable/transparent outputs, handling wrong outputs"; truy vết từng con số |
| 2 | `marketplace.ts`: `matchProduct` (lọc theo điều kiện), `estimateCost`, `tenorOf`, `rankMatches` (theo chi phí / tỷ lệ ứng / thời gian) | Khung cho bước **Evaluate**. Viết lại phần lọc theo đúng 10 điều kiện Phụ lục A và cột `financing_products.csv` | Evaluate; xếp hạng có tham số |
| 3 | `rejection.ts`: `diagnose` + `REJECT_REASONS` (mã lý do từ chối có cấu trúc) | Trả "điều kiện vướng đầu tiên" cho từng sản phẩm (khớp cột `ly_do` của practice set), "**điều kiện chặn VPBank gần nhất**" (mục 6.3), và khuyến nghị có điều kiện "đủ điều kiện P-X nếu bổ sung Y". Bỏ phần paywall `remediation.ts` | 6.3 VPBank alternative; Recommend có điều kiện |
| 4 | `cashflow.ts`: `forecastCash`, `paymentDelays`, `ForecastDriver`; README có "đo sai số dự báo" | Case đã cho sẵn dự báo tuần, nên dùng để làm **kịch bản stress**: khách trả chậm theo `customers.xac_suat_thu` / `dieu_khoan_ngay` và lịch sử `accounts_receivable`. Tách rõ thiếu hụt thực tế với buffer | Forecast "with assumptions" |
| 5 | Mô hình **Consent** (có hạn, theo bên nhận), `viewFor` (lọc dữ liệu theo quyền/consent), `audit()` + nhật ký chuỗi băm, `redactAuditDetail`, log che header bí mật | Bước ghi nhận consent CIC/dữ liệu; cách ly dữ liệu giữa khách hàng (đề trừ điểm nặng nếu rò rỉ chéo); audit log ghi input → phép tính → output; che PII trong prompt và log | 6.4 user protections (cả 5 gạch đầu dòng) |
| 6 | Trợ lý AI: `facts.ts` (gom dữ kiện của chính tổ chức) + `answers.ts` (luật trả lời), từ chối câu hỏi ngoài phạm vi | Pattern **grounded agent**: chỉ trả lời trên facts đã tính, kèm trích nguồn số liệu. Có sẵn guardrail để đưa vào Prompt Engineering Document | Prompt doc, guardrails, edge cases |
| 7 | Tài liệu **5C** (`credit.ts` `scoreSupplier/scoreApplication`): DSCR ≥ 1,3; nợ/VCSH ≤ 3; vốn tự có 15–30%; LTV BĐS ≤ 70%, máy móc ≤ 50%, hàng tồn ≤ 40% (TT 11/2021) | Thẻ **đánh giá rủi ro** để giải thích (không phải kết luận thẩm định). Dùng làm lý do tham số trong BRD; LTV hàng tồn 40% khớp `P-MB-WC.ty_le_ung_truoc = 0.4` | BRD "rules & parameters with rationale" |
| 8 | **sim-bank** (đối tác giả lập đi qua đúng bề mặt API) | Mock CIC / core banking / e-invoice sau một interface, sau này thay bằng thật. Không cần webhook HMAC | 6.1 "external services may be simulated"; sequence diagram |
| 9 | Hai trạng thái MFA "chấp thuận / chốt" và nguyên tắc "**FCC không giữ tiền, không cho vay, không quyết định tín dụng**" | Bước **RM review & approve** trước khi gửi khách (lấy pattern state machine, chưa cần MFA). Câu nguyên tắc dùng nguyên tinh thần cho disclaimer "không phải phê duyệt" | 6.4 human approval, không ngụ ý duyệt vay |
| 10 | `ews.ts` (cảnh báo sớm), `journal.ts` / `statement.ts` | Đưa vào **roadmap** (giai đoạn 8 Monitoring của As-Is) và mục "bank sees signals → proactive alert" | BRD To-Be, roadmap |
| 11 | `fccresearch/`: báo cáo có ngày 22/10/2026, 23 link nguồn; Luật TCTD 32/2024, TT 20/2024 (bao thanh toán), NĐ 52/2024, Luật PCRT 14/2022, Luật BVDLCN 91/2025; đối thủ Bizzi Financing, VT Finance | Nguồn **nghiên cứu thị trường có ngày** cho BRD (30% điểm Business Analysis). Phải kiểm lại từng số: chính báo cáo này đã chỉ ra một số số liệu của hồ sơ FCC chưa khớp | BRD market context, risks, compliance |
| 12 | Tiện ích UI: `lib/format.ts` (`vnd`, `date`), Stepper, `Term` + glossary, tours, Playwright `a11y.spec`; `lib/ai.ts` (khóa AI chỉ ở server, fallback) | UI hành trình nhiều bước: Consent → Analyze → Forecast → Evaluate → Recommend → RM duyệt. Có giải thích thuật ngữ cho chủ hộ kinh doanh | UX; reproducible tests |
| 13 | Quy trình tài liệu agent: `AGENTS.md` + graphify, `security.md`, `vulnerabilities.md` | Áp cùng cách cho repo mới. Bài học bảo mật: khóa chỉ ở `.env` server, không commit `.env`, không cho tệp tải lên chạy inline | Technical documentation |

## Không nên lấy

Marketplace RFQ/báo giá đa tổ chức, MFA/đa tổ chức/đăng ký email, PostgreSQL JSONB + SSE, biểu phí/doanh thu FCC và paywall Pro, ESG, OCR chứng từ hải quan/ECUS, vnstock, crawl nguồn công khai, admin panel/telemetry. Chúng không phục vụ 4 tình huống demo và chỉ làm khó setup tái lập (giám khảo không chạy sản phẩm, nhưng phải đọc được README).

## Lưu ý khi lấy

- **Thuật ngữ và bối cảnh:** FCC dùng supplier/buyer (đơn vị xuất khẩu/bên nhập khẩu). Case xoay quanh SME vay vốn lưu động và RM VPBank, nên phải đổi kiểu dữ liệu và nhãn.
- **AI ngoài:** FCC gọi ollama.com (`gpt-oss:120b`, `gemma4:31b`) và gửi chứng từ ra ngoài. Case yêu cầu che PII *trước khi* vào prompt. Ghi model và tham số thật vào Prompt Engineering Document, vì tài liệu này sẽ được đối chiếu với code.
- **5C và điểm tín dụng:** chỉ hiển thị như *tín hiệu rủi ro / gợi ý cho RM*. Không được tạo cảm giác ngân hàng đã chấm và duyệt (đề trừ điểm nặng).
- **Stack:** nếu giữ TypeScript (Next.js + domain package) thì chép được nhiều nhất. Còn một server Python/Node nhẹ đọc thẳng `working_capital.sqlite` sẽ giúp setup đơn giản hơn.
