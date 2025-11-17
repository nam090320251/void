# Tài liệu phân tích Project Void

## 1. Giới thiệu tổng quan

**Void** là một IDE mã nguồn mở, là phiên bản thay thế cho Cursor AI Editor. Void được phát triển dựa trên nền tảng VSCode của Microsoft, tích hợp sâu các tính năng AI để hỗ trợ lập trình viên trong quá trình phát triển phần mềm.

- **Website:** https://voideditor.com
- **GitHub:** https://github.com/voideditor/void
- **Discord:** https://discord.gg/RSNjgaugJs
- **Phiên bản hiện tại:** 1.4.9
- **Giấy phép:** MIT License

### Đặc điểm nổi bật

- ✅ **Mã nguồn mở hoàn toàn** - Minh bạch, có thể tùy chỉnh
- 🔒 **Bảo mật & Riêng tư** - Gửi dữ liệu trực tiếp đến nhà cung cấp AI mà không lưu trữ
- 🤖 **Hỗ trợ đa mô hình AI** - Tương thích với 13+ nhà cung cấp AI
- 💻 **Chạy local được** - Hỗ trợ các mô hình AI local như Ollama
- 🔄 **Checkpoint & Visualization** - Theo dõi và hoàn tác thay đổi dễ dàng

---

## 2. Các tính năng AI chính

Void cung cấp 5 tính năng AI cốt lõi:

### 2.1. Autocomplete (Tự động hoàn thành code)
- Sử dụng công nghệ Fill-in-Middle (FIM) để đề xuất code trong thời gian thực
- Hỗ trợ 3 kiểu hoàn thành:
  - **Single-line fill-middle**: Hoàn thành trong cùng dòng
  - **Single-line redo-suffix**: Cải thiện phần cuối dòng
  - **Multi-line start-on-next-line**: Tiếp tục sang dòng mới
- Cache thông minh (LRU cache, tối đa 20 items/tài liệu)
- Debounce 500ms để tối ưu hiệu suất
- Tự động cân bằng dấu ngoặc và loại bỏ khoảng trắng thừa

### 2.2. Chat (Trò chuyện với AI)
Có 3 chế độ hoạt động với mức độ quyền hạn khác nhau:

#### **Normal Mode** (Chế độ thường)
- Chat cơ bản không có quyền truy cập công cụ
- Phù hợp cho hỏi đáp và tư vấn

#### **Gather Mode** (Chế độ thu thập)
- Quyền hạn giới hạn, chỉ đọc và tìm kiếm:
  - ✅ Đọc file
  - ✅ Liệt kê thư mục
  - ✅ Tìm kiếm trong code
  - ❌ Không sửa đổi file
  - ❌ Không chạy lệnh terminal
- Phù hợp để hiểu codebase

#### **Agent Mode** (Chế độ tự động)
- Quyền hạn đầy đủ, tự chủ hoàn toàn:
  - ✅ Đọc/ghi file hệ thống
  - ✅ Chạy lệnh terminal
  - ✅ Tạo/xóa file và thư mục
  - ✅ Tích hợp MCP (Model Context Protocol)
  - ✅ Persistent terminals (giữ server dev chạy liên tục)

### 2.3. Ctrl+K (Quick Edit - Chỉnh sửa nhanh)
- Chọn đoạn code → Mô tả thay đổi → AI tự động sửa
- Hiển thị diff trực quan (before/after)
- Nút approve/reject để kiểm soát thay đổi
- Sử dụng search/replace blocks để chính xác

### 2.4. Apply (Áp dụng thay đổi)
- Áp dụng code do AI tạo ra từ chat
- Tích hợp inline diff visualization
- Làm việc với file snapshots và checkpoints
- Theo dõi thay đổi để undo/redo

**Fast Apply vs Slow Apply:**
- **Fast Apply**: Sử dụng Search/Replace blocks, nhanh hơn, phù hợp với file lớn
- **Slow Apply**: Viết lại toàn bộ file

### 2.5. SCM (Source Control Management)
- Hỗ trợ quản lý Git tích hợp

---

## 3. Nhà cung cấp AI được hỗ trợ (13+ providers)

