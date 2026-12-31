# TSB RAGE HUB — The Strongest Battlegrounds (Roblox)

Script Lua keyless cho **The Strongest Battlegrounds** (PlaceId `10449761463`), đóng gói thành **1 file duy nhất** đã mã hóa (base64 + XOR), tải qua GitHub raw và tự giải mã khi chạy. Không key system, không yêu cầu link key, không cần tải file thủ công.

## Dán 1 dòng này vào executor

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Donan123ooo/tsb-rage-hub/main/tsb_rage_hub.lua"))()
```

Hoặc bản trong game (tự tải đúng nhánh, chống cache):

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Donan123ooo/tsb-rage-hub/main/tsb_rage_hub.lua?t=" .. tostring(math.floor(tick()))))()
```

Chạy trong lúc đang ở **The Strongest Battlegrounds**, với executor bật `HttpGet` (mặc định của Delta, Xeno, Solara, Codex, Arceus X...).

## Điều khiển
- `RightShift`: ẩn/hiện bảng.
- Kéo thanh tiêu đề để di chuyển bảng.
- Nút **Unload / Destroy Hub**: gỡ sạch (nhả F, xóa ESP, trả Speed/Jump về gốc, tắt Fly/Noclip).

## Tính năng
**Combat**
- Auto Block: đọc animation đối thủ, gửi `KeyPress/KeyRelease` phím **F** qua remote `Communicate` của nhân vật (cơ chế của script open-src trên ScriptBlox). Có bảng AnimationId của Saitama, Garou, Cyborg, Sonic, Metal, Blade, Tatsumaki, Dragon, Tech + danh sách Skill ID.
- Normal / Special range, Skill hold, Panic Block + Panic range, Auto Face.
- Auto Punish (M1 ngay sau khi đỡ), Auto Counter (gặp special → M1 + dash D+Q, hồi 5s), Generic Action detect.
- Auto M1 (range/interval), Auto Combo (chuỗi phím tùy chỉnh, mặc định `1,2,3,4,R`).
- Aimlock (giữ RMB hoặc luôn bật, FOV / speed / max distance).

**Movement**
- Speed hack, Jump hack, Infinite Jump, Noclip, Fly (WASD + Space/Ctrl, có fly speed).

**Visual / Misc**
- ESP (Highlight + tên + khoảng cách), Hitbox Expander (thử nghiệm, part tên `*hitbox*` / `*damagebox*` / `*attackbox*`), TP tới đối thủ gần nhất, Unload.

## Mẹo
- **Đánh tự động:** `Auto Block` + `Auto Face` + `Auto Punish` + `Aimlock (Luôn bật)` + `Auto M1`.
- **Phòng thủ đơn giản:** `Auto Block` + `Panic Block` + `Auto Face`, tắt `Auto M1` / `Auto Combo`.
- **Combo skill:** điền combo của nhân vật vào `Combo keys` rồi bật `Auto Combo` + `Panic Block`.
- Block không ăn: tăng `Normal/Special range` hoặc bật `Generic Action detect` (dùng cho nhân vật mới chưa có ID).

## Ghi chú
- File `tsb_rage_hub.lua` trên repo là bản mã hóa base64 + XOR; nội dung gốc không đăng công khai.
- Bảng AnimationId lấy từ nguồn ScriptBlox (tới 12/2026); TSB cập nhật nhân vật mới thì bật `Generic Action detect`.
- Cơ chế Auto Block/Punish/Counter/Auto M1 phụ thuộc remote `Communicate` của TSB; nếu game đổi remote/payload thì các mục này ngừng hoạt động.
- Aimlock, ESP, Speed/Jump/Noclip/Fly dùng thay đổi phía client; hitbox expander là thử nghiệm, game có thể không ghi nhận.
- Executor vi phạm điều khoản Roblox, có thể bị ban — test bằng tài khoản phụ.

## Tham khảo ScriptBlox
- Autoblock open src — `https://scriptblox.com/raw/The-Strongest-Battlegrounds-Autoblock-open-src-44540`
- auto counter x — `https://scriptblox.com/raw/The-Strongest-Battlegrounds-auto-counter-x-32164`
- OP AUTO BLOCK AND AIMBOT — `https://scriptblox.com/raw/The-Strongest-Battlegrounds-OP-AUTO-BLOCK-AND-AIMBOT-17505`
- Imp X — `https://scriptblox.com/raw/The-Strongest-Battlegrounds-Imp-X-75801`
- 90 FEATURES — `https://scriptblox.com/raw/The-Strongest-Battlegrounds-THE-STRONGEST-BATTLE-GROUNDS-90-FEATURES-238132`
