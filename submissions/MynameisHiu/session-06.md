# Session 06 - <DApps & Web3 Ecosystem (Ứng dụng, ví và giao dịch thực tế)>

- Student: <Nguyễn Minh Hiếu   >
- GitHub: [@MynameisHiu](https://github.com/MynameisHiu)
- Submitted: 2026-11-24 
- Commit: <https://github.com/MynameisHiu/Dev-Log-bootcamp/blob/main/submissions/MynameisHiu/session-06.md>

## 1. Summary

* **Kiến trúc 4 lớp của dApp**: Phân tích sự kết hợp giữa Frontend, Wallet, Smart Contract và Blockchain RPC Node, đồng thời làm rõ tính khả thi khi giao diện trang web bị ngừng hoạt động.
* **Phân định thao tác Đọc (Read) vs. Ghi (Write)**: Phân biệt cơ chế truy vấn dữ liệu miễn phí gas qua lệnh `eth_call` và giao dịch làm thay đổi sổ cái có tính phí gas.
* **Ba cấp độ phân quyền ví**: Phân tích ranh giới an toàn giữa Connect Wallet, Sign Message và Approve Token (Allowance).
* **Thực hành triển khai Smart Contract**: Viết, biên dịch, kiểm thử hợp đồng `ClassroomSeat.sol` trên môi trường giả lập Remix VM và triển khai thực tế trên mạng thử nghiệm Ethereum Sepolia Testnet.

## 2. Topic notes

### 2.1\. dApp là gì và Cấu trúc 4 lớp cấu thành

* **Định nghĩa dApp**: Decentralized Application (dApp) là ứng dụng có phần logic hoặc trạng thái được thực thi bằng hợp đồng thông minh (Smart Contract) trên mạng lưới Blockchain. Giao diện người dùng có thể là trang web truyền thống kết hợp với máy chủ và cơ sở dữ liệu.
* **Bốn lớp cấu trúc chính của dApp**:
  1. **Frontend (Giao diện)**: Hiển thị thông tin trực quan và chuẩn bị các yêu cầu tương tác cho người dùng.
  2. **Wallet (Ví)**: Công cụ cho phép người dùng trực tiếp kiểm tra chi tiết giao dịch (tài khoản, mạng, phí gas) và ký xác nhận bằng khóa bí mật.
  3. **Smart Contract (Hợp đồng thông minh)**: Lưu trữ mã lệnh, chứa toàn bộ quy tắc nghiệp vụ, điều kiện kiểm tra và quyền hạn thực thi.
  4. **Blockchain &amp; RPC Node**: Cổng RPC (Remote Procedure Call) chuyển lời gọi đến các node; mạng Blockchain xử lý giao dịch và ghi nhận thay đổi trạng thái vĩnh viễn vào sổ cái.
* **Khả năng vận hành khi website tắt**: Nếu trang web bị sập hoặc ngưng hoạt động, dApp **vẫn có thể tiếp tục tồn tại và vận hành** vì hợp đồng thông minh và trạng thái được lưu trữ trực tiếp trên mạng Blockchain. Người dùng có thể tương tác trực tiếp với hợp đồng thông qua các giao diện thay thế hoặc công cụ phát triển như Etherscan, Remix.

---

### 2.2\. Phân biệt Đọc dữ liệu (Read) vs. Ghi dữ liệu (Write)

* **Đọc dữ liệu qua RPC (Read / eth\_call)**:
  * Truy vấn thông tin có sẵn trên sổ cái (ví dụ: kiểm tra chủ sở hữu vé `#042`, xem biến `totalRegistered`).
  * Thực thi cục bộ qua node RPC mà không tạo giao dịch trên chuỗi.
  * Không cần chữ ký của ví và **không tốn phí gas mạng**.
* **Ghi dữ liệu lên Blockchain (Write / Transact)**:
  * Thực hiện thao tác làm thay đổi trạng thái sổ cái (ví dụ: chuyển nhượng vé `#042`, gọi hàm `register()`).
  * Bắt buộc phải có chữ ký xác thực từ tài khoản có thẩm quyền.
  * **Phải chi trả phí giao dịch (Gas Fee)** bằng đồng coin gốc của mạng cho các validator/thợ đào.

---

### 2.3\. Các thao tác phân quyền trên ví: Connect, Sign và Approve

* **Connect Wallet (Kết nối ví)**: Chia sẻ địa chỉ ví công khai và mạng đang sử dụng cho website để nhận diện danh tính; **chưa hề cấp quyền chuyển nhượng tài sản**.
* **Sign Message (Ký thông điệp)**: Ký một đoạn văn bản off-chain bằng khóa bí mật để xác thực quyền kiểm soát ví mà không tốn gas. Tuy nhiên, cần cảnh giác với các chuẩn chữ ký như **Permit** vì giao thức có thể dùng nó để cấp quyền chi tiêu hoặc rút tài sản sau đó.
* **Approve Token (Cấp hạn mức chi tiêu - Allowance)**: Cấp quyền cho một địa chỉ hợp đồng (Spender) được phép tự động khấu trừ một lượng token nhất định từ ví.
  * *Nguyên tắc an toàn then chốt*: **Ngắt kết nối website KHÔNG tự động thu hồi quyền Approve trên chuỗi**. Muốn hủy bỏ quyền chi tiêu bắt buộc phải gửi giao dịch thu hồi (Revoke / set allowance về 0) directly on-chain.

---

### 2.4\. Vòng đời Giao dịch &amp; Các mảnh ghép Hệ sinh thái Web3

* **Vòng đời trạng thái Giao dịch (Transaction Lifecycle)**:
  1. *Chưa ký/Từ chối*: Người dùng chưa xác nhận lệnh trên ví.
  2. *Pending (Đang chờ)*: Giao dịch đã được ký và gửi đi, nhận được mã **Transaction Hash**, đang nằm trong hàng đợi chờ đóng block (có hash chưa đồng nghĩa thành công).
  3. *Success (Thành công)*: Giao dịch được ghi nhận vào block và thực thi thành công mọi logic.
  4. *Failed / Reverted (Thất bại)*: Giao dịch bị hoàn nguyên do vi phạm lệnh `require` (nếu đã vào block **vẫn bị mất phí gas**).
* **Các ứng dụng Web3 tiêu biểu**:
  * **DeFi**: Tự động hóa giao dịch (Swap), vay và cho vay thông qua các bể thanh khoản (Liquidity Pool).
  * **DAO**: Tổ chức tự trị phi tập trung quản trị cộng đồng và biểu quyết bằng token.
  * **Oracle**: Cầu nối cung cấp dữ liệu ngoại vi (giá cả, sự kiện) cho Smart Contract. Nếu dữ liệu Oracle bị sai hoặc quá cũ, Smart Contract sẽ đưa ra kết quả xử lý sai lệch.

---

### 2.5.1\. Giải đáp Bài tập Nhóm: Quy trình 4 Ô Chuyển Vé `#042`

1. **Ô 1 - Frontend (Giao diện)**: Hiển thị thông tin chiếc vé `#042`, trạng thái sở hữu hiện tại và nút bấm "Chuyển vé" để nhập địa chỉ ví nhận.
2. **Ô 2 - Wallet (Ví)**: Bật cửa sổ yêu cầu kiểm tra địa chỉ ví nhận, mạng kết nối, phí gas ước tính và bấm "Ký/Xác nhận" bằng khóa bí mật.
3. **Ô 3 - Smart Contract**: Thực thi câu lệnh kiểm tra điều kiện `msg.sender` có đúng là chủ sở hữu hiện tại của vé `#042` và vé có hợp lệ để chuyển nhượng không.
4. **Ô 4 - Blockchain**: Các node xác thực đóng block, cập nhật vĩnh viễn quyền sở hữu vé `#042` sang địa chỉ ví nhận và ghi nhận sự kiện (Event).
##### 2.5.2. Hướng dẫn chi tiết bài thực hành: Triển khai và tương tác với ClassroomSeat.sol

* **Bước 1: Soạn thảo và Biên dịch trên Remix IDE:**
  * Truy cập `remix.ethereum.org`, tạo tệp `ClassroomSeat.sol` trong thư mục `contracts`.
  * Dán mã nguồn hợp đồng:
    ```solidity
    // SPDX-License-Identifier: MIT
    pragma solidity 0.8.24;

    contract ClassroomSeat {
        mapping(address => bool) public registered;
        uint256 public totalRegistered;

        event Registered(address indexed attendee, uint256 total);

        function register() external {
            require(!registered[msg.sender], "Already registered");
            registered[msg.sender] = true;
            totalRegistered += 1;
            emit Registered(msg.sender, totalRegistered);
        }
    }
    ```
  * Mở tab **Solidity Compiler**: Chọn compiler phiên bản `0.8.24`, cấu hình EVM version là `shanghai`, tắt tính năng Optimization, sau đó bấm **Compile ClassroomSeat.sol**.
* **Bước 2: Chạy thử trên môi trường mô phỏng (Remix VM):**
  * Chuyển sang tab **Deploy & Run Transactions**.
  * Chọn mục *Environment* là `Remix VM (Osaka)`.
  * Chọn tài khoản Account 1, để `Value = 0`, chọn contract `ClassroomSeat` và bấm **Deploy**.
  * Trong mục *Deployed Contracts*:
    * Nhấn nút Call màu xanh `totalRegistered`: Kết quả trả về `0`.
    * Nhấn nút Transact màu cam `register`: Giao dịch thực thi thành công ngay lập tức.
    * Nhấn lại `totalRegistered`: Bộ đếm tăng lên `1`.
    * Nhập địa chỉ Account 1 vào ô `registered`: Kết quả trả về `true`.
    * Bấm lại `register` bằng Account 1: Giao dịch báo lỗi hoàn nguyên `Already registered` do điều kiện `require` chặn đăng ký lần hai.
* **Bước 3: Triển khai lên Ethereum Sepolia Testnet:**
  * Chuẩn bị ví cá nhân (như MetaMask), chuyển sang mạng **Ethereum Sepolia** (Chain ID: `11155111`), xin test ETH từ các vòi (faucet) chính thức. Tuyệt đối không dùng tiền thật hoặc để lộ seed phrase.
  * Trên Remix, chọn *Environment* là `Browser Extension` (hoặc `Injected Provider`). Ví sẽ yêu cầu xác nhận kết nối.
  * Bấm **Deploy**: Ví bật lên yêu cầu xác nhận giao dịch triển khai kèm phí gas ước tính. Bấm xác nhận và chờ giao dịch hoàn tất.
* **Bước 4: Đối chiếu kết quả trên Etherscan Sepolia:**
  * Mở `sepolia.etherscan.io`, dán mã giao dịch (*Transaction Hash*) hoặc địa chỉ hợp đồng vừa tạo.
  * Kiểm tra các thông số:
    * `Status`: Hiển thị `Success` (màu xanh).
    * `From`: Địa chỉ ví học tập của bạn.
    * `To`: Địa chỉ hợp đồng `ClassroomSeat` vừa triển khai.
    * `Transaction Fee`: Số lượng Sepolia ETH thực tế bị trừ làm phí gas.
* **Xử lý sự cố thường gặp:**
  * *Không đủ test ETH:* Cần xin thêm từ faucet hoặc dùng ví demo có sẵn ETH testnet.
  * *Sai mạng:* Ngắt giao dịch, kiểm tra lại mạng Sepolia trên ví với Chain ID `11155111`.
  * *Giao dịch Pending lâu:* Kiểm tra mã hash trên Etherscan, không bấm gửi liên tục nhiều lần làm tắc nghẽn nonce.

---

### 2.6\. Giải đáp 4 Câu hỏi Kiểm tra Cuối buổi

* **Câu 1: Vì sao xem dữ liệu thường không cần ký ví?**
  * *Trả lời*: Thao tác xem dữ liệu (lệnh `eth_call`) chỉ truy vấn trạng thái có sẵn từ node qua cổng RPC mà không làm thay đổi sổ cái, do đó không tạo giao dịch và không tốn phí gas.
* **Câu 2: Connect wallet khác approve token ở đâu?**
  * *Trả lời*: **Connect wallet** chỉ chia sẻ địa chỉ ví công khai để website nhận diện danh tính và không thể chuyển tài sản; trong khi **Approve token** là giao dịch on-chain cấp hạn mức chi tiêu (allowance) cho Smart Contract tự động rút/chuyển token.
* **Câu 3: Oracle có thể sai ở khâu nào?**
  * *Trả lời*: Oracle có thể sai ở **nguồn dữ liệu gốc bên ngoài** (dữ liệu sai), **khâu truyền tải** (bị can thiệp), hoặc do **dữ liệu bị trễ/quá cũ**.
* **Câu 4: Nêu một bằng chứng giao dịch đã thực thi thành công.**
  * *Trả lời*: Tra cứu mã **Transaction Hash** trên trình khám phá (như Etherscan) thấy trạng thái hiển thị **Success**, đồng thời biến trạng thái trên hợp đồng được cập nhật (ví dụ: `totalRegistered` tăng 1 và `registered(địa_chỉ_ví)` trả về `true`)

## 3. Work completed
* Nắm vững kiến trúc 4 lớp cấu thành một dApp (Frontend, Wallet, Smart Contract, Blockchain/RPC).
* Phân biệt rõ bản chất giữa truy vấn dữ liệu (`eth_call`) không tốn gas và gửi giao dịch thay đổi trạng thái có tính phí.
* Phân tích chi tiết ranh giới an toàn giữa Connect Wallet, Sign Message (cảnh giác với Permit) và Approve Token (Allowance).
* Tìm hiểu nguyên lý hoạt động của các mảnh ghép Web3 chính: DeFi, DAO và vai trò của Oracle.
* Hoàn thành đầy đủ bài tập nhóm "Vẽ đường đi của lệnh chuyển vé" và 4 câu hỏi kiểm tra cuối buổi.
* Thực hành biên dịch, triển khai và kiểm thử hợp đồng `ClassroomSeat.sol` trên cả Remix VM và Sepolia Testnet.

## 4. Evidence


## 5. Blockers



## 6. Takeaway
- Kiến trúc dApp 4 lớp: Kết hợp giữa Frontend, Wallet, Smart Contract và Blockchain/RPC Node
- Đọc (Read) vs Ghi (Write): Đọc dữ liệu qua RPC (eth_call) hoàn toàn miễn phí gas và không cần ký ví, trong khi ghi dữ liệu (transact) làm thay đổi sổ cái, bắt buộc ký ví và chịu phí gas.
- Phân quyền ví (Connect, Sign, Approve): Kết nối ví chỉ chia sẻ địa chỉ công khai, ký thông điệp giúp xác thực off-chain, còn cấp hạn mức Token (Approve/Allowance) không tự động hủy khi ngắt kết nối website.
- Vòng đời Giao dịch và Mảnh ghép Web3: Giao dịch trải qua các trạng thái từ Pending đến Success hoặc Revert (khi Revert vẫn tốn gas); kết nối với hạ tầng DeFi, DAO và cầu nối dữ liệu Oracle.
- Thực hành Smart Contract: Soạn thảo, kiểm thử logic chặn đăng ký trùng lặp của hợp đồng ClassroomSeat.sol trên Remix VM và triển khai thực tế trên Ethereum Sepolia Testnet.

