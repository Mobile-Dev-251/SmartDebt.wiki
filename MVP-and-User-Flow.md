# 📱 App Nhắc Nợ — MVP & User Flows

## 🎯 Giả định (để lập scope MVP)

**Mục tiêu:**  
Người dùng cá nhân quản lý nợ cá nhân — *thêm người nợ, tạo nhắc nợ, nhận nhắc, đánh dấu đã trả.*

**Phạm vi:**
- ❌ Không yêu cầu tích hợp ngân hàng hoặc xử lý thanh toán tự động trong MVP.  
- 🔔 Thông báo ban đầu: **In-app + Push notification** *(SMS/Email là nâng cấp sau).*  
- 👤 Một người dùng (account) có thể quản lý nhiều khoản nợ.  
- 👥 Multi-party / chia nhóm sẽ được phát triển trong phiên bản sau.

---

## ⚙️ MVP Features

| Tính năng | Mô tả | Lý do nằm trong MVP |
|------------|--------|----------------------|
| **1. Đăng ký / Đăng nhập** | Email / Phone hoặc “Continue as Guest” | Lưu dữ liệu người dùng, phân biệt dữ liệu, bảo mật cơ bản. |
| **2. Quản lý liên hệ (Debtor)** | Thêm / Sửa / Xóa người nợ *(tên, phone, email, note)* | Cốt lõi – không thể có nhắc nợ nếu không có đối tượng. |
| **3. Tạo nhắc nợ (Debt Entry)** | Số tiền, hạn trả, mô tả, lặp lại (tùy chọn), mức ưu tiên | Cốt lõi của app. |
| **4. Danh sách & Dashboard đơn giản** | Upcoming / Overdue / All | UX tối thiểu để dùng hàng ngày. |
| **5. Thông báo & Reminders** | In-app + Push local | Đảm bảo người dùng nhận nhắc đúng hạn. |
| **6. Đánh dấu “Đã trả” / Snooze / Ghi chú** | Cập nhật trạng thái, lưu lịch sử thanh toán | Cần hành động sau khi nhận nhắc. |
| **7. Lịch sử (Timeline)** | Lưu log cho từng debtor / debt item | Minh bạch, tra cứu nhanh. |
| **8. Cài đặt thông báo cơ bản** | Thời điểm trước hạn, tắt/bật push | Giúp người dùng tùy chỉnh trải nghiệm. |

---

## 💡 Impact–Effort Matrix

| **Impact \ Effort** | **Low Effort** | **High Effort** |
|----------------------|----------------|-----------------|
| **High Impact** | ✅ **Quick wins**:<br>- Thêm người nợ<br>- Tạo nhắc đơn giản<br>- Đánh dấu “Đã trả”<br>- Dashboard cơ bản | 🚀 **Major projects**:<br>- Multi-channel (SMS/Email)<br>- Recurring + timezone correctness<br>- Báo cáo, thống kê theo thời gian<br>- Push notifications |
| **Low Impact** | ✳️ **Fill-ins**:<br>- Theme / UI nhỏ<br>- Import/Export CSV | 🕳️ **Time sinks**:<br>- Payment integration<br>- Multi-currency<br>- Full 2FA + SSO enterprise |

**Giải thích lựa chọn:**
- **Quick wins:** Cần có trong MVP – giá trị cốt lõi, validate nhanh ý tưởng.  
- **Big bets:** Có giá trị cao nhưng phức tạp, để lại cho roadmap sau.  
- **Time sinks:** Nặng tài nguyên, ít giá trị ngắn hạn, nên bỏ qua trong v1.

---

## 🚀 MVP Scope (First Release)

**Bắt buộc (v1.0):**  
✅ (2) Quản lý liên hệ  
✅ (3) Tạo nhắc nợ  
✅ (4) Dashboard  
✅ (5) Push/In-app minimal  
✅ (6) Đánh dấu đã trả  
✅ (7) Lịch sử cơ bản  
✅ (8) Cài đặt thông báo  
✅ Guest login  

