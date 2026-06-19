## Đáp án lựa chọn: **B**

### Phân tích vì sao phương án B là tối ưu nhất

Phương án B đáp ứng đầy đủ 5 thành phần quan trọng của một prompt chất lượng cao:

| Thành phần                    | Thể hiện trong phương án B                                                                                        |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Vai trò (Role)**            | "Hãy đóng vai trò là một Java Senior Developer"                                                                   |
| **Mục tiêu (Objective)**      | "tái cấu trúc logic rẽ nhánh lồng nhau phức tạp thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)" |
| **Ngữ cảnh (Context)**        | Đề cập trực tiếp đến class `DiscountService` và vấn đề nested conditions                                          |
| **Ràng buộc (Constraints)**   | "Giữ nguyên logic nghiệp vụ", "không thay đổi kiểu dữ liệu đầu vào/đầu ra", "sử dụng Java 11"                     |
| **Định dạng đầu ra (Format)** | "Trình bày dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt"                           |

### Vì sao đây là prompt tốt nhất?

Prompt B mô tả chính xác:

1. **AI cần làm gì**

   * Refactor code.
   * Chuyển từ nested if-else sang guard clauses.

2. **AI phải giữ lại điều gì**

   * Không được làm thay đổi nghiệp vụ tính chiết khấu.
   * Không thay đổi chữ ký phương thức.

3. **AI thực hiện theo tiêu chuẩn nào**

   * Java 11.
   * Phong cách Senior Developer.

4. **AI phải trả kết quả như thế nào**

   * Mã nguồn hoàn chỉnh.
   * Có giải thích ngắn.

Nhờ đó AI có đủ thông tin để tạo ra kết quả chính xác, giảm nguy cơ làm sai logic nghiệp vụ khi refactor.

---

## Loại trừ phương án A

### Prompt A

> "Tái cấu trúc code Java trên để nó đẹp hơn."

### Nhược điểm

**Thiếu Vai trò (Role)**

* Không xác định AI đang đóng vai trò gì.

**Thiếu Mục tiêu cụ thể**

* "Đẹp hơn" là khái niệm rất mơ hồ.
* AI có thể đổi tên biến, format code hoặc làm việc khác thay vì dùng guard clauses.

**Thiếu Ràng buộc**

* Không yêu cầu giữ nguyên nghiệp vụ.
* AI có thể vô tình thay đổi logic tính chiết khấu.

**Thiếu Định dạng đầu ra**

* Không biết cần trả mã nguồn hoàn chỉnh hay chỉ gợi ý.

### Nguy cơ

AI có thể:

* Chỉ format lại code.
* Chuyển sang switch-case.
* Thay đổi thuật toán.
* Không sử dụng guard clauses như mong muốn.

=> Prompt quá chung chung, kết quả khó kiểm soát.

---

## Loại trừ phương án C

### Prompt C

> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

### Nhược điểm

**Mục tiêu không phù hợp với bài toán**

* Yêu cầu đề bài là sử dụng **guard clauses**.
* Prompt lại ép sử dụng **Stream API**.

### Nguy cơ về kỹ thuật

`Stream API` được thiết kế chủ yếu cho:

* Xử lý tập hợp dữ liệu (Collection).
* Mapping, Filtering, Reducing.

Trong khi bài toán này chỉ là:

* Logic điều kiện nghiệp vụ.
* Không có danh sách dữ liệu để stream.

Do đó việc ép dùng Stream API có thể:

* Làm code khó đọc hơn.
* Tạo giải pháp "ngắn nhưng không rõ ràng".
* Đi ngược nguyên tắc Clean Code.

### Thiếu ràng buộc bảo toàn nghiệp vụ

Prompt không yêu cầu rõ:

* Giữ nguyên business logic.
* Không thay đổi đầu vào/đầu ra.

Điều này làm tăng nguy cơ AI refactor sai.

---

