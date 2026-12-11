<p align="center">
  <a href="https://picorca.com/">
    <img src="https://github.com/user-attachments/assets/7bcf4baa-e2eb-4854-87c4-680b5eb02137" alt="Picorca" width="400" />
  </a>
</p>

<p align="center">
  <a href="../README.md" lang="en">English</a> ·
  <strong><a href="README.zh.md" lang="zh">简体中文</a></strong> ·
  <a href="README.zh-TW.md" lang="zh-TW">繁體中文</a> ·
  <a href="README.fr.md" lang="fr">Français</a> ·
  <a href="README.ja.md" lang="ja">日本語</a> ·
  <a href="README.de.md" lang="de">Deutsch</a>
</p>

<p align="center">
  <strong>保护隐私的点对点工作空间，专为图像素材管理与创意协作而设计。</strong>
</p>

<p align="center">
  <a href="https://picorca.com/">官网</a> ·
  <a href="https://github.com/POrcaTeam/Picorca/releases">下载</a> ·
  <a href="https://github.com/POrcaTeam/Picorca/discussions">社区</a> ·
  <a href="https://picorca.com/feedback-form">反馈</a>
</p>

---

## 概览

Picorca 是一款用于整理、共享图像素材并开展协作的桌面应用，无需将中心化云服务作为项目数据的权威来源。项目保存在你的设备上；当你选择协作时，Picorca 通过点对点网络连接获得授权的参与者，同步共享项目中的内容。

它面向设计师、创意团队及 AI 辅助工作流，让图像素材库既方便浏览，又始终由团队掌控。创建项目、导入素材、用文件夹和标签整理内容，然后将项目分享给需要访问的人。

Picorca 由 POrca Team 开发。感谢 [Iroh](https://github.com/n0-computer/iroh) 团队，他们的网络技术帮助我们实现点对点协作的愿景。

## 为什么选择 Picorca

| | 带来的价值 |
| --- | --- |
| **本地优先，掌握数据** | 项目和素材保存在本地，由你决定作品的存储位置。 |
| **点对点协作** | 直接与获得授权的协作者共享项目，无需将素材库迁入中心化存储库。 |
| **专为视觉创作设计** | 在一个桌面工作空间中浏览、搜索、标记、预览、编辑和导出图像素材。 |
| **支持 AI 工作流** | AI 客户端可通过本地 MCP 服务器操作当前项目。 |

## 功能

### 整理不断增长的素材库

- 导入图像素材，并保留清晰的文件夹结构。
- 通过文件夹、标签、元数据、预览和搜索，快速找到所需素材。
- 在应用中查看图像信息和 AI 相关元数据。
- 需要在其他地方使用时，将选中的素材导出到磁盘。

### 协作时依然掌握控制权

- 根据工作流创建个人项目或共享项目。
- 通过分享凭证邀请协作者，实时同步项目内容。
- 支持节点间直接连接，复杂网络环境下可借助中继服务。
- 妥善保管访问凭证：持有分享凭证的人可能可以加入对应项目。

### 衔接你的创意工具链

- 在专用的桌面环境中编辑和管理素材。
- 使用内置的多语言翻译功能处理文本和图像内容。
- 通过图像语义搜索探索视觉相似的素材。
- 设置素材输出和压缩偏好，更好地管理本地存储空间。

## 用 MCP 支持 AI 辅助素材工作流

Picorca 内置 [模型上下文协议（MCP）](https://modelcontextprotocol.io/) 服务器，让 Codex 等本地 AI 客户端能够操作 Picorca 当前打开的项目。这样，生成的素材可以与其他作品一起存入有序的素材库，无需散落在下载目录和临时文件夹中。

启用 MCP 后，AI 客户端可以：

- 查看当前项目、文件夹、标签、支持的素材类型和素材元数据。
- 搜索图像素材，包括在支持的情况下进行基于向量的相似度搜索。
- 将单个或多个生成的素材导入当前项目。
- 创建文件夹、添加标签和移动素材，保持素材库井然有序。
- 读取素材预览和元数据，用于后续创意工作流。

### 连接 MCP 客户端

1. 在 Picorca 中打开项目。
2. 前往 **设置 → MCP 服务**（Settings → MCP Service），打开 **启用 MCP**（Enable MCP）。
3. 将生成的 **MCP 配置**（MCP Config）复制到 MCP 客户端的配置中。
4. 客户端使用项目期间，请保持 Picorca 运行。

Picorca 的 MCP 服务仅在本机 `127.0.0.1` 上提供，并要求使用生成的 Bearer 令牌。请像保护密码一样保护该令牌；如果发生泄露，请在设置中刷新。你也可以启用 **只读模式**（Read-only Mode），允许客户端查看素材，同时禁止导入、标记和移动操作。

Picorca 显示的配置结构如下；请使用应用实际提供的 URL 和令牌：

```json
{
  "mcpServers": {
    "picorca": {
      "url": "http://127.0.0.1:<port>/mcp",
      "headers": {
        "Authorization": "Bearer <your-token>"
      }
    }
  }
}
```

## 快速开始

1. 从 [GitHub Releases](https://github.com/POrcaTeam/Picorca/releases) 下载并安装最新版本。
2. 启动 Picorca，创建新项目或打开已有项目。
3. 将文件或文件夹拖入项目以导入素材。
4. 使用文件夹和标签整理素材，准备协作时再分享项目。

产品更新和使用指南请访问 [picorca.com](https://picorca.com/)。

## 平台支持

| 平台 | 状态 |
| --- | --- |
| **macOS 13（Ventura）或更新版本** | 现已支持 Intel（x86_64）和 Apple Silicon（ARM64）Mac。 |
| **Windows** | 计划在未来版本中支持。 |
| **Linux** | 目前不支持。 |

Windows 版本的相关信息将通过 [GitHub Releases](https://github.com/POrcaTeam/Picorca/releases) 和 [Picorca 官网](https://picorca.com/) 发布，目前尚未公布发布日期。

## 社区与反馈

- 需要帮助或想分享想法？欢迎在 [GitHub Discussions](https://github.com/POrcaTeam/Picorca/discussions/new?category=help) 发起讨论。
- 发现问题？请提交描述清晰的 Issue，并附上复现步骤。
- 有产品建议？请通过[反馈表单](https://picorca.com/feedback-form) 告诉我们。
- 在 [Crowdin](https://crowdin.com/project/picorca) 上帮助改进翻译。

## 路线图

我们将持续改进点对点协作、素材整理、AI 辅助工作流和多语言支持。Windows 支持已列入计划，具体时间和范围将在确定后公布。

## 安全说明

Picorca 提供本地优先和点对点能力，共享内容的安全也取决于你的访问权限管理方式。分享凭证和 MCP 令牌可以授予项目资源的访问权限，请仅通过可信渠道发送，并在需要时更换 MCP 令牌。
