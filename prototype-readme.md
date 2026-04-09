# Prototype README: Vinmec AI Triage (Trợ lý Điều dưỡng Sơ yếu Thông minh)

## 1. Thông tin chung

- **Tên dự án:** Vinmec AI Triage
- **Nhóm:** 08
- **Track:** Vinmec
- **Mô tả ngắn gọn:** Hệ thống AI đóng vai trò "Điều dưỡng sơ yếu", thu thập thông tin nhân khẩu học và phân tích triệu chứng bằng ngôn ngữ tự nhiên để gợi ý chuyên khoa khám bệnh. Hệ thống kết hợp lớp kiểm duyệt nhanh (Thin Human-Triage) dành cho Điều dưỡng thật để rút ngắn luồng đặt lịch khám mà vẫn đảm bảo an toàn y khoa tuyệt đối.

## 2. Các liên kết quan trọng (Links)

- **Live Demo (Frontend):** https://vynmed-triagle.vercel.app
- **Repository Backend & Frontend:** https://github.com/stardust-zip/AI20K-Lab-Hackathon-2-days

## 3. Các tính năng chính trong Prototype

Prototype hiện tại tập trung giải quyết 4 kịch bản người dùng (User Stories) cốt lõi:

1. **Luồng Tự động (AI tự tin > 85%):** Trích xuất triệu chứng và trả kết quả chuyên khoa gợi ý kèm Disclaimer y khoa.
2. **Luồng Thin Human-Triage (AI tự tin 60-85%):** AI đẩy tóm tắt bệnh án vào hàng đợi (Queue) cho Điều dưỡng trực online duyệt nhanh trong 15-30 giây qua bảng điều khiển thời gian thực (Supabase Realtime).
3. **Cảnh báo khẩn cấp (Red Flags):** Quét triệu chứng đầu vào bằng Vector Search, nếu khớp với các bệnh lý nguy hiểm (đột quỵ, nhồi máu cơ tim) sẽ kích hoạt luồng Cấp cứu gọi 115 ngay lập tức (Recall > 99.5%).
4. **Bảo mật Dữ liệu Y tế (De-identification):** Ẩn danh hóa thông tin cá nhân (Tên, SĐT, ID) trước khi gửi qua API của LLM để đảm bảo an toàn dữ liệu.

## 4. Kiến trúc & Công nghệ (Tech Stack)

- **Frontend (Patient + Nurse App):** Next.js (React), Tailwind CSS, Shadcn UI.
- **Backend & AI Orchestration:** Python, FastAPI, LangChain / LangGraph.
- **Database & Vector Store:** Supabase (PostgreSQL + `pgvector`) để lưu trữ log và Semantic Memory.
- **LLM & Privacy:** Azure OpenAI (GPT-4o-mini), Microsoft Presidio (cho De-identification).

## 5. Hướng dẫn chạy Prototype (Local Development)

### Yêu cầu hệ thống

- Docker & Docker Compose (cho Backend).
- Node.js & npm/yarn/pnpm (cho Frontend).

### Bước 1: Cấu hình môi trường

Tạo file `.env` từ file `.env.example` tại thư mục gốc và điền các khóa API cần thiết:

```env
OPENAI_API_KEY=your_key_here
DATABASE_URL=postgresql://...
```

_(Tham khảo `README.md` gốc để biết thêm chi tiết các biến môi trường)_

### Bước 2: Chạy Backend (AI Server)

- **Với Linux:** Chạy lệnh `make up` để khởi động Docker container ở chế độ detached.
- **Với Windows:** Chạy lệnh `docker compose up -d`.
  Backend sẽ chạy tại cổng `8000`.

### Bước 3: Chạy Frontend (Next.js)

Mở một terminal mới, điều hướng vào thư mục frontend và chạy các lệnh sau:

```bash
cd frontend
npm install
npm run dev
```

Truy cập `http://localhost:3000` trên trình duyệt để sử dụng ứng dụng.

## 6. Phân công công việc (Task Allocation)

_(Ghi chú: Điền vai trò thực tế của từng thành viên trong quá trình làm hackathon/bài tập này)_

- **Nguyễn Ngọc Khánh Duy**: Thiết kế kiến trúc AI, viết System Prompt, tích hợp LangChain và FastAPI.
- **Nguyễn Ngọc Hưng**: Phát triển giao diện Frontend (Next.js), làm luồng Chatbot cho bệnh nhân.
- **Nguyễn Ngọc Hiếu**: Xây dựng DB Supabase, luồng Thin Human-Triage (Realtime Queue) cho Điều dưỡng.
