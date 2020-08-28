# Tự tạo từ điển cho Kobo

## Tài nguyên

- [Open Vietnamese Dictionary Project](https://sourceforge.net/projects/ovdp/): Kho từ điển dành cho Tiếng Việt. Ở đây mình dùng bản lưu trữ trên Github của @[dynamotn](https://github.com/dynamotn/stardict-vi).
- [Penelope](https://github.com/pettarin/penelope.git): Ứng dụng chuyển đổi từ điển có hỗ trợ Kobo. Vì đã ngừng phát triển nên mình dùng bản fork của @[BOOKEEN](https://github.com/BOOKEEN/penelope).

## Tạo từ điển

```bash
sudo apt install dictzip python-dev 
python -m pip install marisa-trie lxml
git clone https://github.com/BOOKEEN/penelope.git
cd penelope
git clone https://github.com/dynamotn/stardict-vi.git
zip -j en-vi.zip stardict-vi/en-vi/*
python -m penelope -i en-vi.zip -f en -t vi -j stardict -p kobo -o dicthtml
```

Thay `en-vi` bằng thư mục tương ứng nếu muốn tạo nhóm ngôn ngữ khác, đồng thời cập nhật `-f en` _(from)_ và `-t vi` _(to)_.