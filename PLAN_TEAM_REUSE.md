# Plan cho team — Xây CapWise và tận dụng tối đa repo FCC (`fcccodebase/fin_success`)

Bản 1 · 10/12/2026 · Hạn nộp BTC: **23:59, 23/12/2026** · Đóng băng code: **20/12**

**Đọc kèm:**
- [CONTEXT.md](CONTEXT.md): tóm tắt đề và dữ liệu.
- [PLAN_MENTOR.md](PLAN_MENTOR.md): phương pháp, tình huống, màn hình, API. File này **không nhắc lại**, chỉ nói *lấy gì từ FCC và làm theo quy trình nào*.
- [REUSE_FROM_FCC.md](REUSE_FROM_FCC.md): phân tích chi tiết những gì dùng lại được.
- [MASTER_PLAN_AGENTS.md](MASTER_PLAN_AGENTS.md): việc giao cho AI agent code.
- [MARKET_RESEARCH.md](MARKET_RESEARCH.md): nghiên cứu thị trường nhanh có nguồn (đầu vào BRD và slide).

---

## 1. Nguyên tắc tận dụng (cả team phải theo)

1. **Tạo repo mới, không fork FCC.**
   - FCC là sản phẩm khác: sàn tài trợ chuỗi cung ứng xuất khẩu, PostgreSQL, MFA, RFQ.
   - Lịch sử git FCC từng chứa `server/.env.production` có giá trị thật (xem `security.md`, mục S3). Fork sẽ kéo cả lịch sử đó.
   - Top 4 phải mở rộng codebase nộp, nên repo phải gọn.
2. **Chép file, không chép kiến trúc nặng.** Mỗi file chép sang ghi nguồn trong commit message (`port from fin_success/<đường dẫn>`).
3. **Ba mức tận dụng:**
   - **Chép nguyên**: tiện ích không phụ thuộc kiểu dữ liệu FCC.
   - **Chép rồi sửa**: giữ cấu trúc hàm, đổi kiểu dữ liệu và logic.
   - **Tham khảo**: đọc ý tưởng, tự viết lại.
4. **Đổi thuật ngữ:** FCC dùng *supplier/buyer, đơn vị xuất khẩu/bên nhập khẩu*, case dùng *SME/hộ kinh doanh, khách hàng, nhà cung cấp, RM*. Không để sót chữ FCC trên giao diện hay trong tài liệu.
5. **Không chép bí mật:** `.env*`, `testingcredentials.md`, khóa API, dữ liệu QA. Khóa AI chỉ nằm ở `.env` cục bộ, có `.env.example`.
6. **Hỏi graph trước khi đọc code FCC**, đúng hướng dẫn trong `fin_success/AGENTS.md`:
   ```bash
   cd ~/Downloads/fcccodebase/fin_success
   py=$(cat graphify-out/.graphify_python)
   "$py" -m graphify explain "matchProduct"
   "$py" -m graphify query "..." --budget 1500
   ```

---

## 2. Stack chốt (kế thừa FCC để team quen tay)

| Lớp | Chọn | Kế thừa từ FCC | Khác FCC |
|-|-|-|-|
| Engine | `packages/domain`: TypeScript thuần + vitest | Cấu trúc `@fcc/domain`, cách test | Kiểu dữ liệu mới theo dataset BTC |
| Web + API | **Next.js 16 + React 19**, API viết bằng route handler `app/api/*` trong cùng tiến trình | `web/` của FCC: lucide-react, layout, `components/ui`, Playwright | **Bỏ Fastify + PostgreSQL**: một tiến trình để dễ tái lập |
| Dữ liệu | `working_capital.sqlite` của BTC, chỉ đọc, qua `node:sqlite` (Node ≥ 22.13). Lưu duyệt/consent/audit vào `app.sqlite` riêng | — | Không cần dựng DB |
| AI | Lớp `ai.ts` port từ FCC: `chat`, `parseJson`, `runAi(real, fallback)`; model mặc định giống FCC (`gpt-oss:120b` qua ollama.com, khóa ở server) | `web/src/lib/ai.ts`, proxy `/api/ollama` trong `server/src/routes/business.ts` | Thêm lớp che PII + bộ kiểm số + tool-use |
| Test | vitest (engine, API), Playwright (e2e + a11y) | `packages/domain/tests`, `web/e2e/a11y.spec.ts` | Thêm test khớp practice set |

