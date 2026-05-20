### Bài 0.1 — Chào thế giới (5 phút)

#### Console.log

- Dùng để gỡ lỗi hoặc kiểm tra dữ liệu
- Hiển thị trên console của trình duyệt
- Không làm ảnh hưởng đến cấu trúc trang

#### Document.write

- Hiển thị trực tiếp nội dung trên trang
- Hiển thị luôn trên giao diện trang
- Có thể ảnh hưởng đến cấu trúc trang do ghi đè nội dung lên

### Bài 0.2 — Khai báo biến (10 phút)

**Câu hỏi phân biệt:**
| Câu hỏi | `let` | `const` | `var` |
|---------|-------|---------|-------|
| Có thể thay đổi giá trị? | ✅ Có | ❌ Không | ✅ Có |
| Có thể khai báo lại? | ❌ Không | ❌ Không | ✅ Có |
| Nên dùng trong code mới? | ✅ | ✅ | ❌ Tránh |

#### var

- var đã bị lỗi thời và nên tránh do không có phạm vi khối (Block scope) nên nếu khai báo var ở trong một
  khối như for hay if thì nó vẫn tồn tại bên ngoài khối đó
- var có thể khai báo lại mà không bị báo lỗi nên dẫn đến việc ghi đè âm thầm

#### let

- let sẽ chỉ tồn tại trong phạm vi khối mà nó được tạo ra và khi ra khỏi khối nó sẽ biến mất
- let không thể khai báo 1 biến trùng tên và sẽ bị báo lỗi điều này tránh việc ghi đè dữ liệu

#### const

- Cũng giống như let nhưng const sẽ không cho phép thay đổi giá trị vì nó là hằng số việc đó giúp các lập trình viên có thể làm cho biến không bị gán lại giá trị bảo vệ tính toàn vẹn dữ liệu

### Bài 0.3 — Các kiểu dữ liệu (10 phút)

- Dấu ""; ''; ``; đều được sử dụng để định nghĩa chuỗi, tuy nhiên 2 dấu "", ''; thì không thể chuyền biến vào được còn cái thứ 3 thì có thể chuyền biến cũng như hỗ trợ đa dòng

| `Giá trị`            | `Kết quả` |
| -------------------- | --------- |
| undefined            | undefined |
| true / false         | boolen    |
| 123 / NaN / Infinity | number    |
| Symbol('id')         | symbol    |
| "Hello"              | string    |

### Bài 0.4 — Template Literal (10 phút)

<img src="/Users/hanguyen/Documents/session_03_javascript/exercises/screenshots/Screenshot 2026-05-20 at 08.58.07.png" width="300" alt="" >

### Bài 0.5 — Toán tử số học (10 phút)

<img src="/Users/hanguyen/Documents/session_03_javascript/exercises/screenshots/Screenshot 2026-05-20 at 08.59.29.png" width="300" alt="" >

### Bài 0.6 — Toán tử so sánh (10 phút)

<img src="/Users/hanguyen/Documents/session_03_javascript/exercises/screenshots/Screenshot 2026-05-20 at 09.06.00.png" width="300" alt="" >
