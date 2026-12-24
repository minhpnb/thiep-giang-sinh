# 🎄 Thiệp Giáng Sinh

Thiệp Giáng sinh trên GitHub Pages: cảnh đêm tuyết rơi, cây thông nhấp nháy đèn,
ông già Noel bay qua mặt trăng, người tuyết vẫy tay và nhạc nền Giáng sinh
(Jingle Bells · We Wish You a Merry Christmas · Silent Night) phát bằng Web Audio —
không cần file nhạc, không bản quyền.

**Xem thiệp:** https://minhpnb.github.io/thiep-giang-sinh/

## Tùy chỉnh người nhận

Bấm **✏️ Tùy chỉnh thiệp** trên trang, hoặc gắn tham số vào link:

```
https://minhpnb.github.io/thiep-giang-sinh/?to=Bạn+thân&from=Minh&msg=Chúc+bạn+Giáng+sinh+ấm+áp!
```

- `to` — tên người nhận
- `from` — tên người gửi
- `msg` — lời chúc (xuống dòng bằng `%0A`)

Nút **🔗 Sao chép link gửi bạn** sẽ tạo sẵn link chứa nội dung thiệp của bạn.

## Kỹ thuật

Một file `index.html` duy nhất: SVG animation + Canvas tuyết rơi + Web Audio.
Nhạc chỉ phát sau khi bấm "Mở thiệp" vì trình duyệt chặn tự phát âm thanh.
Chạm vào cây thông để xem pháo tuyết 🎉
