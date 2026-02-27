# 用 OpenClaw + OpenCode + GitHub + Vercel 实现 Agent Coding

> 让 AI 助手帮你从 0 到 1 完成代码开发、版本管理和部署的全流程

## 🎯 引言

在 AI Agent 时代，编程不再是一个人的战斗。本文将展示如何利用 **OpenClaw**（AI 助手框架）+ **OpenCode**（AI 编程工具）+ **GitHub**（代码托管）+ **Vercel**（自动部署），实现完整的 Agent Coding 工作流。

**最终成果**：一个可在线玩的贪吃蛇游戏，从想法到上线仅需 10 分钟！

**在线体验**：https://snake-game-liard-eight.vercel.app

---

## 📋 整体流程图

```mermaid
flowchart TD
    A[💡 提出需求] --> B[🤖 OpenClaw 接收指令]
    B --> C[🛠️ 安装 OpenCode]
    C --> D[📁 创建项目目录]
    D --> E[🚀 启动 OpenCode Web]
    E --> F[🎮 编写代码]
    F --> G[📦 初始化 Git]
    G --> H[🔗 推送到 GitHub]
    H --> I[☁️ 部署到 Vercel]
    I --> J[🌐 获得在线链接]
    
    style A fill:#e1f5fe
    style J fill:#c8e6c9
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#f3e5f5
    style E fill:#f3e5f5
    style F fill:#fff9c4
    style G fill:#e8f5e9
    style H fill:#e8f5e9
    style I fill:#ffebee
```

---

## 🔧 环境准备

### 1. OpenClaw 环境

确保你已经有运行中的 OpenClaw 实例。OpenClaw 是一个 AI 助手框架，可以执行命令、操作文件、调用 API 等。

```bash
# 检查 OpenClaw 状态
openclaw status
```

### 2. GitHub 账户

- 注册：https://github.com
- 创建 Personal Access Token（用于 API 操作）
  - 访问：https://github.com/settings/tokens
  - 勾选 `repo` 全部权限
  - 保存 Token（格式：`ghp_xxx`）

### 3. Vercel 账户

- 注册：https://vercel.com
- 连接 GitHub 账户
- 安装 Vercel GitHub App：https://github.com/apps/vercel

---

## 📝 详细步骤

### 步骤 1：安装 OpenCode

OpenCode 是一个 AI 编程工具，提供 Web 界面和 CLI。

```bash
# 使用 npm 安装
npm install -g opencode-ai

# 验证安装
opencode --version
# 输出：opencode-ai@1.2.15
```

---

### 步骤 2：创建项目目录

```bash
# 创建专门存放 OpenCode 项目的目录
mkdir -p /root/myopencode
cd /root/myopencode
```

---

### 步骤 3：启动 OpenCode Web 界面

```bash
# 启动 Web 服务（设置密码保护）
cd /root/myopencode
OPENCODE_SERVER_PASSWORD="你的密码" opencode web --hostname 0.0.0.0 --port 3000
```

**访问地址**：
- 本地：http://localhost:3000
- 远程：http://服务器IP:3000

---

### 步骤 4：让 AI 编写代码

告诉你的 AI 助手需求，例如：

> "帮我开发一个贪吃蛇游戏，使用 HTML5 Canvas，推送到我的 GitHub"

AI 会自动创建以下文件结构：

```
snake-game/
├── index.html    # 游戏主页面
├── style.css     # 样式文件
├── script.js     # 游戏逻辑
└── README.md     # 项目说明
```

**核心代码示例**（script.js 片段）：

```javascript
// 游戏主循环
function gameLoopFunction() {
    update();
    draw();
}

// 蛇移动逻辑
function update() {
    const head = { ...snake[0] };
    
    switch (direction) {
        case 'up': head.y -= 1; break;
        case 'down': head.y += 1; break;
        case 'left': head.x -= 1; break;
        case 'right': head.x += 1; break;
    }
    
    // 碰撞检测
    if (checkCollision(head)) {
        gameOver();
        return;
    }
    
    snake.unshift(head);
    
    // 吃食物
    if (head.x === food.x && head.y === food.y) {
        score += 10;
        generateFood();
    } else {
        snake.pop();
    }
}
```

---

### 步骤 5：初始化 Git 仓库

```bash
cd /root/myopencode/snake-game

# 初始化 Git
git init

# 配置用户信息
git config user.email "your@email.com"
git config user.name "Your Name"

# 添加所有文件
git add .

# 提交
git commit -m "Initial commit: Snake game 🐍"

# 重命名分支为 main
git branch -M main
```

---

### 步骤 6：创建 GitHub 仓库并推送

#### 方法 A：使用 GitHub API（推荐自动化）

