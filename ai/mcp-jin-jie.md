---
description: 如何写一个 MCP
---

# MCP进阶

### 从写一个 demo 开始

参见：[https://github.com/yuyongyu08/mcp-server-demo](https://github.com/yuyongyu08/mcp-server-demo)



1、初始化server

```
const server = new McpServer({
  name: "get_us_weather",
  version: "1.0.0",
});
```

2、注册工具

```
server.registerTool(
  "工具名（下划线）",
  {
    description: "工具描述",
    inputSchema: {
      // 入参描述
    },
  },
  async ({ state }) => {
    // 工具函数体
  }
);
```

3、启动函数

```
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("Weather MCP server running on stdio");
}

main().catch((error) => {
  console.error("Server error:", error);
  process.exit(1);
});
```



具体细节参见：[https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server#typescript](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server#typescript)

### MCP 和 Agent 的交互过程

1、注册阶段

配置 MCP 后，agent 会执行配置的命令行

<figure><img src="../.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure>



2、获取工具阶段

agent 会主动获取 MCP 中包含的工具列表，并在 agent 中记录下来

<figure><img src="../.gitbook/assets/image (23).png" alt=""><figcaption></figcaption></figure>

3、与大模型交互阶段

每次和大模型交互，都会放到工具列表中，供大模型决定是否调用工具、调用哪个工具

<figure><img src="../.gitbook/assets/image (24).png" alt=""><figcaption></figcaption></figure>

### 如果工具过多怎么办？

每次全量加载工具带来的问题：

1、贵：浪费 token

2、慢：降低模型性能



**解决方案：**

1、渐进式发现（**progressive discovery**）

核心：控制加载时机，决定什么时候工具进入上下文

决定“何时”把工具定义送入模型上下文，即按需分批加载，而非一次性全部塞入



2、程序化工具化调用（**programmatic tool calling**）

核心：控制调用方式，多少工具被调用

决定“如何”发起工具调用，即在模型外部以代码串联多个工具、直接传递中间结果，避免让模型反复转发大量数据

