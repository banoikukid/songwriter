# Songwriting-Min (Songwriter Skill)

> **Writer-First Vietnamese Songwriting Skill for AI & Human Cowriting.**  
> Sáng tác, sửa và hoàn thiện ca khúc tiếng Việt từ title/lời, Tứ, melody, groove/track, chord/harmony, brief hoặc bản nháp thô.

---

[SKILL.md](SKILL.md) là nguồn chuẩn cho cách viết, phân luồng FAST/DEEP, chỉnh cục bộ và handoff Suno. [MANIFEST.md](MANIFEST.md) kê phiên bản và tài liệu; [routing smoke](tests/routing-smoke.md) hướng dẫn thử hồi quy.

Skill chỉ đưa ra ca từ, phân tích và gói văn bản khi được yêu cầu; không tự gọi Suno hoặc tạo audio. Chất lượng khớp nhạc cần demo nghe được.

## 🤖 Hướng Dẫn Nạp Vào AI Agent (Usage with AI Agents)

Để sử dụng bộ kỹ năng này với các AI coding assistant (Skill không yêu cầu API/service riêng của chính nó; model quota/cost phụ thuộc provider đang dùng):

### 1. Claude Code
Clone trực tiếp vào thư mục skills toàn cục:
```bash
git clone https://github.com/banoikukid/songwriter.git ~/.claude/skills/songwriting-min
```
Hoặc đặt vào thư mục `.claude/skills/songwriting-min` trong project hiện tại của bạn.

### 2. Antigravity IDE & CLI
```bash
git clone https://github.com/banoikukid/songwriter.git ~/.antigravity/skills/songwriting-min
```

### 3. Codex CLI & VS Code
```bash
git clone https://github.com/banoikukid/songwriter.git ~/.codex/skills/songwriting-min
```

### 4. Hệ sinh thái Agent chung (`.agents`)
```bash
git clone https://github.com/banoikukid/songwriter.git ~/.agents/skills/songwriting-min
```

Sau khi cài đặt, bạn chỉ cần yêu cầu agent trong terminal:
> *"Hãy áp dụng skill songwriting-min để sáng tác một ca khúc từ ý tưởng: [Brief của bạn]"*

---

## 📄 Giấy Phép & Bản Quyền (License)

Dự án được phân phối dưới giấy phép **[MIT License](LICENSE)**. Phát triển phục vụ cộng đồng nhạc sĩ, nhà sản xuất âm nhạc và người sáng tạo nội dung ca khúc tiếng Việt.
