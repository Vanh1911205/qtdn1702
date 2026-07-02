# HN-QTDN-17-02-N2 - Odoo HRM Addons

Repo nay chua phan code bai lam tach rieng tu project Odoo Business-Internship.

## Module chinh

- `nhan_su`: quan ly ho so nhan vien, don vi, chuc vu, bang cap/chung chi, lich su cong tac va nhan dien khuon mat.
- `quan_ly_cham_cong_luong`: quan ly cham cong, hop dong, luong co ban, phieu luong, khen thuong/ky luat, giao dien backend theme va cac controller AI/chatbot.
- `quan_ly_van_ban`: quan ly van ban den, van ban di, loai van ban va lien ket du lieu nhan su.

## Cach su dung

Copy cac thu muc trong `addons/` vao thu muc addons cua Odoo 15, sau do cap nhat danh sach ung dung va cai dat/cap nhat cac module tu giao dien Odoo.

Vi du chay cap nhat module:

```bash
python3 odoo-bin.py -c odoo.conf -d odoo -u nhan_su,quan_ly_van_ban,quan_ly_cham_cong_luong
```

## Luong nghiep vu tong quan

He thong tap trung vao HRM lam du lieu goc: ho so nhan vien duoc su dung boi cac nghiep vu cham cong, hop dong, tinh luong, khen thuong/ky luat va quan ly van ban.
