# Confidential Data Marketplace (FHEVM Demo)

## 📌 Giới thiệu
**Confidential Data Marketplace** là một ứng dụng minh họa cách sử dụng **Fully Homomorphic Encryption (FHE)** trên blockchain với FHEVM.  
Người bán có thể **upload dữ liệu đã mã hóa**, và người mua có thể **trả phí để truy cập hoặc chạy AI model trên dữ liệu mã hóa** mà không cần giải mã.

Điều này giúp:
- Bảo vệ dữ liệu nhạy cảm (Confidential Data)
- Tạo marketplace cho AI dữ liệu riêng tư
- Hỗ trợ các use-case như: y tế, tài chính, bỏ phiếu ẩn danh, dữ liệu đào tạo AI.

---

## 🏗 Kiến trúc
1. **Smart Contract (Solidity + FHEVM library)**  
   - Lưu thông tin dữ liệu mã hóa (hash, owner, giá)
   - Xử lý giao dịch mua
   - Cho phép truy cập FHE hoặc inference trên dữ liệu

2. **Frontend (React)**  
   - Upload dataset (mã hóa trước khi gửi)
   - Hiển thị danh sách dữ liệu
   - Giao dịch mua và nhận quyền truy cập
   - Chạy AI inference trên dữ liệu mã hóa

3. **FHEVM & Zama SDK**  
   - Xử lý mã hóa/giải mã
   - Hỗ trợ encrypted computation on-chain

---

## 🚀 Cách chạy local

### 1. Cài đặt dependencies
```bash
git clone <REPO_URL>
cd confidential-data-marketplace
npm install
```

### 2. Chạy Hardhat node
```bash
npx hardhat node
```

### 3. Deploy Smart Contract
```bash
npx hardhat run scripts/deploy.js --network localhost
```

### 4. Chạy Frontend
```bash
cd frontend
npm install
npm start
```

---

## 🧪 Test
```bash
npx hardhat test
```

---

## 📹 Demo video
- **Link Video Walk-through:** [YouTube Demo](https://youtube.com/demo-link)

---

## 📂 Cấu trúc dự án
```
confidential-data-marketplace/
│
├── contracts/         # Smart contracts Solidity
├── test/              # Unit tests Hardhat
├── scripts/           # Deploy scripts
├── frontend/          # React frontend
├── README.md
└── package.json
```

---

## 🤝 Đóng góp
Mọi ý tưởng và PR đều được hoan nghênh!

---

## 📜 Giấy phép
MIT License
