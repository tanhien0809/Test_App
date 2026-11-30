# Trang thi trắc nghiệm cho học sinh THPT

Giáo viên tải bộ câu hỏi lên, học sinh đăng nhập để làm bài. Giao diện chạy trên Vercel, đăng nhập và dữ liệu chạy trên Supabase (gói miễn phí đủ cho lớp học, trường nhỏ).

## Cấu trúc

- `index.html`: toàn bộ giao diện (đăng nhập, học sinh, giáo viên)
- `config.js`: địa chỉ và khóa công khai của Supabase
- `schema.sql`: bảng dữ liệu, phân quyền và hàm chấm điểm

## Bước 1. Tạo Supabase

1. Vào https://supabase.com, tạo project mới.
2. Mở **SQL Editor**, dán toàn bộ `schema.sql`, bấm **Run**.
3. Vào **Project Settings → API**, chép **Project URL** và **anon public key** vào `config.js`.
4. Vào **Authentication → Providers → Email**. Nếu học sinh chưa có email để xác nhận, tắt **Confirm email**. Khi bật, học sinh phải bấm liên kết trong email trước khi đăng nhập.
5. Vào **Authentication → URL Configuration**, đặt **Site URL** là địa chỉ Vercel của bạn sau khi deploy (bước 2).

## Bước 2. Deploy lên Vercel

Cách 1, dùng GitHub: đưa thư mục này lên một repository, vào https://vercel.com/new, import repository đó, giữ nguyên mọi thiết lập (Framework Preset: Other), bấm **Deploy**.

Cách 2, dùng dòng lệnh:

```
npm i -g vercel
cd thi-trac-nghiem-vercel
vercel --prod
```

## Bước 3. Tạo tài khoản giáo viên

1. Mở trang web đã deploy, chọn **Tạo tài khoản mới** và đăng ký bằng email của giáo viên.
2. Trong Supabase SQL Editor, chạy lệnh sau (đổi email):

```sql
update public.profiles set role = 'teacher'
where id = (select id from auth.users where email = 'giaovien@truong.edu.vn');
```

3. Đăng nhập lại. Giao diện giáo viên sẽ hiện ra.

Học sinh tự đăng ký tại trang chủ và mặc định là học sinh. Không ai tự nâng mình lên giáo viên được, vì quyền này chỉ đổi được bằng lệnh SQL ở trên.

## Định dạng câu hỏi

```
Thủ đô của Việt Nam là gì?
A. Huế
B. Hà Nội
C. Đà Nẵng
D. Cần Thơ
Đáp án: B
Giải thích: Hà Nội là thủ đô của Việt Nam.

Câu tiếp theo...
```

Các câu cách nhau một dòng trống. Dòng giải thích không bắt buộc. Giáo viên có thể dán trực tiếp hoặc chọn file `.txt`.

## Bảo mật

- Đáp án đúng nằm trong bảng mà học sinh không đọc được. Học sinh chỉ nhận được đáp án sau khi nộp bài, qua hàm `submit_attempt`.
- Điểm được tính trong database, học sinh không sửa được điểm từ trình duyệt.
- `anon key` được phép công khai. Không bao giờ đưa `service_role` key vào `config.js`.

## Chưa có trong bản này

- Sửa từng câu hỏi (hiện tại xóa bộ đề rồi tạo lại)
- Quên mật khẩu (dùng **Authentication → Users** của Supabase để đặt lại)
- Giới hạn số lần làm bài và chống gian lận như theo dõi chuyển tab
- Đồng hồ tính phía server (hiện tính phía trình duyệt)