> Quyết định mở: dùng model ollama.com như FCC hay đổi sang nhà cung cấp khác. Lớp `ai.ts` chỉ có một hàm `chat` nên đổi rất rẻ. Chốt trước 13/12 (R5).

---

## 3. Bảng tận dụng chi tiết

Đường dẫn FCC tính từ `fcccodebase/fin_success/`.

### 3.1 Chép nguyên (ít sửa)
| FCC | Sang repo mới | Dùng cho | Ghi chú |
|-|-|-|-|
| `web/src/lib/format.ts` (`vnd`, `pct`, `money`, `date`, `daysFromNow`, `sha256`, `cx`) | `web/src/lib/format.ts` | Hiển thị tiền/ngày VN, băm audit | Bỏ hàm không dùng |
| `packages/domain/src/util.ts` (`iso`, `dayOf`, `vnStartOfDay`, `VN_OFFSET_MS`) | `packages/domain/src/util.ts` | Ngày theo giờ VN, tính ngày giải ngân và ngày chi | — |
| `web/src/components/ui/Stepper.tsx` | giữ tên | Thanh bước: Consent → Phân tích → Dự báo → Phương án → Khuyến nghị → Duyệt | — |
| `web/src/components/ui/Term.tsx` + `web/src/lib/glossary.ts` | giữ tên | Gạch chân thuật ngữ (CIC, bao thanh toán, buffer…) cho chủ hộ KD | Viết lại nội dung glossary |
| `web/src/components/ui/Charts.tsx` (`GroupedBars`, `Donut`) | giữ tên | Thu/chi theo tuần, cơ cấu AR/AP | **Cần thêm** biểu đồ đường B(k) có đường 0 và đường buffer |
| `web/src/components/ui/Fields.tsx`, `Pager.tsx`, `basic.tsx` | giữ tên | Ô nhập tiền/ngày, phân trang danh sách hồ sơ | — |
| Cấu hình Next/ESLint/Playwright, CSP trong `web/next.config.ts` | giữ | Khung dự án, header bảo mật | Rút gọn các nguồn CSP không dùng |

### 3.2 Chép rồi sửa
| FCC | Sang | Sửa gì |
|-|-|-|
| `web/src/lib/ai.ts`: `chat`, `parseJson`, `runAi(model, real, fallback)`, `explainScore` + `templateExplanation` | `web/src/server/ai.ts` (chỉ chạy phía server) | Giữ mẫu *AI trước, rơi về mẫu tất định khi lỗi*. Bỏ OCR/ESG/hải quan. Thêm: che PII trước khi gửi, kiểm số sau khi nhận, lọc cụm từ cấm, tool-use |
| Proxy `/api/ollama/*` (`server/src/routes/business.ts`) | `web/src/app/api/ai/*` hoặc gọi trực tiếp trong server module | Khóa chỉ ở server; giới hạn tốc độ |
| `packages/domain/src/marketplace.ts`: `matchProduct`, `estimateCost`, `tenorOf`, `rankMatches`, `MatchResult` | `packages/domain/src/options.ts` | Thay điều kiện FCC bằng **10 điều kiện Phụ lục A**; chi phí theo công thức của đội; xếp hạng theo điểm 0–100; thêm phương án kết hợp và phi tín dụng |
| `packages/domain/src/rejection.ts`: `REJECT_REASONS`, `Diagnosis`, `diagnose` | `packages/domain/src/eligibility.ts` | Mã lý do = 10 điều kiện, nhãn tiếng Việt **trùng nguyên văn** cột `ly_do` của practice set; "điều kiện chặn VPBank gần nhất"; khuyến nghị có điều kiện |
| `web/src/components/assistant/facts.ts` + `answers.ts` (`buildFacts`, `greeting`, `glossaryHit`, từ chối ngoài phạm vi) | `web/src/server/agent/facts.ts`, `answers.ts` | Facts = kết quả engine của **một** `case_id`; trả lời luật trước, LLM sau; từ chối câu hỏi về hồ sơ khác |
| `server/src/views.ts` (`viewFor`, `redactAuditDetail`) | `web/src/server/guard.ts` | Ý tưởng *chỉ trả dữ liệu đã lọc theo quyền/consent* → guard consent + scope `case_id` + che PII |
| `server/src/core.ts` (`audit`) + nhật ký chuỗi băm | `web/src/server/audit.ts` | Bảng audit trong `app.sqlite`: `hash = sha256(prev_hash + event)`; chỉ ghi dữ liệu đã che |
| Kiểu `Consent` (`packages/domain/src/types.ts`) | `packages/domain/src/types.ts` | Consent CIC + dữ liệu: người cấp, phạm vi, thời điểm, hạn |
| Máy trạng thái hồ sơ tài trợ (offer → accept…) | `packages/domain/src/review.ts` | `draft → pending_review → approved / returned → shared`; không có trạng thái giải ngân |
| `web/src/components/shell/AppShell.tsx`, `lib/roles.ts` | giữ khung | Chỉ 2 vai trò: `rm` và `customer` |
| `web/e2e/flow.spec.ts`, `a11y.spec.ts` | `web/e2e/` | Viết lại luồng 4 tình huống; giữ kiểm a11y |