**Lùi (Post-MVP):**  
- SMS/Email reminders  
- Payment integration  
- Multi-user/group debts  
- Import bank statements  

**Lý do:**  
Vòng lặp giá trị:  
→ **Tạo nhắc → Được nhắc → Đánh dấu trả → Lưu lịch sử**  
Nếu thiếu thông báo, vòng lặp bị phá vỡ.

---

## 🧭 User Flows

### 🔗 Flow 1: Tạo nhắc nợ (Create Reminder)
📄 [Xem sơ đồ chi tiết trên Google Drive](https://drive.google.com/file/d/1EjVC-ADpIqmndTyAEr1s8hg6HoaoEqbU/view?usp=sharing)

#### Step-by-step

1. Mở app → nếu chưa login, chọn **“Continue as Guest”** hoặc **Đăng ký**.  
2. Tại Dashboard, nhấn **Thêm người nợ**.  
3. Nhập thông tin: *Tên, Số điện thoại, Email (tùy chọn), Ghi chú* → **Lưu**.  
4. Mở hồ sơ người nợ vừa thêm → chọn **Tạo nhắc nợ**.  
5. Nhập:
   - Số tiền  
   - Ngày hết hạn  
   - Thời điểm nhắc *(VD: 1 ngày trước, sáng ngày đến hạn)*  
   - Bật lặp lại (optional)
6. Client gửi request đến server → server tạo record + schedule job vào queue.  
7. Hiển thị xác nhận, trả về Dashboard → mục **Upcoming** hiển thị item mới.

#### Edge cases
- Nếu **offline**: lưu local, sync khi có mạng.  
- Validate: `amount > 0`, `dueDate >= today`.  
- Nếu là **guest**: chỉ lưu local hoặc nhắc đăng ký để sync.

---

### 🔔 Flow 2: Nhận & xử lý thông báo (Remind & Mark Paid)

#### Step-by-step

1. Khi đến thời điểm trigger → server/worker gửi **push notification** (hoặc local alarm nếu app đang foreground).  
2. Notification hiển thị:  
   - Tiêu đề  
   - Tên người nợ  
   - Số tiền  
   - Hạn trả  
3. User tap vào thông báo → mở **chi tiết nhắc nợ**.  
4. Trong detail view có 3 nút:
   - ✅ **Đã trả**  
   - 🕓 **Nhắc lại (Snooze)**  
   - 📞 **Liên hệ**
5. Nếu chọn **Đã trả**:
   - Hiện confirm dialog (có thể nhập ngày/ghi chú).  
   - Khi confirm → cập nhật trạng thái, lưu history, hủy reminder lặp.  
6. Nếu chọn **Nhắc lại (Snooze)**:
   - Chọn thời gian snooze (1h / 1d).  
   - App schedule lại local job hoặc gửi request server tạo nhắc mới.  
7. Nếu chọn **Liên hệ**:
   - Mở dialer hoặc chat app theo cài đặt.

#### Edge cases
- Nếu **offline**, push có thể không tới → app nên có **local fallback** (local notification).  
- Khi **mark paid**, nếu có nhiều reminder lặp → cần rule rõ (hủy tất cả hay chỉ instance hiện tại).

---

## ✅ Acceptance Criteria (cho QA)

- Tạo debtor + tạo nhắc → xuất hiện trong danh sách **Upcoming** với đúng ngày/giờ.  
- Đến thời điểm nhắc → thiết bị nhận push và tap mở đúng **detail screen**.  
- Đánh dấu **“Đã trả”** → cập nhật trạng thái + lưu **history entry**.  
- UI hiển thị **Overdue items** rõ ràng (màu sắc / label).  

---

> 💬 **Gợi ý:**  
> Dự án có thể bắt đầu với **React Native (frontend)** + **Node.js/Express (backend)** + **SQLite hoặc PostgreSQL**,  
> triển khai job scheduler bằng **BullMQ / Agenda** để thực hiện push/local reminders.
