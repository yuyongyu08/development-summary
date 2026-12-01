# 树（Tree）

特点：由父子节点组成，没有环。

```
class TreeNode {
  constructor(value) {
    this.value = value
    this.children = []
  }

  addChild(value) {
    const child = new TreeNode(value)
    this.children.push(child)
    return child
  }
}
```

使用示例：

```
const root = new TreeNode("数据结构")

const stackNode = root.addChild("栈")
const queueNode = root.addChild("队列")
const arrayNode = root.addChild("数组")

stackNode.addChild("先进后出")
queueNode.addChild("先进先出")
```

深度优先遍历：

```
function depthFirstTraversal(node) {
  console.log(node.value)

  for (const child of node.children) {
    depthFirstTraversal(child)
  }
}

depthFirstTraversal(root)
```

广度优先遍历：

```
function breadthFirstTraversal(root) {
  const queue = [root]

  while (queue.length > 0) {
    const node = queue.shift()

    console.log(node.value)
    queue.push(...node.children)
  }
}

breadthFirstTraversal(root)
```

常用操作：

| 方法         | 作用     |
| ---------- | ------ |
| `addChild` | 添加子节点  |
| `children` | 保存子节点  |
| 深度优先遍历     | 优先访问子树 |
| 广度优先遍历     | 按层级访问  |
