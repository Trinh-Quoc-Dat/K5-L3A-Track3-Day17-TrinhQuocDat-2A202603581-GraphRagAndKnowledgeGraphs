# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Trịnh Quốc Đạt · **MSSV:** 2A202603581  
**Provider/model:** `LLM_PROVIDER=openai`. Wiki và graph tạo bằng Groq (`openai/gpt-oss-120b`, `openai/gpt-oss-20b`). Benchmark gồm 107 lượt thành công ban đầu bằng Groq và 43 lượt bằng OpenRouter (`nvidia/nemotron-3-ultra-550b-a55b:free`, `nvidia/nemotron-3.5-lightning:free`); 18 lượt OpenRouter có đầu ra/judge không hợp lệ đã được chạy sửa. **Đây là benchmark pha model:** chênh lệch điểm và thời gian không thể quy hoàn toàn cho truy hồi.

## 0. Đọc repo

Sáu hệ thống dùng cùng 25 câu, cùng hàm `flat_rag.generate()` và cùng `benchmark.judge()`; ngữ cảnh truy hồi khác nhau. `llm.imap()` cộng usage của thread con về thread gọi; `benchmark.run_one()` tách usage hệ thống khỏi judge. Một trang raw có `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`: `links`/`next` dùng cho `follow_links` và graph, `symbols` tạo nút/cạnh API. Có 13 `single_hop`, 4 `multi_hop`, 3 `cross_component`, 2 `aggregation`, 1 `conflict`, 2 `unanswerable`. Dự đoán flat dễ bỏ sót nguồn thứ hai ở câu ghép/mâu thuẫn; trong thử top-6 q09 và q10 ban đầu chỉ tìm được 1/2 gold page, nhưng ở benchmark flat trả lời đúng cả hai.

## 1. Khám phá corpus

| Section | Trang | Section | Trang |
|---|---:|---|---:|
| examples | 13 | about | 5 |
| graph-nexus | 3 | basics | 8 |
| best-practices | 7 | features | 12 |
| installing | 10 | integrations | 6 |
| timeline-js | 24 | timeline-react | 21 |
| site | 1 | **Tổng** | **110** |

