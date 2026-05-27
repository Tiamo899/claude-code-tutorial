# 中国新电脑安装 Claude Code + DeepSeek + CC Switch 完整教程

---

## 第一步：安装 Node.js

Claude Code 需要 Node.js 18+。

1. 访问 https://nodejs.org/ 下载 LTS 版本（推荐 20.x 或 22.x）
2. 安装时勾选 **"Add to PATH"**
3. 验证安装：

```bash
node -v    # 应输出 v20.x.x 或 v22.x.x
npm -v     # 应输出 10.x.x
```

---

## 第二步：配置 npm 国内镜像

国内直接用 npm 官方源会很慢甚至超时，切换到淘宝镜像：

```bash
npm config set registry https://registry.npmmirror.com
```

验证：
```bash
npm config get registry
# 应输出 https://registry.npmmirror.com/
```

---

## 第三步：安装 Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

安装完成后验证：
```bash
claude --version
```

---

## 第四步：获取 DeepSeek API Key

1. 访问 https://platform.deepseek.com/
2. 注册/登录
3. 进入 **「API Keys」** 页面，创建一个 Key
4. **复制保存好**（Key 只显示一次）

---

## 第五步：安装 CC Switch（桌面配置管理工具）

CC Switch 是一个跨平台桌面应用，用于统一管理 Claude Code、Codex、Gemini CLI 等工具的 API 提供商配置。

- 官网：https://ccswitch.io
- GitHub：https://github.com/farion1231/cc-switch

### Windows 安装

1. 访问 https://github.com/farion1231/cc-switch/releases
2. 下载最新的 `CC-Switch-v{version}-Windows.msi` 安装包
   - 或下载 `CC-Switch-v{version}-Windows-Portable.zip` 便携版（免安装）
3. 运行 MSI 安装，或解压便携版直接使用

### macOS 安装

```bash
# 方式一：Homebrew（推荐）
brew install --cask cc-switch

# 方式二：手动下载 .dmg 文件
# 从 Releases 页面下载
```

### Linux 安装

```bash
# Arch Linux
paru -S cc-switch-bin

# Debian/Ubuntu：下载 .deb 包安装
# Fedora：下载 .rpm 包安装
# 通用：下载 .AppImage 文件
```

---

## 第六步：用 CC Switch 配置 DeepSeek

### 6.1 打开 CC Switch

启动 CC Switch 桌面应用。

### 6.2 添加 DeepSeek 提供商

1. 点击 **「Add Provider」**（添加提供商）
2. 在预设列表中选择 **DeepSeek**（如果有预设的话）
3. 或选择 **自定义配置（Custom）**，手动填写：
   - **名称**：`DeepSeek`
   - **Base URL**：`https://api.deepseek.com`
   - **API Key**：粘贴你的 DeepSeek API Key（`sk-xxx`）
4. 点击保存

### 6.3 激活配置

1. 在提供商列表中选择 **DeepSeek**
2. 点击 **「Enable」**（启用）
3. Claude Code 会自动热切换，**无需重启终端**

> CC Switch 内置了 **50+ 提供商预设**，包括 AWS Bedrock、各种国内中继服务等，
> 可以一键导入，不用手动填 URL 和 Key。

### 6.4 系统托盘快速切换

CC Switch 安装后会在系统托盘驻留，你可以：
- 右键点击托盘图标
- 直接从菜单中选择不同的提供商
- **即时生效**，无需打开主界面

---

## 第七步：CC Switch 进阶功能

### 7.1 管理 MCP 服务器

CC Switch 提供统一的 MCP 管理面板：
- 点击 **「MCP」** 按钮
- 通过模板或自定义配置添加 MCP 服务器
- 可按应用（Claude Code / Codex / Gemini CLI）独立开关

### 7.2 管理 Prompts（CLAUDE.md / AGENTS.md / GEMINI.md）

