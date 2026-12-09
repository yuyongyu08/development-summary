# MCP基础

### **MCP 协议介绍**：

* **定义**：MCP 全称 Model Context Protocol，即模型上下文协议，是 Anthropic 公司 2024 年 11 月 25 日发布的协议，能让大模型更好地使用各类工具。
* **作用**：借助 MCP，可让模型使用浏览器上网查询信息、操作 Unity 编写游戏、查询实时路况等。

### **MCP 组成部分：**

**（from** [modelcontextprotocol.io](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)**）**

* MCP 主机（Host）：协调和管理一个或多个 MCP 客户端的 AI 应用程序
* MCP 客户端（Client）：与 MCP 服务器保持连接，并从 MCP 服务器获取上下文供 MCP 主机使用的组件
* MCP 服务器（Server）：向 MCP 客户端提供上下文的程序

<details>

<summary>原文</summary>



* **MCP Host**: The AI application that coordinates and manages one or multiple MCP clients
* **MCP Client**: A component that maintains a connection to an MCP server and obtains context from an MCP server for the MCP host to use
* **MCP Server**: A program that provides context to MCP clients

</details>

#### **MCP Host** ：

* **概念**：MCP Host 本质上是支持 MCP 协议的软件，常见的有 Cloud Desktop、Cursor、Cline、Cherry Studio 等。
* **以 Cline 为例的安装配置**：Cline 是 Vscode 的插件，需先安装 Vscode，再搜索安装 Cline 插件。客户端支持不同 API 接入方和模型，对 MCP 支持最好的是 Claude 3.7，也可选择 Deepseek相关版本。可从 Deepseek 官网获取 API key，也可使用 Open Router（https://openrouter.ai/）。

#### **MCP Client** ：

* MCP Host 的一个模块，主要负责和 MCP server 通信

#### **MCP Server ：**

**概念**：

* **本质**：MCP Server 本质是符合 MCP 协议的程序，可本地通过 Node 或 Python 启动，使用中可能联网也可能不联网。
* **tool 概念**：tool 是 MCP Server 内置的功能模块，类似于编程语言里的函数，如处理天气的 MCP Server 可能包含 get forecast 和 get alerts 等 tool。

**安装方式**：

* **自动安装**：可让模型主导安装过程，但存在不确定性，部分 MCP Host 不支持。
* **手动配置**：在 Cline 中点击 “installed”，再点击 “Configure MCP Servers”，打开 json 文件，填入启动命令即可。介绍了配置文件各项参数含义，如 name、disabled、timeout、command、args、transportType 等。

**使用流程**：

* **注册**：配置好 MCP Server 并保存后，client 执行程序，程序等待 client 指令，client 询问 tool，MCP Server 回答，注册结束。
* **问题处理**：client 将用户问题、注册的 MCP Server 及 tool 列表传给模型，模型选择合适 tool 让 client 调用，client 与 MCP Server 沟通获取结果，模型根据结果回答用户问题。

**获取途径**：可在 mcp.so、mcpmarket.com、smadery.ai 等网站查找。

**启动方式**：

* **UVX 启动**：UV 是 Python 界的包管理软件，UVX 可直接启动 Python 程序，使用前需安装。以 fetch MCP Server 为例，首次使用 UVX 执行程序可能超时，可先在终端执行命令下载程序。
* **NPX 启动**：NPX 可自动下载并安装 Node 程序，安装 nodejs 即可使用。以 Hot News MCP Server 为例，说明安装及使用过程。

**调用过程：**

以查询天气的 MCP 调用为例，整体流程如下：

<figure><img src="../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

