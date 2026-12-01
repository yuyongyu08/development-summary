# 栈（Stack）

特点：后进先出

```
class Stack {
  constructor() {
    this.items = []
  }
  
  // 入栈
  push(value) {
    this.items.push(value)
  }

  // 出栈，没有数据时返回 undefined
  pop() {
    return this.items.pop()
  }

  // 查看栈顶元素
  peek() {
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

  toArray() {
    return [...this.items]
  }
}
```



常用方法：

| 方法        | 作用     | 复杂度  |
| --------- | ------ | ---- |
| `push`    | 入栈     | O(1) |
| `pop`     | 出栈     | O(1) |
| `peek`    | 查看栈顶   | O(1) |
| `isEmpty` | 判断是否为空 | O(1) |
| `size`    | 获取元素数量 | O(1) |
| `clear`   | 清空栈    | O(1) |