### 3.3 Tham khảo (đọc ý, tự viết)
| FCC | Lấy ý gì |
|-|-|
| `packages/domain/src/cashflow.ts` (`forecastCash`, `paymentDelays`, `ForecastDriver`) | Cách mô tả "driver" của dự báo → kịch bản stress khách trả chậm. **Không** dùng làm dự báo chính: BTC đã cho dự báo tuần |
| `packages/domain/src/credit.ts` (5C: `scoreSupplier`, `scoreApplication`, `band`, `toRating`) + tài liệu 5C | Thẻ *tín hiệu rủi ro* cho RM (không phải chấm điểm tín dụng); lý do tham số trong BRD (vd. LTV hàng tồn ≤ 40% khớp tỷ lệ ứng của P-MB-WC) |
| `packages/domain/src/ews.ts` | Roadmap cảnh báo sớm sau giải ngân (slide và BRD) |
| `sim-bank/` | Nguyên tắc *dịch vụ giả lập đi qua đúng interface sau này nối thật* → mock CIC / core banking / hóa đơn điện tử |
| `security.md`, `vulnerabilities.md` | Checklist bảo mật: không phục vụ tệp inline, khóa ở server, rate limit, không lộ dữ liệu chéo |
| `fin_success/AGENTS.md` + `graphify-out/` | Mẫu `AGENTS.md` cho repo mới; chạy graphify cho repo mới sau mỗi giai đoạn |

### 3.4 Không lấy
Marketplace RFQ/báo giá đa tổ chức · đăng ký/MFA/đa tổ chức · PostgreSQL/JSONB/SSE · phí, gói Pro, `remediation.ts` · ESG · OCR hóa đơn/chứng từ hải quan/ECUS · vnstock · crawl nguồn công khai · admin panel/telemetry · email. Lý do: không phục vụ 4 tình huống, chỉ làm nặng setup và tăng rủi ro.

### 3.5 Tận dụng tài liệu nghiên cứu (`fcccodebase/fccresearch/`)
| Tài liệu | Dùng cho | Lưu ý |
|-|-|-|
| `Bao_cao_nghien_cuu_FCC_v2.md` (22/10/2026, 23 link) | BRD: khung pháp lý (Luật Các TCTD 32/2024, TT 20/2024 bao thanh toán, NĐ 52/2024, Luật PCRT 14/2022, Luật BVDLCN 91/2025), đối thủ (Bizzi Financing, VT Finance) | Mở lại từng link, ghi ngày truy cập; chỉ giữ số có nguồn |
| `Bao_cao_FCC_Luat_TCTD_Bizzi_VTFinance.md`, `Tom_tat_research_*.md` | Phần "bối cảnh pháp lý và rủi ro" của BRD | Chính báo cáo này chỉ ra vài số trong hồ sơ FCC không khớp nhau → **không** chép số tài chính của FCC sang business case |
| `Kich_ban_trinh_bay_giam_khao_FCC.md` | Mẫu kịch bản video và bộ câu hỏi giám khảo | Viết lại theo 4 tình huống |
| Tài liệu 5C, `document/VAN_HANH.md` | Phương pháp, phần vận hành/rủi ro | — |

**Ước tính tiết kiệm:** khung UI, tiện ích, lớp AI và mẫu test giúp tiết kiệm khoảng 2–3 ngày công. Engine theo Phụ lục A vẫn phải viết mới, đây là phần quan trọng nhất.

