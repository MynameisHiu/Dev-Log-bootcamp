# Session 07 - <Dapp, Wallet & Testnet Transitions>

- Student: <Nguyễn Minh Hiếu>
- GitHub: [@MynameisHiu](https://github.com/MynameisHiu)
- Submitted: 2026-12-3
- Commit: <https://github.com/MynameisHiu/Dev-Log-bootcamp/blob/main/submissions/MynameisHiu/session-07.md>

## 1. Summary

* **Mạng thử nghiệm (Testnet):**
* **Ví tự lưu ký (Self-custodial Wallet):
* **Luồng hoạt động của dApp:**
  1. **Frontend (Minswap):**
  2. **Wallet (Eternl):** 
  3. **Smart Contract & Blockchain:**
## 2. Topic notes
**2.1: Mạng thử nghiệm (Testnet):** Môi trường mô phỏng hoạt động giống hệt Mainnet nhưng sử dụng token thử nghiệm không có giá trị kinh tế thực (`tADA`), giúp lập trình viên và người dùng thử nghiệm ví, giao dịch và dApp an toàn.
**2.2: Ví tự lưu ký (Self-custodial Wallet):** Sử dụng ví **Eternl** (tiện ích mở rộng trên trình duyệt) để tự quản lý khóa bí mật, tạo địa chỉ ví mạng Preprod và tương tác với các ứng dụng phi tập trung (dApps).
* **2.3: Luồng hoạt động của dApp:**
  1. **Frontend (Minswap):** Hiển thị giao diện và tạo yêu cầu kết nối ví / giao dịch.
  2. **Wallet (Eternl):** Quản lý tài sản, xác thực quyền sở hữu và ký số giao dịch.
  3. **Smart Contract & Blockchain:** Xử lý logic và ghi nhận trạng thái thay đổi lên sổ cái Cardano.

## 3. Work completed

### 3.1. Tạo ví Testnet
* **Công cụ:** Eternl Cardano Light Wallet (v2.3.3.1).
* **Cấu hình mạng:** Đã chuyển đổi sang mạng thử nghiệm **Pre-production (Preprod)**.
* **Tên tài khoản:** `MynameisHiu (#0)`
* **Địa chỉ ví nhận (Testnet Address):**
  ```text
  addr_test1qr3r5s264k27atdr4h4pqs0562a5qu6r3hk895drfja0j5srdy8ectp2lxy888z05x3zqasaurjgxcptuxdztq090v4srfexg0
  ```
* *Lưu ý bảo mật:* Tuyệt đối không chia sẻ hay chụp ảnh cụm từ khôi phục (Seed Phrase) và khóa bí mật (Private Key).

### 3.2. Nhận token từ Faucet & Giao dịch thử nghiệm
* **Nguồn nhận:** Cardano Testnets Faucet (Pre-production).
* **Số lượng nhận:** `+10,000 tADA` (tADA).
* **Trạng thái:** Thành công (`Success`).
* **Địa chỉ Faucet gửi đi:**
  ```text
  addr_test1vzpwq95z3xyum8vqndgdd9mdnmafh3djcxnc6jemlgdmswcve6tkw
  ```

### 3.3. Kiểm tra giao dịch (Transaction & Explorer)
* **Transaction Hash (TxID):**
  ```text
  bc752c4f13dd0608ee38c7dbdc74d5018455233c085f1c05fc6502bc822f4f51
  ```
* **Thời gian ghi nhận:** `11/27/2026, 03:41:24 PM`(Epoch:329).
* **Chi tiết trên ví & Explorer:** Giao dịch nhận `tADA` đã được xác nhận trên mạng lưới, số dư ví cập nhật thành `10,000 tADA`.

### 3.4. Kết nối ví (Connect Wallet) vào dApp
* **dApp sử dụng:** **Minswap** (Sàn giao dịch phi tập trung - DEX trên mạng Cardano Preprod: `testnet-preprod.minswap.org`).
* **Phương thức kết nối:** Sử dụng trình duyệt dApp tích hợp trên ví Eternl (dApp Browser) để kết nối trực tiếp tài khoản `MynameisHiu` với giao diện Portfolio của Minswap.
* **Kết quả:** Minswap hiển thị chính xác địa chỉ ví (`addr_test1qr3r5s264k27atdr4h4pqs0562a5qu6r3hk895drfja0j5srdy8ectp2lxy888z05x3zqasaurjgxcptuxdztq090v4srfexg0`) và tổng tài sản hiện có là `4,999.820287 tA` (ADA).

---
### 3.5 Checklist hoàn thành yêu cầu

- [x] Tạo ví testnet (Ví Eternl mạng Cardano Preprod)
- [x] Nhận token faucet (`10,000 tADA`) và gửi faucet
- [x] Thực hiện/nhận transaction thành công
- [x] Xem và đối chiếu transaction hash trên lịch sử ví / Explorer
- [x] Connect wallet vào một dApp đơn giản (Kết nối thành công với Minswap Testnet)

---

## 4. Evidence


![Testnet](image-18.png)

![dapp](image-19.png)


## 5. Blockers

What failed, what error appeared, and what will you try next?

## 6. Takeaway

One short paragraph connecting this session to the next one.