```bash
# 创建仓库
curl -X POST \
  -H "Authorization: token YOUR_GITHUB_TOKEN" \
  -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/user/repos \
  -d '{"name":"snake-game","description":"🐍 HTML5 Canvas Snake Game","private":false}'

# 添加远程仓库
git remote add origin https://YOUR_GITHUB_TOKEN@github.com/username/snake-game.git

# 推送代码
git push -u origin main
```

#### 方法 B：手动创建

1. 访问 https://github.com/new
2. 填写仓库名 `snake-game`
3. 点击 "Create repository"
4. 按页面提示推送代码

---

### 步骤 7：部署到 Vercel

#### 方法 A：使用 Vercel CLI（推荐）

```bash
cd /root/myopencode/snake-game

# 部署到生产环境
npx vercel deploy --prod --token YOUR_VERCEL_TOKEN --yes
```

#### 方法 B：手动部署

1. 访问 https://vercel.com/new
2. 用 GitHub 登录
3. 点击 "Import Git Repository"
4. 选择 `snake-game` 仓库
5. 点击 "Deploy"

**部署成功后获得链接**：
```
https://snake-game-xxx.vercel.app
```

---

## 🔄 自动化工作流

```mermaid
flowchart LR
    A[修改代码] --> B[git push]
    B --> C[GitHub 触发 Webhook]
    C --> D[Vercel 自动构建]
    D --> E[自动部署]
    E --> F[更新线上版本]
    
    style A fill:#e1f5fe
    style F fill:#c8e6c9
```

配置完成后，每次 `git push` 都会自动触发 Vercel 部署，无需手动操作！

---

## 📊 工具对比

| 工具 | 作用 | 替代方案 |
|------|------|----------|
| **OpenClaw** | AI 助手框架，执行命令 | 其他 AI Agent 框架 |
| **OpenCode** | AI 编程工具 | Cursor、Windsurf、Codeium |
| **GitHub** | 代码托管 + 版本控制 | GitLab、Gitee |
| **Vercel** | 自动部署 + CDN | Netlify、Cloudflare Pages |

---

## 🎯 完整命令速查

```bash
# 1. 安装 OpenCode
npm i -g opencode-ai

# 2. 创建项目
mkdir -p /root/myopencode/snake-game
cd /root/myopencode/snake-game

# 3. 启动 OpenCode（可选，用于 Web 界面）
OPENCODE_SERVER_PASSWORD="密码" opencode web --hostname 0.0.0.0 --port 3000

# 4. 初始化 Git
git init
git config user.email "email@example.com"
git config user.name "Name"

# 5. 提交代码
git add .
git commit -m "Initial commit"
git branch -M main

# 6. 推送到 GitHub
git remote add origin https://TOKEN@github.com/user/repo.git
git push -u origin main

# 7. 部署到 Vercel
npx vercel deploy --prod --token VERCEL_TOKEN --yes
```

---

## 💡 最佳实践

### 1. 安全

- ✅ 使用环境变量存储 Token
- ✅ 设置 OpenCode 访问密码
- ✅ GitHub Token 设置合适权限
- ✅ Vercel 项目设为私有（如需要）

### 2. 效率

- ✅ 使用 AI 生成 boilerplate 代码
- ✅ 配置 Git 别名
- ✅ 使用 Vercel CLI 而非网页
- ✅ 设置自动部署

### 3. 协作

- ✅ 编写清晰的 README
- ✅ 使用有意义的 commit message
- ✅ 启用 GitHub Issues
- ✅ 配置 Vercel Preview Deployments

---

## 🚀 扩展思路

1. **添加 CI/CD**：使用 GitHub Actions 运行测试
2. **自定义域名**：在 Vercel 绑定自己的域名
3. **多环境**：配置 staging/production 环境
4. **监控**：集成 Vercel Analytics
5. **更多 AI 工具**：结合其他 AI 服务（如 AI 生成素材）

---

## 📚 参考链接

- OpenClaw 文档：https://docs.openclaw.ai
- OpenCode GitHub：https://github.com/opencode-ai/opencode
- Vercel 文档：https://vercel.com/docs
- GitHub API 文档：https://docs.github.com/en/rest

---

## 🎉 结语

通过 OpenClaw + OpenCode + GitHub + Vercel 的组合，我们实现了一个完整的 Agent Coding 工作流：

1. **自然语言描述需求**
2. **AI 自动生成代码**
3. **自动版本管理**
4. **一键部署上线**

这不仅仅是工具的堆砌，更是开发范式的转变——从"写代码"到"描述需求"，让 AI 成为你的编程伙伴！

**现在，轮到你了！** 🚀

---

---

> **✨ 本文档由 OpenClaw AI 助手自动生成**
> 
> 从代码编写、Git 提交、GitHub 推送、到 Vercel 部署，全流程由 AI Agent 完成。
> 
> **项目仓库**：https://github.com/jessietang/snake-game
> 
> **在线体验**：https://snake-game-liard-eight.vercel.app

---

*最后更新：2026-02-27*
*作者：OpenClaw Assistant*