### Cloud Providers (Đám mây)
- **Anthropic** - Claude 3.5 Sonnet, Claude 3 Opus/Haiku, v.v.
- **OpenAI** - GPT-4o, GPT-4 Turbo, o1, o3, v.v.
- **Google Gemini** - Gemini 1.5 Pro, Flash, v.v.
- **DeepSeek** - DeepSeek Coder, Chat
- **Groq** - Llama, Mixtral (inference nhanh)
- **xAI** - Grok models
- **Mistral AI** - Mistral Large, Medium, Small
- **OpenRouter** - Tổng hợp nhiều mô hình
- **Google Vertex AI** - Gemini qua GCP
- **Microsoft Azure OpenAI** - GPT models qua Azure
- **AWS Bedrock** - Claude, Llama qua AWS

### Local/Self-hosted (Chạy local)
- **Ollama** - Tự động phát hiện mô hình local, hỗ trợ Llama, CodeLlama, Qwen, v.v.
- **vLLM** - Inference engine hiệu suất cao
- **LM Studio** - GUI để chạy mô hình local
- **OpenAI-Compatible** - Bất kỳ endpoint tương thích OpenAI API
- **LiteLLM** - Proxy đa mô hình

---

## 4. Công cụ tích hợp (Built-in Tools)

Void cung cấp 13 công cụ cho AI agent:

### Công cụ đọc/tìm kiếm (Context/Reading)
1. `read_file` - Đọc nội dung file (có thể chỉ định dòng cụ thể)
2. `ls_dir` - Liệt kê nội dung thư mục
3. `get_dir_tree` - Tạo cây thư mục
4. `search_pathnames_only` - Tìm kiếm theo tên file
5. `search_for_files` - Tìm kiếm nội dung file (hỗ trợ regex)
6. `search_in_file` - Tìm kiếm trong file cụ thể
7. `read_lint_errors` - Đọc lỗi linting

### Công cụ chỉnh sửa (Editing)
8. `create_file_or_folder` - Tạo file/thư mục mới
9. `delete_file_or_folder` - Xóa file/thư mục (đệ quy)
10. `edit_file` - Sửa file với search/replace blocks
11. `rewrite_file` - Viết lại toàn bộ file

### Công cụ terminal (Terminal)
12. `run_command` - Chạy lệnh terminal (timeout 60s)
13. `run_persistent_command` - Chạy lệnh nền
14. `open_persistent_terminal` - Mở terminal persistent (cho dev servers)
15. `kill_persistent_terminal` - Đóng terminal persistent

---

## 5. Kiến trúc kỹ thuật

### 5.1. Cấu trúc thư mục
Void là fork của VSCode, phần lớn code của Void nằm trong:
```
src/vs/workbench/contrib/void/
├── browser/          # Code chạy trên browser process (UI, React components)
├── common/          # Code dùng chung (models, utilities)
└── electron-main/   # Code chạy trên main process (LLM calls, node_modules)
```

### 5.2. Các service quan trọng

#### **LLMMessageService**
- Giao tiếp IPC giữa browser và main process
- Gửi request đến các nhà cung cấp AI
- Tránh CSP issues với local providers

#### **ChatThreadService**
- Quản lý lịch sử hội thoại
- Tạo checkpoints và file snapshots
- Hỗ trợ undo/redo

#### **EditCodeService**
- Xử lý code diffs
- Hiển thị inline diff
- Áp dụng thay đổi

**Thuật ngữ quan trọng:**
- **DiffZone**: Vùng {startLine, endLine} hiển thị red/green diffs
- **DiffArea**: Tổng quát hóa để theo dõi line numbers

#### **ToolsService**
- Validate và execute tool calls
- Quản lý file/terminal operations
- Hệ thống approval cho các thao tác nhạy cảm

#### **VoidSettingsService**
- Lưu trữ cấu hình providers
- Quản lý API keys
- Chọn model cho từng feature

#### **ConvertToLLMMessageService**
- Format messages cho các LLM API khác nhau
- Xử lý OpenAI, Anthropic, Gemini formats
- Chuyển đổi tool calls

### 5.3. VSCode Terminology

- **Editor**: Nơi gõ code (nhiều tabs = 1 editor)
- **Model** (ITextModel): Biểu diễn nội dung file, shared giữa editors
- **URI**: Đường dẫn file như `/Users/.../file.txt`
- **Workbench**: Container chứa editors, terminal, file tree
- **Service**: Singleton class, register với `registerSingleton`
- **Action/Command**: Hàm có thể gọi từ Command Palette (Cmd+Shift+P)

### 5.4. Pipeline xử lý LLM Message

```
User sends message in sidebar
    ↓
Chat Thread Service (browser)
    ↓
LLM Message Service (IPC channel)
    ↓
LLM Message Service (main process)
    ↓
Convert to LLM Message format
    ↓
SDK calls (Anthropic, OpenAI, etc.)
    ↓
Stream response back to browser
    ↓
Display in UI + Execute tools
```