---

## 4. Quy trình làm việc theo Scrum

Product Goal, vai trò, lịch sprint, nghi thức, DoR/DoD và **Product Backlog (US-xx, DOC-xx, REL-xx)** nằm trong [PLAN_MENTOR.md §10](PLAN_MENTOR.md). Mục này chỉ thêm những gì riêng cho team khi có tận dụng FCC.

### 4.1 Board và luồng một story
- Board (GitHub Projects): `Backlog → Ready → In progress → Review → Done → Accepted`. Mỗi card là một story; task con là checklist trong card.
- Một story = một nhánh `feat/US-xx-<tên>` = một PR. PR ghi: story, acceptance criteria đã đạt, test, phần port từ FCC.
- Commit: `US-04: eligibility 10 dieu kien`. Code port thêm dòng `port from fin_success/<đường dẫn>`.
- `main` luôn chạy được. CI (typecheck + vitest + practice set) đỏ thì không merge.
- PO chuyển card sang `Accepted` sau khi tự chạy acceptance criteria.

### 4.2 Story có tận dụng FCC: thêm vào DoR
- Ghi trong card: **file FCC nguồn** (theo bảng §3) và mức tận dụng (chép nguyên / chép rồi sửa / tham khảo).
- Đã hỏi graphify (`explain` / `query --budget`) để biết hàm kéo theo những kiểu dữ liệu nào. Kéo hơn 2 kiểu FCC thì chuyển thành "tham khảo, tự viết".

### 4.3 Làm việc với AI agent
- Agent nhận **story** theo ID, đúng thứ tự và phụ thuộc trong [MASTER_PLAN_AGENTS.md](MASTER_PLAN_AGENTS.md). Mỗi story một nhánh, một PR, kèm test.
- Người giao story review PR của agent. Agent **không** tự merge, không push `main`.
- Tối đa 3 agent chạy song song, theo nhóm an toàn trong master plan.

### 4.4 Nhất quán tài liệu ↔ code (giám khảo sẽ đối chiếu)
- Tham số (buffer, ngưỡng, trọng số) nằm trong **một** file `packages/domain/src/params.ts`. Bảng tham số trong BRD trích từ file này.
- Prompt nằm trong `web/src/server/agent/prompts.ts`. Prompt doc **sinh tự động** từ file này, ghi hash commit.
- API spec lấy từ danh sách route (`docs/API.md`).
- Sprint Review 19/12 có mục cố định: rà chéo tài liệu với commit mới nhất.

---

## 5. Sprint plan cho team (ai làm gì, lấy gì từ FCC)

### Sprint 0 — Inception (10–11/12)
| Người | Việc | Tận dụng FCC |
|-|-|-|
| R1 PO | Gửi PLAN_MENTOR cho mentor; chốt backlog + DoR/DoD; gửi câu hỏi Q&A cho BTC | — |
| R2 SM | Dựng board + burndown; mở lại link nghiên cứu (MARKET_RESEARCH §8) | `fccresearch/` (danh sách nguồn) |
| R3 | US-01: repo, CI, đọc dataset (T00–T01) | `util.ts`, khung `package.json`/tsconfig/vitest |
| R4 | Khung UI, wireframe giấy | `AppShell`, `Stepper`, `Charts`, `Term`, `format.ts`, `next.config.ts` |
| R5 | Port lớp AI (`chat`/`runAi`/fallback); chốt model | `web/src/lib/ai.ts` |

**Sprint Review 11/12:** repo chạy, mentor góp ý plan.

### Sprint 1 — "Engine đúng" (12–15/12) · Review có mentor 15/12, 20:00
| Người | Story | Tận dụng FCC |
|-|-|-|
| R3 | US-02, US-03 → US-04 → US-05 → US-07, US-08, US-09, US-11 | `rejection.ts` (cấu trúc lý do), `marketplace.ts` (`estimateCost`/`rankMatches`) |
| R5 | Bộ test practice set + 6 ví dụ BTC; US-06, US-10 | `packages/domain/tests` (mẫu vitest) |
| R1 | DOC-02 nháp (phần phương pháp lấy từ PLAN_MENTOR §4), DOC-03 | Mẫu As-Is/To-Be từ hồ sơ FCC (chỉ tham khảo hình thức) |
| R2 | DOC-01 (kiểm nguồn), khung DOC-07 | `fccresearch/` (pháp lý, đối thủ, cần kiểm lại) |
| R4 | DOC-04 wireframe hi-fi 9 màn hình | Giao diện FCC (bố cục, thành phần) |

