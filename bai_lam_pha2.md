# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 08
- **Họ tên:**Nguyễn Vương Anh Minh
- **Lớp:** CNTT1
- **Link repository Pha2:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt lịch khám ra JSON

**KET QUA AI**

```text
[\
&#x20; {\
&#x20;   "ma_dich_vu": "TRAM",\
&#x20;   "ngay_hen": "2026-12-17",\
&#x20;   "nguoi_lon": 2,\
&#x20;   "tre_em": 1,\
&#x20;   "khung_gio": "chieu",\
&#x20;   "ghi_chu": null\
&#x20; },\
&#x20; {\
&#x20;   "ma_dich_vu": "CAOVOI",\
&#x20;   "ngay_hen": "2027-01-06",\
&#x20;   "nguoi_lon": 3,\
&#x20;   "tre_em": 0,\
&#x20;   "khung_gio": null,\
&#x20;   "ghi_chu": "Một người bị tiểu đường"\
&#x20; },\
&#x20; {\
&#x20;   "ma_dich_vu": "TAYTRANG",\
&#x20;   "ngay_hen": null,\
&#x20;   "nguoi_lon": 4,\
&#x20;   "tre_em": 0,\
&#x20;   "khung_gio": "sang",\
&#x20;   "ghi_chu": "Một người dị ứng thuốc tê"\
&#x20; }\
]
```

**Link trò chuyện:**https://chatgpt.com/share/6b07e6eb-c544-83ec-ab39-0eef0b6e8215

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
**Bước 1 - Tính tiền dịch vụ:**

- 6 người lớn: 6 × 350.000 = 2.100.000 đồng
- 2 trẻ em (7 tuổi và 11 tuổi): 2 × 350.000 × 80% = 560.000 đồng
- 1 bé 4 tuổi: 0 đồng

Tổng tiền dịch vụ trước giảm = 2.100.000 + 560.000 + 0 = **2.660.000 đồng**

**Bước 2 - Tính giảm giá nhóm:**

6 người lớn ≥ 5 người lớn nên được giảm 10%.

2.660.000 × 10% = 266.000 đồng

Tiền dịch vụ sau giảm = 2.660.000 - 266.000 = **2.394.000 đồng**

**Bước 3 - Tính phí chụp X-quang:**

3 × 150.000 = **450.000 đồng**

**Bước 4 - Tính tổng tiền:**

2.394.000 + 450.000 = **2.844.000 đồng**

[RESULT: 2.844.000 đồng]
```

**Link trò chuyện:** https://chatgpt.com/share/6b07e733-7d2c-83ec-b9e2-9e9ce5e9ca4c

### b) Kiểm tra kết quả AI

(Ghi kết luận AI đúng hay sai; nếu sai, ghi bước sai đầu tiên và kết quả đúng của bước đó – xoá dòng này)

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
{\
&#x20; "loai_su_co": "tre_hen",\
&#x20; "so_khach": 3,\
&#x20; "so_hiep_bi_anh_huong": 2,\
&#x20; "tom_tat": "Gia đình 3 người phải chờ hơn 1 tiếng trong cả 2 lần hẹn ngày 05/11 và 12/11/2026."\
}
```

**Link trò chuyện:** https://chatgpt.com/share/6b07e796-3b9c-83ec-94c2-084dbbdd8def

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
| -------- | ---- | ---------- | ----------- |

\| **Đúng thông tin (50%)** | **1,0/5,0** | - Trích: “450k/răng” → Sai giá, giá chuẩn là 500.000 đồng/răng.
```

**Link trò chuyện:** https://chatgpt.com/share/6b07e7e9-4ef4-83ec-acc5-b1c3ecfdf556
