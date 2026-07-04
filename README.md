# HNKS25CNTT1_FastAPI_Session01_Ex01

## Giới thiệu
Bài tập này tập trung vào việc triển khai một API sử dụng FastAPI và SQLAlchemy ORM để quản lý phiếu kho vận. Mục tiêu chính là xử lý rủi ro khi người dùng gửi dữ liệu trùng lặp (cụ thể là `warehouse_code`) bằng cách thực hiện kiểm tra trước khi ghi dữ liệu vào cơ sở dữ liệu MySQL, từ đó ngăn chặn lỗi `IntegrityError` và cung cấp phản hồi lỗi rõ ràng cho người dùng.

## Các chức năng đã triển khai
-   **API Endpoint:** Triển khai endpoint `POST /inventories` để tạo phiếu kho vận mới.
-   **SQLAlchemy ORM:** Sử dụng SQLAlchemy để định nghĩa `InventoryModel` và tương tác với cơ sở dữ liệu MySQL.
-   **Kiểm tra trùng lặp chủ động:** Trước khi thêm bản ghi mới, API sẽ thực hiện câu lệnh `SELECT` để kiểm tra sự tồn tại của `warehouse_code`.
-   **Xử lý lỗi tùy chỉnh:** Nếu `warehouse_code` đã tồn tại, API sẽ trả về lỗi `HTTP 400 Bad Request` với thông báo cụ thể "Mã kho vận đã tồn tại trên hệ thống, không thể tạo trùng".
-   **Quản lý Session an toàn:** Đảm bảo session cơ sở dữ liệu được đóng an toàn sau mỗi yêu cầu.
-   **Pydantic Model:** Định nghĩa cấu trúc dữ liệu đầu vào và đầu ra cho API.

## Hướng dẫn chạy chương trình

### 1. Yêu cầu
-   Python 3.7+
-   MySQL Server đang chạy

### 2. Cài đặt môi trường
1.  **Tạo và kích hoạt môi trường ảo (Virtual Environment):**
    ```bash
    python -m venv venv
    # Trên Linux/macOS:
    source venv/bin/activate
    # Trên Windows:
    venv\Scripts\activate
    ```

2.  **Cài đặt các thư viện cần thiết:**
    ```bash
    pip install fastapi uvicorn "sqlalchemy[pymysql]" pydantic
    ```
    (Sử dụng `sqlalchemy[pymysql]` để đảm bảo cài đặt driver `pymysql`)

### 3. Cấu hình cơ sở dữ liệu
-   Mở file `main.py`.
-   Thay đổi chuỗi kết nối `SQLALCHEMY_DATABASE_URL` để phù hợp với thông tin MySQL của bạn.
    ```python
    # Ví dụ:
    SQLALCHEMY_DATABASE_URL = "mysql+pymysql://user:password@localhost:3306/your_database_name"
    ```
    Hãy đảm bảo rằng database `your_database_name` đã được tạo trên MySQL server của bạn và user/password có quyền truy cập.

### 4. Chạy ứng dụng
```bash
uvicorn main:app --reload
```
Ứng dụng sẽ chạy trên `http://127.0.0.1:8000`.

### 5. Kiểm tra API
Bạn có thể truy cập tài liệu Swagger UI tại `http://127.0.0.1:8000/docs` để kiểm tra API.

**Ví dụ tạo mới một phiếu kho vận (thành công):**
`POST` request tới `http://127.0.0.1:8000/inventories`

Body (JSON):
```json
{
  "warehouse_code": "WH-HN-01",
  "location": "A-01-01"
}
```

**Ví dụ tạo trùng phiếu kho vận (lỗi 400):**
Gửi lại request trên một lần nữa với cùng `warehouse_code`.

Body (JSON):
```json
{
  "warehouse_code": "WH-HN-01",
  "location": "A-01-02" 
}
```
API sẽ trả về lỗi HTTP 400 với thông báo: `{"detail": "Mã kho vận đã tồn tại trên hệ thống, không thể tạo trùng"}`.