- 点击 **「Prompts」**
- 创建 Markdown 格式的 prompt 预设
- 激活后自动同步到对应的配置文件
- 支持回写保护（防止覆盖手动编辑）

### 7.3 管理 Skills

- 点击 **「Skills」**
- 从 GitHub 仓库或 ZIP 文件一键安装 Skills
- 支持自定义仓库管理
- 使用 symlink 或文件复制方式安装

### 7.4 用量统计

- 点击 **「Usage」** 查看用量仪表盘
- 追踪花费、请求数、token 用量
- 支持自定义模型定价

### 7.5 云同步

- 支持通过 Dropbox、OneDrive、iCloud 或 WebDAV 同步配置
- 多设备间共享提供商数据

### 7.6 添加更多提供商

你可以配置多个提供商，随时切换：
- **DeepSeek** — 国产大模型，便宜好用
- **OpenRouter** — 聚合多种模型
- **Kimi** — Moonshot 出品
- **各种中继服务** — CC Switch 内置了很多国内中继预设

---

## 第八步：首次启动 Claude Code

```bash
claude
```

首次启动会进行初始化。如果 CC Switch 已经配置好 DeepSeek，它会自动使用该配置。

启动后进入交互式 REPL 界面，可以直接输入问题。

---

## 第九步：设置全局 CLAUDE.md

全局 CLAUDE.md 放在 `~/.claude/CLAUDE.md`，对所有项目生效。

**Windows 路径：** `C:\Users\你的用户名\.claude\CLAUDE.md`

### 方式一：用 CC Switch 管理（推荐）

CC Switch 的 Prompts 功能可以管理 CLAUDE.md，支持 Markdown 编辑器和跨应用同步。

### 方式二：手动创建

```bash
mkdir -p ~/.claude
```

编辑 `~/.claude/CLAUDE.md`，写入你的个人偏好：

```markdown
# 全局规则

## 关于我
我是一名开发者，使用 [你的技术栈]。

## 沟通偏好
- 默认中文回复
- 代码注释用英文
- 结论先行，简洁为主

## 代码风格
- [你偏好的语言/框架]
- [命名规范偏好]

## 工作流
- 改完代码主动跑验证
- 大改动先出方案再动手
- 不要为了让代码跑起来注释掉报错

## 禁止事项
- 不要修改 .env 文件
- 不要执行 git push --force
- 不要在没有确认的情况下删除文件
```

每个项目也可以有自己的 `CLAUDE.md`（放在项目根目录），项目级会和全局合并，项目级优先级更高。

---

## 第十步：安装常用 Skills

### 方式一：用 CC Switch 安装（推荐）

CC Switch 的 Skills 面板支持从 GitHub 仓库一键安装，支持 symlink 方式，更新方便。

### 方式二：在 Claude Code REPL 中安装

```bash
/install-skill superpowers
```

### 常用 skills 说明

| Skill | 用途 |
|-------|------|
| `superpowers:brainstorming` | 创建功能前的需求探索 |
| `superpowers:test-driven-development` | TDD 工作流 |
| `superpowers:systematic-debugging` | 系统化调试 |
| `superpowers:writing-plans` | 编写实现计划 |
| `superpowers:verification-before-completion` | 完成前验证 |
| `superpowers:requesting-code-review` | 代码审查 |
| `document-skills:frontend-design` | 前端界面设计 |
| `document-skills:pdf` | PDF 文件处理 |
| `document-skills:xlsx` | Excel 文件处理 |
| `document-skills:docx` | Word 文档处理 |
| `document-skills:mcp-builder` | 构建 MCP 服务器 |

---

## 第十一步：配置 settings.json（可选）

CC Switch 会自动管理 settings.json 中的 API 配置。你只需配置权限相关的部分：

配置文件位置：`~/.claude/settings.json`

```json
{
  "permissions": {
    "allow": [
      "Bash(npm test)",
      "Bash(npm run build)",
      "Bash(git status)",
      "Bash(git diff)",
      "Bash(git log)"
    ],
    "deny": []
  }
}
```