Trang dài nhất `graph-nexus-timeline-js-api` (41.246 ký tự), ngắn nhất `examples-teammessages` (105 ký tự). Có 16 cặp gần trùng theo shingle 5 từ/Jaccard ≥ 0,5; symbol phổ biến theo số trang: `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8). Nội dung Timeline JS/React trùng lặp dễ chiếm nhiều vị trí top-k; mâu thuẫn PDF rải trên nhiều section nên một chunk có thể chỉ trình bày một phía (q11).

## 2. Chunking, BM25 và flat RAG

| Câu | Gold page trong top-6 `fixed` | Trong top-6 `heading` |
|---|---:|---:|
| q01 | 1/1 | 1/1 |
| q04 | 2/2 | 2/2 |
| q06 | 2/2 | 2/2 |
| q09 | 1/2 | 1/2 |
| q10 | 1/2 | 1/2 |

Breadcrumb giữ tiêu đề và đường dẫn heading trong đoạn nhỏ. Tokenizer giữ tên API nguyên dạng và tách dotted/camelCase: `webGLSupport` còn khớp `web`, `gl`, `support`. Trên năm câu trên, hai kiểu chunk hòa nhau về gold page; chưa có bằng chứng heading tốt hơn. Benchmark flat đạt 90% accuracy, 93% page recall, nhưng q11 chỉ 0,5 điểm dù recall 100% vì chọn một phía của mâu thuẫn.

## 3. Agentic loop

| Câu | Bước judge | Hành động ghi trong trace | Lý do dừng |
|---|---:|---|---|
| q01 | 1 | `answer` | Ngữ cảnh đầu đủ để nêu `GraphNexus.webGLSupport()` |
| q07 | 2 | `search` về centrality → `answer` | Bổ sung hai đoạn, đủ thông tin |
| q24 | 2 | `search` giá license → `search` lặp | Không thêm bằng chứng, dừng và từ chối đoán |

q25 cũng dừng sau hai bước tìm Svelte vì không có tài liệu phù hợp. Trong 25 trace đo được, **judge không lần nào chọn `follow_links`**. Phép thử tool riêng trên `graph-nexus-features-chart-export` trả về liên kết tới PDF Export: đường đi tồn tại nhưng không giả nhận là trace benchmark. Agentic trung bình 2,1 lời gọi và 1.824/195 token vào/ra mỗi câu, so với flat 1 lời gọi và 1.063/107 token; tăng 761/88 token và khoảng 0,0001 USD/câu theo giá ghi lúc chạy, đổi lấy accuracy 90% → 92% (q01 và q12 tăng).

## 4. Compiled wiki

Wiki có 18 bài cho 110 trang, 16 cặp gần trùng; `_lint.md` ghi ba dòng. Dòng `CONFLICT:` về số mili giây UTC và `Date` địa phương dẫn **cùng** trang `graph-nexus-timeline-js-time-zones`; đây có thể là hai bước diễn giải thời gian khác nhau, chưa đủ chứng minh hai trang mâu thuẫn. Mâu thuẫn **PDF thật** kiểm trên trang gốc: `graph-nexus-features-pdf-export` ghi PDF writer tích hợp, không cần import, còn `graph-nexus-about-security` và `graph-nexus-integrations-third-party-libraries` yêu cầu PDFKit (SVG-to-PDFKit tùy chọn). Wiki q11 chỉ nêu một phía (0,5 điểm). Chi phí index wiki: 128 lời gọi, 166.177/48.703 token, 1.371,4 giây, 0,056 USD theo giá cấu hình. Wiki đạt 40% accuracy và 30% recall; q03, q05, q06 thiếu đúng đoạn nguồn.

## 5. Knowledge graph

Graph có **1.141 nút, 3.963 cạnh**: 1.242 deterministic, 1.857 derived, 864 LLM. Nút: Page 110, Section 11, Symbol 266, Feature 184, Option 182, Method 111 (còn các loại khác). Cạnh: `MENTIONS` 434, `LINKS_TO` 347, `RELATED` 632, `REQUIRES` 226, `CONFIGURED_BY` 224, `REPLACED_BY` 12. Trong 878 triple đề xuất, 4 bị loại do ontology (0,46%), 10 do evidence (1,14%), 864 được nhận.

Ba triple hữu ích: `extents -[DEFAULT_IS]-> 'view'` (PDF Export); `` `showCircles` -[DEFAULT_IS]-> false `` và `expand option of controls -[REPLACED_BY]-> lensControl` (Timeline migration); đều có evidence trong nguồn. Triple sai lọt bộ lọc: `type -[DEFAULT_IS]-> 'pdf'` ở trang PDF Export. Evidence `type: 'pdf'` chỉ là **ví dụ gọi hàm**, không chứng minh mặc định. Lọc substring evidence và ontology chưa xác minh ngữ nghĩa “default”.

## 6. GraphRAG

Với q11, hub cut-off 40 cho subgraph **167 nút/339 cạnh**; bỏ cut-off thành **383 nút/975 cạnh**. Cả hai chọn cùng sáu passage, chứa cả ba gold page: Third-party Libraries, Security, PDF Export. Flat top-6 cũng có đủ ba. Tắt cut-off làm graph lớn hơn gấp đôi về nút nhưng **chưa đo câu trả lời khi tắt**, không suy ra accuracy. Graph/hybrid có recall 98% nhưng q11 chỉ được 0,5: đều khẳng định PDFKit mà không báo mâu thuẫn với trang PDF Export. Đây là lỗi tổng hợp bằng chứng, không phải thiếu trang.

## 7. Benchmark và kiểm tra tay

| Hệ thống | Accuracy | Recall | Giây/câu | Calls | Token vào/ra | USD/câu ước tính | Lỗi |
|---|---:|---:|---:|---:|---:|---:|---:|
| closed_book | 30% | 0% | 1,71 | 1,0 | 115/285 | 0,0002 | 0 |
| flat | 90% | 93% | 9,02 | 1,0 | 1.063/107 | 0,0004 | 0 |
| agentic | 92% | 92% | 5,69 | 2,1 | 1.824/195 | 0,0005 | 0 |
| wiki | 40% | 30% | 13,32 | 1,0 | 1.658/77 | 0,0006 | 0 |
| graph | 92% | 98% | 5,46 | 1,0 | 2.473/287 | 0,0002 | 0 |
| hybrid | 92% | 98% | 4,62 | 1,0 | 2.510/364 | 0,0000 | 0 |

Hybrid đạt 100% `aggregation` (q07, q21) so với flat 75%; flat đạt 100% `multi_hop` và `cross_component`, graph đạt 100% `multi_hop` nhưng 83% `cross_component`. Trên tám câu `multi_hop + cross_component + conflict`, flat **7,5/8 = 93,75%**, graph và hybrid **7/8 = 87,5%**: không đạt bonus graph hơn flat 15 điểm phần trăm. Recall cao không bảo đảm đúng: q11 đủ ba gold page mà graph chỉ 0,5; q14 graph recall 100% nhưng thiếu chi tiết React dẫn tới hướng dẫn JS (0,5).

**Hòa vốn:** index wiki 0,056 USD và chi phí truy vấn 0,0006008 USD/câu bằng Groq, cao hơn flat 0,0004264 USD/câu, nên **không có điểm hòa vốn chi phí** theo giá/corpus này. Trên bảy câu q01–q07 cùng Groq, graph 0,0008714 USD/câu so với flat 0,0003971 USD/câu, cộng 0,1009 USD dựng graph: cũng không hòa vốn. Giá 0 USD của OpenRouter free ở lượt graph/hybrid còn lại **không thể** trừ vào chi phí Groq để suy ra hòa vốn. Cột chi phí chỉ tính lời gọi hệ thống, không tính judge.

**Kiểm tra tay năm câu** theo expected trong `data/questions.json`: q07/hybrid (1), q11/graph (0,5), q14/graph (0,5), q18/hybrid (0,5) đồng ý với judge; q01/flat **không đồng ý** vì câu trả lời ghi đúng `GraphNexus.webGLSupport()` nhưng judge cho 0 và nói sai tên hàm, thay vì 1. Tỷ lệ đồng ý **4/5**. Judge dùng cùng model mạnh với generator mỗi lượt nên có thể thiên vị cách diễn đạt; q01 là false negative rõ. Trước khi sửa, 18 lượt OpenRouter có 7 câu rỗng và/hoặc 14 verdict judge không hợp lệ do giới hạn 250 output token; đã tăng ngân sách token và chạy lại 18 lượt để lập bảng trên.

Giới hạn: 25 câu, mỗi cặp chỉ một lần đo, judge tự động, hai provider/model pha trong cùng bảng. Giá Groq là **ước tính theo giá developer cấu hình**, không phải tiền thực trả trong gói free; OpenRouter free ghi 0. Latency dùng `max(wall time, LLM time)` và cache replay thời gian lời gọi cũ, không phản ánh hoàn toàn chạy mới. Wiki/graph tạo bằng Groq; chênh lệch hệ thống chưa phải thí nghiệm cùng model có kiểm soát.

## 8. Khuyến nghị

Với corpus SDK 110 trang, tôi chọn flat RAG làm mốc triển khai: 90% accuracy, 93% recall, không tốn chi phí tạo index LLM. Thêm agentic khi câu hỏi nhiều phần hoặc thiếu ngữ cảnh vì q12 tăng từ 0,5 lên 1, nhưng tốn thêm 1,1 lời gọi trung bình. GraphRAG hữu ích khi cần truy vết API/quan hệ, song cần cải thiện kiểm tra mâu thuẫn q11 và ngữ nghĩa triple trước khi dùng làm nguồn trả lời chính. Cần chạy cả sáu hệ thống bằng **cùng một model** và kiểm tra tay nhiều câu hơn trước khi khẳng định phương pháp nào tốt hơn về chất lượng hay latency.
