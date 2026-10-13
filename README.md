<div align="center">

# n8n × Gemini：AI 公众号图文批量生产工作流

**输入一个主题，自动生成多篇公众号文案、封面图，并完成本地归档与数据入库。**

[![n8n](https://img.shields.io/badge/n8n-%3E%3D%201.114.3-EA4B71?logo=n8n&logoColor=white)](https://n8n.io/)
[![Google Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Workflow](https://img.shields.io/badge/Workflow-Ready%20to%20Import-22C55E)](./自搭n8n批量生成图文并分发社交平台/n8n自动生成公众号图文工作流.json)
[![Language](https://img.shields.io/badge/README-简体中文-64748B)](#)

[下载工作流](./自搭n8n批量生成图文并分发社交平台/n8n自动生成公众号图文工作流.json) · [查看完整教程](./自搭n8n批量生成图文并分发社交平台/批量生产工作流搭建教程.pdf) · [快速开始](#快速开始)

</div>

## 项目简介

这是一个面向公众号内容创作的 n8n AI 自动化工作流。你只需要在聊天窗口输入一个主题，例如「孤独与成长」或「秋天的第一杯奶茶」，工作流就会批量生成不同版本的标题、正文与封面提示词，再调用 Gemini 生成封面图，最后将图片保存到本地，并把生成记录写入 n8n Data Table。

适合内容创作者、自媒体运营和希望学习 n8n AI 工作流编排的同学。工作流 JSON 可直接导入，也可以作为二次开发模板，继续接入微信公众号、WordPress、Notion 或其他内容平台。

> [!IMPORTANT]
> 当前模板完成的是「内容生成 + 封面生成 + 本地保存 + Data Table 归档」。仓库名称中的“分发社交平台”是后续扩展方向，模板目前不包含自动发布到微信公众号或其他平台的节点。

## 工作流效果

![n8n AI 公众号图文批量生产工作流](./自搭n8n批量生成图文并分发社交平台/自建批量生产ai内容工作流截图.jpg)

## 核心能力

| 能力 | 说明 |
| --- | --- |
| 主题式输入 | 通过 n8n Chat Trigger 接收自然语言主题 |
| 批量生成 | 同一个主题可一次生成多篇不同版本，模板默认生成 2 篇 |
| AI 文案创作 | 自动生成公众号风格的标题与正文，并根据主题匹配内容风格 |
| 结构化输出 | 使用 Structured Output Parser 将结果约束为 `title`、`content`、`cover` |
| AI 封面生成 | 将封面提示词交给 Gemini 图像模型，生成对应封面图 |
| 文件自动归档 | 按「标题 + 时间戳 + 随机数」命名图片并写入本地目录 |
| 数据留存 | 将主题、标题、正文、封面提示词和图片路径写入 Data Table |

## 工作原理

```mermaid
flowchart LR
    A["输入主题"] --> B["设置生成数量"]
    B --> C["Python 拆分批次"]
    C --> D["AI Agent 生成文案"]
    D --> E["Structured JSON"]
    D --> F["Gemini 生成封面"]
    E --> G["合并文案与图片"]
    F --> G
    G --> H["生成文件名与路径"]
    H --> I["保存封面到本地"]
    I --> J["写入 Data Table"]
```

工作流共包含 13 个节点，主链路如下：

1. `When chat message received` 接收主题。
2. `python生成的条数` 设置批量数量，`Code in Python` 将主题拆成多个任务。
3. `AI Agent` 调用 Gemini，生成标题、正文和封面提示词。
4. `Structured Output Parser` 校验并自动修复 JSON 输出。
5. `Generate an image` 根据封面提示词生成图片。
6. `Merge` 合并文案与图片，Python 节点生成唯一文件名和保存路径。
7. `Read/Write Files from Disk` 将封面写入本地目录。
8. `Insert row` 将完整生成记录写入 n8n Data Table。

## 快速开始

### 1. 准备环境

- n8n `1.114.3` 或更高版本（需要 Data Tables 功能）
- 可用的 Google Gemini API Key
- 推荐使用本地或自托管 n8n；工作流需要向本地文件系统写入封面图
- 一个 n8n Data Table

如果还没有 n8n，可参考 [n8n 官方安装文档](https://docs.n8n.io/hosting/installation/) 完成本地或服务器部署。

### 2. 导入工作流

1. 下载 [`n8n自动生成公众号图文工作流.json`](./自搭n8n批量生成图文并分发社交平台/n8n自动生成公众号图文工作流.json)。
2. 打开 n8n，进入 **Workflows**。
3. 选择右上角菜单中的 **Import from File**。
4. 选择下载的 JSON 文件并完成导入。

### 3. 配置 Gemini 凭证

在以下 3 个节点中选择或新建自己的 Google Gemini（PaLM）API 凭证：

- `Google Gemini Chat Model3`
- `Google Gemini Chat Model4`
- `Generate an image1`

模板中的图像节点预设为 `gemini-2.0-flash-exp-image-generation`。如果该模型在你的账号或当前 n8n 版本中不可用，请在节点中选择账号可用的 Gemini 图像生成模型。

> [!CAUTION]
> 不要把 API Key 写进工作流 JSON 或提交到 Git。n8n 导出的工作流只应保留凭证引用，真实密钥请保存在 n8n Credentials 中。

### 4. 创建并绑定 Data Table

创建一个 Data Table，至少包含以下字段：

| 字段名 | 类型 | 写入内容 |
| --- | --- | --- |
| `keyword` | String | 用户输入的主题 |
| `title` | String | AI 生成的标题 |
| `content` | String | AI 生成的正文 |
| `cover_prompt` | String | 封面图提示词 |
| `local_image` | String | 封面图本地路径 |

导入模板后，打开 `Insert row1` 节点，重新选择你自己创建的 Data Table，并检查字段映射。模板中还保留了 `cover`、`cover_url`、`draft_media_id` 字段，可用于后续接入图床或微信公众号草稿箱。

### 5. 配置图片保存目录

模板默认将图片保存到：

```text
/data/fengmian/
```

运行前请创建该目录，并确保 n8n 进程拥有写入权限。使用 Docker 时，需要将宿主机目录挂载到容器内的 `/data/fengmian`；也可以同时修改 `python命名路径` 节点中的 `file_path`，改为自己的目录。

### 6. 运行工作流

1. 打开工作流并点击 **Chat**。
2. 输入一个主题，例如：

   ```text
   孤独与成长
   ```

3. 等待工作流执行完成。
4. 在 Data Table 中查看生成的标题、正文和封面记录，并在保存目录中查看 PNG 图片。

## 自定义配置

### 修改每次生成数量

打开 `python生成的条数` 节点，将字段 `n` 从默认值 `2` 修改为需要的数量。数量越大，Gemini API 调用次数、执行时间与费用越高，建议先用 1-2 条测试。

### 修改写作风格

打开 `AI Agent2` 节点，修改 System Message。你可以调整：

- 目标平台与受众
- 文章长度与语言风格
- 标题规则
- 内容结构
- 封面画面、色彩和比例

请保留结构化输出要求，确保最终结果仍包含：

```json
{
  "title": "文章标题",
  "content": "文章正文",
  "cover": "封面图提示词"
}
```

### 接入内容平台

可以在 `Insert row1` 之后继续添加发布节点或 HTTP Request，例如：

- 微信公众号草稿箱
- WordPress
- Notion
- 飞书多维表格
- 小红书、微博等平台的合规开放接口

建议在自动发布前加入人工审核步骤，并遵守各平台的 API、内容与版权规则。

## 常见问题

<details>
<summary><strong>AI Agent 输出不是合法 JSON</strong></summary>

确认 `Structured Output Parser2` 已连接，并启用 **Auto-Fix Format**；同时检查 AI Agent 的 System Message 是否保留 JSON 输出约束。

</details>

<details>
<summary><strong>封面图没有生成</strong></summary>

检查 Gemini Credential、API 配额和图像模型是否可用；如果模板预设模型已不可用，请重新选择当前账号支持的图像模型。

</details>

<details>
<summary><strong>图片无法写入本地目录</strong></summary>

确认目录真实存在，且 n8n 进程拥有写入权限。Docker 部署还需要检查宿主机目录是否正确挂载到容器内路径。

</details>

<details>
<summary><strong>Data Table 无法插入数据</strong></summary>

导入工作流后必须重新选择当前 n8n 实例中的 Data Table。检查表字段名称与 README 中的字段表一致，再单独执行一次 `Insert row1` 节点验证映射。

</details>

<details>
<summary><strong>如何生成更多文章</strong></summary>

修改 `python生成的条数` 节点中的 `n`。批量生成会按数量增加模型调用，请关注 API 配额与成本。

</details>

## 项目结构

```text
.
├── README.md
└── 自搭n8n批量生成图文并分发社交平台/
    ├── n8n自动生成公众号图文工作流.json
    ├── 批量生产工作流搭建教程.pdf
    └── 自建批量生产ai内容工作流截图.jpg
```

## 使用说明

- 本项目用于工作流学习、测试和二次开发，请在生产环境使用前充分验证。
- AI 生成内容可能存在事实错误、重复表达或不适合发布的内容，建议始终保留人工审核。
- 使用 AI 生成图片和文案时，请遵守模型服务条款、平台规则以及适用的版权和合规要求。
- 工作流会调用第三方模型 API，可能产生费用；实际费用以服务商账单为准。

## 参考资料

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Workflow Templates](https://n8n.io/workflows/)
- [Google Gemini API Documentation](https://ai.google.dev/gemini-api/docs)
- [项目完整搭建教程（PDF）](./自搭n8n批量生成图文并分发社交平台/批量生产工作流搭建教程.pdf)

## Star History

如果这个工作流对你有帮助，欢迎点一个 Star。你的支持会让这个项目持续补充更多 AIGC 内容生产与分发工作流。
test
