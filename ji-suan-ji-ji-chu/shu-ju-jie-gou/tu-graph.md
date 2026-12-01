# 图（Graph）

特点：由顶点和边组成，可以表达网状关系。

```
class Graph {
  constructor() {
    this.adjacencyList = new Map()
  }

  addVertex(vertex) {
    if (!this.adjacencyList.has(vertex)) {
      this.adjacencyList.set(vertex, [])
    }
  }

  addEdge(from, to) {
    this.addVertex(from)
    this.addVertex(to)

    this.adjacencyList.get(from).push(to)
    this.adjacencyList.get(to).push(from)
  }

  removeEdge(from, to) {
    const fromList = this.adjacencyList.get(from)
    const toList = this.adjacencyList.get(to)

    if (fromList) {
      this.adjacencyList.set(
        from,
        fromList.filter(vertex => vertex !== to)
      )
    }

    if (toList) {
      this.adjacencyList.set(
        to,
        toList.filter(vertex => vertex !== from)
      )
    }
  }

  removeVertex(vertex) {
    if (!this.adjacencyList.has(vertex)) {
      return
    }

    for (const neighbor of this.adjacencyList.get(vertex)) {
      this.removeEdge(vertex, neighbor)
    }

    this.adjacencyList.delete(vertex)
  }

  hasEdge(from, to) {
    const neighbors = this.adjacencyList.get(from)
    return neighbors ? neighbors.includes(to) : false
  }

  neighbors(vertex) {
    return [...(this.adjacencyList.get(vertex) || [])]
  }
}
```

使用示例：

```
const graph = new Graph()

graph.addEdge("A", "B")
graph.addEdge("A", "C")
graph.addEdge("B", "D")

console.log(graph.neighbors("A"))  // ["B", "C"]
console.log(graph.hasEdge("B", "D")) // true
```

深度优先搜索：

```
function graphDFS(graph, start) {
  const visited = new Set()
  const result = []

  function visit(vertex) {
    if (visited.has(vertex)) {
      return
    }

    visited.add(vertex)
    result.push(vertex)

    for (const neighbor of graph.neighbors(vertex)) {
      visit(neighbor)
    }
  }

  visit(start)
  return result
}
```

常用方法：

| 方法             | 作用         |
| -------------- | ---------- |
| `addVertex`    | 添加顶点       |
| `addEdge`      | 添加边        |
| `removeVertex` | 删除顶点及关联边   |
| `removeEdge`   | 删除边        |
| `hasEdge`      | 判断两个顶点是否相连 |
| `neighbors`    | 获取相邻顶点     |