---

## 6. Hướng dẫn cài đặt & sử dụng

### 6.1. Yêu cầu hệ thống

#### **macOS**
- Python (thường có sẵn)
- XCode (thường có sẵn)

#### **Windows**
1. Cài đặt [Visual Studio 2022 Community](https://visualstudio.microsoft.com/downloads/) hoặc VS Build Tools
2. Chọn workloads:
   - `Desktop development with C++`
   - `Node.js build tools`
3. Chọn individual components:
   - `MSVC v143 - VS 2022 C++ x64/x86 Spectre-mitigated libs (Latest)`
   - `C++ ATL for latest build tools with Spectre Mitigations`
   - `C++ MFC for latest build tools with Spectre Mitigations`

#### **Linux**
```bash
# Ubuntu/Debian
sudo apt-get install build-essential g++ libx11-dev libxkbfile-dev libsecret-1-dev libkrb5-dev python-is-python3

# Fedora/Red Hat
sudo dnf install @development-tools gcc gcc-c++ make libsecret-devel krb5-devel libX11-devel libxkbfile-devel

# openSUSE
sudo zypper install patterns-devel-C-C++-devel_C_C++ krb5-devel libsecret-devel libxkbfile-devel libX11-devel
```

#### **Chung cho tất cả**
- Node.js version `20.18.2` (xem file `.nvmrc`)
- Khuyến nghị dùng [nvm](https://github.com/nvm-sh/nvm):
```bash
nvm install
nvm use
```

### 6.2. Cài đặt từ source (Developer Mode)

```bash
# 1. Clone repository
git clone https://github.com/voideditor/void
cd void

# 2. Install dependencies
npm install

# 3. Build React components (nếu cần)
npm run buildreact

# 4. Khởi động Developer Mode
# Cách 1: Từ VSCode/Void
# - Windows: Ctrl+Shift+B
# - macOS: Cmd+Shift+B
# - Linux: Ctrl+Shift+B

# Cách 2: Từ terminal
npm run watch

# Chờ đến khi build xong (thấy "Finished compilation with 0 errors")

# 5. Mở Void Developer Window
# Windows
./scripts/code.bat

# macOS/Linux
./scripts/code.sh

# Có thể thêm flags để tách riêng user data:
./scripts/code.sh --user-data-dir ./.tmp/user-data --extensions-dir ./.tmp/extensions
```

### 6.3. Reload thay đổi

Sau khi sửa code, cần reload Void để thấy thay đổi:
- **Windows/Linux:** `Ctrl+R`
- **macOS:** `Cmd+R`
- Hoặc: `Ctrl+Shift+P` → "Reload Window"

### 6.4. Kill build scripts

- Để dừng script: `Ctrl+D` trong terminal
- **KHÔNG dùng** `Ctrl+C` (script vẫn chạy nền)

### 6.5. Build executable local (không khuyến nghị)

```bash
# macOS Apple Silicon
npm run gulp vscode-darwin-arm64

# macOS Intel
npm run gulp vscode-darwin-x64

# Windows
npm run gulp vscode-win32-x64

# Linux
npm run gulp vscode-linux-x64
```

Output sẽ ở ngoài thư mục `void/`:
```
workspace/
├── void/                    # Source code
└── VSCode-darwin-arm64/     # Executable được build
```

### 6.6. Scripts NPM hữu ích

```bash
# Build React components
npm run buildreact

# Watch React changes
npm run watchreact

# Run tests
npm test
npm run test-browser
npm run test-node

# Compile
npm run compile

# Watch client code
npm run watch-client

# Watch extensions
npm run watch-extensions

# Lint
npm run eslint
npm run stylelint
```

---

## 7. Hướng dẫn sử dụng

### 7.1. Cấu hình AI Provider

1. Mở Void
2. Click vào biểu tượng Void trên sidebar (hoặc `Cmd+L` / `Ctrl+L`)
3. Vào Settings (⚙️)
4. Chọn provider:
   - **Anthropic:** Nhập API key từ https://console.anthropic.com
   - **OpenAI:** Nhập API key từ https://platform.openai.com
   - **Google Gemini:** Nhập API key từ https://aistudio.google.com
   - **Ollama:** Chỉ cần chạy Ollama local (auto-detect)
   - v.v.
5. Chọn model cho từng tính năng (Chat, Autocomplete, Ctrl+K)

### 7.2. Sử dụng Chat

#### Chat cơ bản
1. Mở sidebar Void (`Cmd+L` / `Ctrl+L`)
2. Chọn chế độ (Normal/Gather/Agent)
3. Gõ câu hỏi hoặc yêu cầu
4. AI sẽ trả lời hoặc thực hiện hành động

#### Thêm file vào context
- **Cách 1:** Kéo thả file vào chat
- **Cách 2:** Chọn code → `Cmd+L` (Selection Helper)
- **Cách 3:** Mention file với `@filename`

### 7.3. Sử dụng Autocomplete

1. Bật autocomplete trong settings
2. Chọn model hỗ trợ FIM (Fill-in-Middle):
   - DeepSeek Coder
   - CodeLlama
   - Qwen Coder
   - v.v.
3. Gõ code như bình thường
4. Suggestions xuất hiện tự động sau 500ms
5. Nhấn `Tab` để chấp nhận

### 7.4. Sử dụng Ctrl+K (Quick Edit)

1. Chọn đoạn code cần sửa
2. Nhấn `Cmd+K` (macOS) hoặc `Ctrl+K` (Windows/Linux)
3. Mô tả thay đổi muốn thực hiện
4. AI tạo diff, hiển thị red/green
5. Click ✓ để accept hoặc ✗ để reject

### 7.5. Sử dụng Agent Mode

1. Chuyển sang Agent Mode trong chat
2. Yêu cầu AI thực hiện task phức tạp:
   - "Implement authentication system"
   - "Fix all TypeScript errors"
   - "Add tests for user service"
3. AI sẽ:
   - Đọc/phân tích code
   - Tạo/sửa file
   - Chạy tests
   - Báo cáo kết quả
4. Approve các thay đổi khi được yêu cầu

### 7.6. Checkpoint & Undo

- Void tự động tạo checkpoint trước mỗi thay đổi
- Undo: `Cmd+Z` / `Ctrl+Z`
- Xem history trong Chat Thread

---

## 8. Tính năng độc đáo

### 8.1. Checkpoint System
- Tự động snapshot trước user messages và LLM edits
- Cho phép undo/redo an toàn
- Lưu trữ file snapshots đầy đủ

### 8.2. Selection Helper
- Chọn code với `Cmd+L` / `Ctrl+L`
- Thêm vào chat context nhanh chóng
- Hỗ trợ multiple selections

### 8.3. Inline Diffs
- Hiển thị thay đổi trực quan (red/green)
- Before/after comparison
- Accept/reject từng phần

### 8.4. Persistent Terminals
- Giữ dev servers chạy liên tục
- Không bị kill sau mỗi tool call
- Hỗ trợ `npm run dev`, `python manage.py runserver`, v.v.

### 8.5. Context-aware Completion
- Autocomplete biết về recent edits
- Tôn trọng user modifications
- Smart caching

### 8.6. Multi-Model Support
- Mỗi feature có thể dùng model khác nhau:
  - Chat: Claude 3.5 Sonnet (reasoning)
  - Autocomplete: DeepSeek Coder (nhanh, rẻ)
  - Ctrl+K: GPT-4o (balanced)

### 8.7. MCP (Model Context Protocol)
- Tích hợp custom tools qua MCP servers
- Cấu hình trong `mcp.json`
- Mở rộng khả năng của agent

---

## 9. Model Capabilities

Void quản lý capabilities cho từng model:

- **Context Window**: Giới hạn input tokens
- **Output Reservation**: Không gian dành cho response
- **System Message Format**: Cách gửi system instructions
- **Tool Format**: OpenAI vs Anthropic vs Gemini styles
- **FIM Support**: Hỗ trợ autocomplete
- **Reasoning**: Extended reasoning (o1, o3)
- **Cost Tracking**: Giá input/output tokens
- **Download Capability**: Có thể chạy local không

File: `src/vs/workbench/contrib/void/common/modelCapabilities.ts`

⚠️ **Quan trọng**: File này cần update khi có mô hình mới!

---

## 10. Đóng góp (Contributing)

### 10.1. Cách đóng góp

1. 💫 Hoàn thành items trên [Project Board](https://github.com/orgs/voideditor/projects/2)
2. 💡 Đề xuất trong [Discord](https://discord.gg/RSNjgaugJs)
3. 🪴 Tạo [Issues](https://github.com/voideditor/void/issues)

### 10.2. Pull Request Guidelines

- Submit PR sau khi hoàn thành thay đổi
- Không cần tạo Issue trừ khi feature lớn
- **Không dùng AI để viết PR** 🙂

### 10.3. Code Organization

- Phần lớn code Void: `src/vs/workbench/contrib/void/`
- Services: Singleton classes
- Actions/Commands: Hàm có thể gọi từ Command Palette
- React components: `src/vs/workbench/contrib/void/browser/react/`

### 10.4. Build từ terminal

```bash
npm run watch

# Chờ đến khi thấy:
# [watch-extensions] Finished compilation extensions with 0 errors
# [watch-client] Finished compilation with 0 errors
```

---

## 11. Troubleshooting (Xử lý lỗi)

### Lỗi thường gặp

**1. TypeError: Failed to fetch dynamically imported module**
- ✅ Đảm bảo tất cả imports kết thúc bằng `.js`

**2. React build errors**
```bash
NODE_OPTIONS="--max-old-space-size=8192" npm run buildreact
```

**3. Missing styles**
- ✅ Đợi vài giây và reload (`Cmd+R`)

**4. Node version không đúng**
```bash
nvm install
nvm use
```

**5. Path có spaces**
- ✅ Đảm bảo đường dẫn đến Void không có khoảng trắng

**6. libtool error (macOS)**
- ✅ Cần GNU libtool thay vì BSD libtool

**7. SUID sandbox error**
```bash
sudo chown root:root .build/electron/chrome-sandbox
sudo chmod 4755 .build/electron/chrome-sandbox
./scripts/code.sh
```

---

## 12. Build & Distribution

### 12.1. Development Build
- Dùng Developer Mode (khuyến nghị)
- Nhanh, không cần build full executable

### 12.2. Production Build
- Void team sử dụng [void-builder](https://github.com/voideditor/void-builder)
- Fork của VSCodium build pipeline
- GitHub Actions tự động build
- Tạo installers cho Windows/macOS/Linux

### 12.3. Auto-update
- Tích hợp trong production builds
- Xem `void-builder` repo để biết thêm

---

## 13. Tài nguyên & Liên kết

### Void Resources
- 📖 [Void Codebase Guide](https://github.com/voideditor/void/blob/main/VOID_CODEBASE_GUIDE.md)
- 🤝 [How to Contribute](https://github.com/voideditor/void/blob/main/HOW_TO_CONTRIBUTE.md)
- 🚙 [Project Board](https://github.com/orgs/voideditor/projects/2)
- 🏗️ [Void Builder Repo](https://github.com/voideditor/void-builder)

### VSCode Resources
- 📚 [VSCode UI Guide](https://code.visualstudio.com/docs/getstarted/userinterface)
- 🎨 [UX Guidelines](https://code.visualstudio.com/api/ux-guidelines/overview)
- 🏛️ [Source Code Organization](https://github.com/microsoft/vscode/wiki/Source-Code-Organization)
- 🎨 [Built-in Styles](https://code.visualstudio.com/api/references/theme-color)
- 📝 [All VSCode Commands](https://code.visualstudio.com/api/references/commands)

### Community
- 💬 Discord: https://discord.gg/RSNjgaugJs
- 📧 Email: hello@voideditor.com
- 🐛 Issues: https://github.com/voideditor/void/issues

---

## 14. Kết luận

**Void** là một IDE mã nguồn mở mạnh mẽ, mang lại:

✅ **Tự do & Minh bạch** - Mã nguồn mở hoàn toàn, có thể tùy chỉnh
✅ **Bảo mật** - Không lưu trữ dữ liệu, gửi trực tiếp đến provider
✅ **Linh hoạt** - Hỗ trợ 13+ AI providers, cả cloud và local
✅ **Mạnh mẽ** - Agent mode với full tool access
✅ **An toàn** - Checkpoint system, inline diffs, approval flow
✅ **Mở rộng** - MCP integration, custom tools

Void phù hợp cho:
- 👨‍💻 Developers muốn kiểm soát hoàn toàn công cụ AI
- 🔒 Teams cần bảo mật và privacy cao
- 🏢 Companies muốn self-host AI coding assistant
- 🎓 Learners muốn hiểu cách AI coding tools hoạt động
- 🚀 Contributors muốn đóng góp vào open-source

**Lưu ý:** Project hiện tạm dừng development IDE để thử nghiệm các ý tưởng AI coding mới. Theo dõi Discord để cập nhật.

---

*Tài liệu này được tạo bởi Claude Code vào ngày 17/11/2025*