> **注意：** 不要手动修改 `env` 部分，这部分由 CC Switch 管理。

---

## 常用操作速查

### CC Switch 常用操作

| 操作 | 说明 |
|------|------|
| 主界面 → Enable | 切换提供商 |
| 系统托盘 → 点击提供商名 | 快速切换（即时生效） |
| Add Provider | 添加新提供商 |
| MCP 按钮 | 管理 MCP 服务器 |
| Prompts 按钮 | 管理 CLAUDE.md 等 prompt 文件 |
| Skills 按钮 | 管理和安装 Skills |
| Usage 按钮 | 查看用量和花费 |

### Claude Code REPL 内常用命令

| 命令 | 说明 |
|------|------|
| `/help` | 查看帮助 |
| `/clear` | 清空当前对话 |
| `/config` | 查看/修改配置 |
| `/cost` | 查看当前会话费用 |
| `/compact` | 压缩对话上下文（节省 token） |
| `/model` | 切换模型 |
| `Esc` | 中断当前生成 |
| `Ctrl+C` | 退出 |

### 日常使用示例

```bash
# 让 Claude 读取并解释文件
claude "读取 src/main.py 并解释它的功能"

# 让 Claude 修改文件
claude "给 src/utils.py 添加一个日期格式化函数"

# 让 Claude 创建新项目
claude "创建一个 FastAPI 的 hello world 项目"

# 查看变更
claude "看看我改了什么"

# 提交代码
claude "帮我提交这些改动，写个合适的 commit message"

# 代码审查
claude "审查一下我的代码，指出问题"

# 运行测试并修复
claude "跑一下测试，失败的帮我修"

# 排查错误
claude "这个报错是什么原因：[粘贴错误信息]"
```

---

## 常见问题

### Q: npm install 超时？
确认已设置国内镜像：`npm config set registry https://registry.npmmirror.com`

### Q: CC Switch 切换提供商后 Claude 没生效？
- Claude Code 支持热切换，通常无需重启
- 如果没生效，重启终端试试
- 检查 CC Switch 中该提供商是否显示为「已启用」

### Q: DeepSeek API 连接失败？
- 在 CC Switch 中检查 API Key 是否正确
- 手动测试：`curl https://api.deepseek.com/v1/models -H "Authorization: Bearer sk-你的key"`
- 检查网络是否能访问 api.deepseek.com

### Q: Windows 路径问题？
Claude Code 在 Windows 上使用 Git Bash，路径用 `/c/Users/...` 格式。
确保安装了 Git for Windows：https://git-scm.com/download/win

### Q: 如何更新 Claude Code？
```bash
npm update -g @anthropic-ai/claude-code
```

### Q: 如何更新 CC Switch？
- CC Switch 内置自动更新功能
- 或手动从 GitHub Releases 下载最新版覆盖安装
- macOS：`brew upgrade --cask cc-switch`

### Q: CC Switch 的数据存在哪？
- 数据库：`~/.cc-switch/cc-switch.db`（SQLite）
- 本地设置：`~/.cc-switch/settings.json`
- 自动备份：`~/.cc-switch/backups/`（保留最近 10 份）
- Skills：`~/.cc-switch/skills/`

---

## 安装流程总结

```
1. 安装 Node.js（nodejs.org）
2. npm config set registry https://registry.npmmirror.com
3. npm install -g @anthropic-ai/claude-code
4. 下载安装 CC Switch（github.com/farion1231/cc-switch/releases）
5. 在 CC Switch 中添加 DeepSeek 提供商（填入 API Key）
6. 在 CC Switch 中启用 DeepSeek
7. 终端运行 claude 启动使用
8. 编辑 ~/.claude/CLAUDE.md 设置全局规则
9. 在 CC Switch 的 Skills 面板安装常用 skills
```
