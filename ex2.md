Phần 1: Phân tích Logic
Câu lệnh UPDATE trên không tác động được vào CSDL vì 2 lý do chính:

Thiếu Annotation @Modifying: Mặc định, annotation @Query được thiết kế cho các câu lệnh SELECT. Khi bạn thực hiện UPDATE hoặc DELETE, Spring Data JPA cần @Modifying để hiểu rằng nó cần gọi phương thức executeUpdate() của JDBC thay vì executeQuery(). Nếu thiếu, lệnh UPDATE sẽ bị bỏ qua hoặc gây lỗi thực thi ngầm.

Thiếu cơ chế Transaction (@Transactional): Mọi thao tác thay đổi dữ liệu (Write) trong JPA bắt buộc phải chạy trong một Giao dịch (Transaction). Nếu không có Transaction, các thay đổi chỉ nằm ở vùng nhớ tạm (Persistence Context) và không bao giờ được COMMIT