**Mục tiêu bắt buộc:** practice set khớp 100% trước Review. Không khớp thì cả team dừng việc khác để hỗ trợ R3.

### Sprint 2 — "End-to-end an toàn" (16–19/12) · Review có mentor 19/12, 20:00
| Người | Story | Tận dụng FCC |
|-|-|-|
| R3 | API cho mọi màn hình; US-12, US-13 (backend), US-21, US-22, US-24 | Ý tưởng `viewFor`, `audit()` chuỗi băm, kiểu `Consent` |
| R4 | US-19 (9 màn hình), US-20 | `Stepper`, `Term` + `glossary`, `Charts` (thêm LineChart), `Fields`, `Pager` |
| R5 | US-14 → US-18, US-23; DOC-06 (script sinh prompt doc) | `assistant/facts.ts` + `answers.ts`, `explainScore`/`templateExplanation` |
| R1 | DOC-02 bản 1, DOC-05 | — |
| R2 | DOC-07 slide + ROI low/base/high | Mẫu kịch bản trình bày `Kich_ban_trinh_bay_giam_khao_FCC.md` |

### Sprint 3 — Release (20–23/12)
| Ngày | Việc | Người |
|-|-|-|
| 20/12 | **Đóng băng code**, ghi hash; chạy lại toàn bộ test trên máy sạch | R3, R5 |
| 20–21/12 | REL-01 README Testing; quay thử video | R3, R5, R4 |
| 21–22/12 | REL-02 quay và dựng video (che dữ liệu, nêu hash); chốt BRD docx, pptx ≤ 10 slide | R4, R1, R2 |
| 22/12 | REL-03 rà chéo toàn bộ theo checklist §7 | R1 |
| 23/12 | **Nộp trước 18:00** | R1 |

Team ít hơn 5 người thì gộp R1+R2 và R4+R5.

---

## 6. Rủi ro riêng của việc tận dụng

| Rủi ro | Giảm thiểu |
|-|-|
| Chép kéo theo phụ thuộc ngầm vào `types.ts` hoặc state của FCC | Chép từng hàm, chạy `tsc` ngay; hàm nào kéo > 2 kiểu FCC thì viết lại |
| Sót thuật ngữ / thương hiệu FCC trên UI, slide | Test grep `FCC|Fast Cash|xuất khẩu|nhập khẩu` trong `web/src` (học từ `terminology.test.ts` của FCC) |
| Lộ bí mật từ repo cũ | Không copy `.env*`; chạy `git secrets`/grep `KEY=` trước mỗi push |
| AI ngoài nhận dữ liệu (FCC gửi chứng từ ra ollama.com) | Che PII trước khi gọi; dữ liệu là giả lập nhưng vẫn áp quy tắc; ghi rõ trong prompt doc |
| Lệ thuộc model / mất mạng khi quay video | Chế độ fallback mẫu chạy trọn luồng; quay video có cả nhánh AI |

---

## 7. Checklist nộp bài (đánh dấu khi xong)

- [ ] #1 pptx ≤ 10 slide (vấn đề, giải pháp, workflow, kiến trúc, giá trị, CapEx/OpEx/ROI low/base/high)
- [ ] #2 BRD docx (thị trường có ngày, phân khúc, stakeholder, As-Is/To-Be, yêu cầu + ưu tiên, tham số + lý do, phạm vi/giả định/rủi ro, chỉ số thành công)
- [ ] #3 Sơ đồ As-Is và To-Be (đánh dấu AI / người duyệt)
- [ ] #4 Use case & user story kèm acceptance criteria, có ca "không vay"
- [ ] #5 Wireframe 9 màn hình
- [ ] #6 Sequence diagram (user, app, AI, rules, data, mock)
- [ ] #7 API spec (input, output, lỗi)
- [ ] #8 Prompt Engineering doc (model, tham số, system prompt, ví dụ, guardrail, edge case), khớp commit
- [ ] #9 GitHub + commit hash
- [ ] #10 README: setup, giả định, giới hạn, Testing 4 tình huống + edge case
- [ ] #11 Video 3–5 phút từ commit chốt, nêu hash, che dữ liệu
