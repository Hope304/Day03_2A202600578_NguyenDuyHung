# Individual Report: Lab 3 - Chatbot vs ReAct Agent

- **Student Name**: Nguyễn Duy Hưng
- **Student ID**: 2A202600578
- **Date**: 2026-06-01

---

## I. Technical Contribution (15 Points)

*Đóng góp code và tài liệu cho PriceCheck Agent (nhóm PriceCheck Team).*

- **Modules Implemented**:
  - `src/agent/agent.py` — ReAct loop v1/v2,
  - `src/agent/guardrails.py` — off-topic filter, allowlist tool (Agent v2)
  - `src/tools/openai_web_search.py` — OpenAI Web Search khi catalog miss
  - `src/chatbot/chatbot_baseline.py` — baseline so sánh
  - `src/core/llm_factory.py` — `get_llm_from_env()`
  - `src/api/main.py`, `static/chat/index.html` — API SSE + UI chat


- **Code Highlights**:

```python
# Agent v2 — phát hiện kết thúc sớm
if final and action:
    conversation += (
        "\nObservation: Final Answer không hợp lệ "
        "khi vẫn còn Action chưa thực thi.\n"
    )
    continue

# Metrics sau mỗi bước LLM
tracker.track_request(
    provider,
    model,
    usage,
    latency_ms
)

# Catalog update sau khi hoàn thành workflow
catalog_update = self._maybe_update_catalog(
    user_input,
    final_answer
)
```

- **Documentation**: Agent chạy vòng `Thought` → `Action` → hệ thống gọi tool → `Observation` JSON ghép lại conversation → đến `Final Answer`. Chatbot dùng cùng persona nhưng chỉ thực hiện một lần `generate`, không có Observation. Agent v2 (cải tiến sau RCA v1) bổ sung guardrail chống kết thúc sớm, telemetry metrics (token, latency, step count) và kiểm soát workflow trước khi tạo Final Answer.

---

## II. Debugging Case Study (10 Points)

- **Problem Description**: Agent đôi khi kết thúc sớm trước khi hoàn thành toàn bộ chuỗi công cụ. Với cùng một câu hỏi về giá bán lại iPhone 13, một lần chạy thực hiện đầy đủ:

```text
normalize_product
→ get_reference_price
→ score_condition
→ search_comparable_listings
→ Final Answer
```

Trong khi lần khác dừng ở:

```text
normalize_product
→ get_reference_price
→ score_condition
→ Final Answer
```

nhưng vẫn kết luận dựa trên "giá thị trường" và "các tin đăng tương tự".

- **Log Source** (`logs/YYYY-MM-DD.log`):

```json
{
  "step": 2,
  "has_action": true,
  "has_final": true,
  "action": {
    "tool": "score_condition"
  }
}
```

- **Diagnosis**: LLM sinh đồng thời `Action` và `Final Answer` trong cùng một response. Agent ưu tiên xử lý `Final Answer`, dẫn đến việc bỏ qua tool `search_comparable_listings`. Điều này tạo ra kết luận không được hỗ trợ bởi Observation thực tế. Lỗi thuộc nhóm **Tool Omission / Unsupported Reasoning**.

- **Solution**:
  1. Prompt v2: bắt buộc thực hiện đầy đủ chuỗi:
     `get_reference_price → score_condition → search_comparable_listings`
     trước khi được phép trả `Final Answer`.
  2. Thêm guardrail để từ chối `Final Answer` nếu response vẫn chứa `Action`.
  3. Theo dõi thêm metrics (`step count`, `token usage`, `latency`) để so sánh độ tin cậy giữa Agent v1 và Agent v2.

---

## III. Personal Insights: Chatbot vs ReAct (10 Points)

1. **Reasoning**: `Thought` buộc model nêu kế hoạch (vd. “cần giá tham chiếu rồi đánh giá tình trạng”). Chatbot trả lời một khối — nhanh nhưng khi GV hỏi “số đó từ đâu?” khó trả lời bằng trace.

2. **Reliability**: Agent **kém hơn** chatbot trên câu đơn giản (chỉ hỏi giá một model phổ biến) vì tốn 3–4 vòng LLM. Agent **tốt hơn** khi có mô tả tình trạng + nhiều bước, hoặc sản phẩm không có trong catalog (nhờ web search).
---

## IV. Future Improvements (5 Points)

- **Scalability**: Tách worker cho `search_product_online`; queue async cho API SSE thay vì block trong `run_stream`.
- **Safety**: Supervisor LLM duyệt `Final Answer`; rate limit API; mở rộng guardrail intent.
- **Performance**: Cache catalog in-memory; dashboard từ `log_analyzer` + `LLM_METRIC` (đã có nền tảng v2). **Không** crawl marketplace trong lab — khi production nên dùng API đối tác thay vì scrape (theo hướng nhóm).

---


