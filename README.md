# itc_hello

Simple Sui Move package cho ví dụ object chia sẻ (shared object) với lời chào có thể cập nhật.

## Thông tin deploy

- **Package ID (đã deploy):** `0xf840baba8a4ac1a05926039e7bffd7a333d892b5ca0f372fd62376e01a20e9d9`
- **Module:** `greeting`
- **Đường dẫn module đầy đủ:** `0xf840baba8a4ac1a05926039e7bffd7a333d892b5ca0f372fd62376e01a20e9d9::greeting`

## Chức năng chính

Module `itc_hello::greeting` định nghĩa:

- `Greeting` (shared object) gồm:
  - `id: UID`
  - `text: string::String`
- `new(ctx: &mut TxContext)`: tạo `Greeting` mới với text mặc định `"Hello world!"` rồi `share_object`.
- `update_text(greeting: &mut Greeting, new_text: string::String)`: cập nhật text cho `Greeting`.

Vì là shared object nên mọi tài khoản đều có thể gọi `update_text` nếu có quyền tương tác với object trên chain.

## Cấu trúc repo

- `Move.toml`: cấu hình package Move
- `sources/itc_hello.move`: source code module `greeting`
- `build/`: artifacts sau khi build (đã ignore trong git)

## Yêu cầu

- Cài [Sui CLI](https://docs.sui.io/guides/developer/getting-started/sui-install)
- Có ví Sui và gas coin trên network bạn đang dùng

## Cách chạy local

### 1) Build

```bash
sui move build
```

### 2) Test

```bash
sui move test
```

### 3) Publish (nếu cần deploy lại)

```bash
sui client publish --gas-budget 100000000
```

Sau khi publish, CLI sẽ trả về package ID mới.

## Tương tác với package đã deploy

> Dùng package ID hiện tại: `0xf840baba8a4ac1a05926039e7bffd7a333d892b5ca0f372fd62376e01a20e9d9`

### Tạo Greeting mới (`new`)

Gọi function:

- target: `0xf840baba8a4ac1a05926039e7bffd7a333d892b5ca0f372fd62376e01a20e9d9::greeting::new`
- arguments: không có

Sau transaction thành công, lấy `objectId` của `Greeting` mới tạo từ transaction effects/events.

### Cập nhật text (`update_text`)

Gọi function:

- target: `0xf840baba8a4ac1a05926039e7bffd7a333d892b5ca0f372fd62376e01a20e9d9::greeting::update_text`
- arguments:
  1. `greeting`: object ID của `Greeting` (shared object)
  2. `new_text`: chuỗi mới

Ví dụ `new_text`: `"Xin chao ITC!"`.

---

Nếu bạn muốn, mình có thể bổ sung thêm một script CLI mẫu đầy đủ (transaction command) cho đúng network bạn đang dùng (`devnet`, `testnet` hoặc localnet).
