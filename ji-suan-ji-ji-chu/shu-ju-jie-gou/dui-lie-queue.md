# 队列（Queue）

特点：先进先出

```
class Queue {
  constructor() {
    this.items = []
  }

  // 入队
  enqueue(value) {
    this.items.push(value)
  }

  // 出队，没有数据时返回 undefined
  dequeue() {
    return this.items.shift()
  }

  // 查看队首元素
  front() {
    return this.items[0]
  }

  // 查看队尾元素
  back() {
    return this.items[this.items.length - 1]
  }

  isEmpty() {
    return this.items.length === 0
  }

  size() {
    return this.items.length
  }

  clear() {
    this.items = []
  }
}
```

| 方法        | 作用     | 复杂度  |
| --------- | ------ | ---- |
| `enqueue` | 入队     | O(1) |
| `dequeue` | 出队     | O(n) |
| `front`   | 查看队首   | O(1) |
| `back`    | 查看队尾   | O(1) |
| `isEmpty` | 判断是否为空 | O(1) |
| `size`    | 获取元素数量 | O(1) |

