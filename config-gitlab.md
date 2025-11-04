# SSH Key Setup cho GitLab nội bộ

## 1. Tạo SSH Key mới

Tạo một cặp khóa RSA 4096-bit và lưu tại thư mục `~/.ssh`:

```bash
ssh-keygen -t rsa -b 4096 -C "example@company.com" -f ~/.ssh/id_rsa_company
```

* **`-C`**: gán email nhận diện
* **`-f`**: chỉ định tên file (nếu không, mặc định là `id_rsa`)
* Có thể để trống passphrase để khỏi phải nhập mỗi lần dùng

---

## 2. Thêm key vào SSH Agent

Khởi động agent và nạp key:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa_company
```

---

## 3. Cấu hình file `~/.ssh/config`

Mở file config:

```bash
nano ~/.ssh/config
```

Thêm đoạn cấu hình sau:

```
Host gitlab.company.com
  HostName gitlab.company.com
  User git
  IdentityFile ~/.ssh/id_rsa_company
  IdentitiesOnly yes
```

> Nếu file chưa tồn tại, lệnh `nano` sẽ tự tạo mới.

---

## 4. Thêm public key vào GitLab

Hiển thị public key:

```bash
cat ~/.ssh/id_rsa_company.pub
```

Copy toàn bộ chuỗi bắt đầu bằng `ssh-rsa ...`

Truy cập:

```
https://gitlab.company.com/profile/keys
```

→ Dán vào ô **Key** → Nhấn **Add key**

---

## 5. Kiểm tra kết nối SSH

```bash
ssh -T git@gitlab.company.com
```

Lần đầu sẽ hỏi xác nhận fingerprint, gõ `yes`.

Nếu thấy dòng:

```
Welcome to GitLab, @username!
```

→ kết nối thành công.

---

## 6. Clone repository bằng SSH

```bash
git clone git@gitlab.company.com:group/project.git
```

---

## Ghi chú

* Nếu có nhiều key cho nhiều GitLab, tạo file riêng (`id_rsa_personal`, `id_rsa_company`, …)
* Đảm bảo quyền file:

  ```bash
  chmod 700 ~/.ssh
  chmod 600 ~/.ssh/id_rsa_company
  chmod 644 ~/.ssh/id_rsa_company.pub
  ```
