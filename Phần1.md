Hibernate bắt buộc phải có @Id vì mỗi Entity cần một khóa chính để định danh duy nhất bản ghi trong database. Nếu thiếu, Hibernate không thể quản lý dữ liệu → lỗi “No identifier specified for entity”.

Để tên bảng trong database khác với tên class Java, dùng annotation @Table(name = "ten_bang").