# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong dòng mẫu `A-0002` (quyết định 3/4), chỉ có phần quyết định cuối của trợ lý (`<tool_call>…</tool_call><|im_end|>`, chiếm `37 / 1194` token ≈ `3.1%`) được tính loss, còn system prompt, câu hỏi của người dùng, các lượt trước đó và đặc biệt là `<tool_response>` đều bị loại (`-100`). Kết quả từ tool (`<tool_response>`) tuyệt đối không được tính loss vì đó là dữ liệu phản hồi từ môi trường/database chứ không phải lời model sinh ra; nếu tính loss lên nó, model sẽ học cách tự bịa observation thay vì chờ kết quả tool thật. Nếu chuyển sang mode `everything` (`1194 / 1194` token), model sẽ bị ép học lại cả prompt luật, tool schema và kết quả database, vừa lãng phí dung lượng học vừa gây sai lệch. Ngoài ra, việc tách mỗi quyết định thành một dòng giúp prompt lúc inference luôn là prefix khớp hoàn toàn với text lúc train (`1/4` lượt khớp nếu render nguyên trajectory, `True` khi tách từng quyết định).
