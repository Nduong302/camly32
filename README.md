# Trái Cây Yêu Thích Của Tôi

Dự án cuối khoá "Advanced Styling with Responsive Design" - trang web responsive
sử dụng phương pháp mobile-first, có 3 chế độ xem (di động / máy tính bảng /
màn hình lớn) và phản hồi theo tuỳ chọn hệ thống của người dùng (giảm chuyển
động, bảng màu tối/sáng).

## Cấu trúc thư mục
```
index.html
css/
  style.css
images/
  apple.svg, banana.svg, orange.svg, grapes.svg, watermelon.svg,
  strawberry.svg, pineapple.svg, cherry.svg, lemon.svg
```

## Breakpoints
- Di động (mặc định, mobile-first): lưới 1 cột, gap 10px
- Máy tính bảng (`min-width: 772px`): lưới 2 cột, ảnh bo tròn, hình cuối chiếm 2 cột
- Màn hình lớn (`min-width: 992px`): cứ mỗi hình thứ 3 chiếm 2 cột, bỏ bo tròn

## Xem trực tiếp
Trang được host bằng GitHub Pages tại:
`https://<tên-người-dùng>.github.io/<tên-repo>/`
