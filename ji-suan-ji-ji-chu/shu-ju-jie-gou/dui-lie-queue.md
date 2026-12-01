# 队列（Queue）

特点：先进先出，也就是 FIFO。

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

使用示例：

```
const queue = new Queue()

queue.enqueue("A")
queue.enqueue("B")
queue.enqueue("C")

console.log(queue.dequeue()) // A
console.log(queue.front()) // B
console.log(queue.size()) // 2
```

常用方法：

| 方法        | 作用     | 复杂度  |
| --------- | ------ | ---- |
| `enqueue` | 入队     | O(1) |
| `dequeue` | 出队     | O(n) |
| `front`   | 查看队首   | O(1) |
| `back`    | 查看队尾   | O(1) |
| `isEmpty` | 判断是否为空 | O(1) |
| `size`    | 获取元素数量 | O(1) |

`Array.shift()` 需要移动后续元素，因此是 O(n)。数据量较大时，可以使用下面的队列实现，让出队也保持 O(1)。

```
class FastQueue {
  constructor() {
    this.items = {}
    this.head = 0
    this.tail = 0
  }

  enqueue(value) {
    this.items[this.tail] = value
    this.tail++
  }

  dequeue() {
    if (this.head === this.tail) {
      return undefined
    }

    const value = this.items[this.head]
    delete this.items[this.head]
    this.head++

    return value
  }

  front() {
    return this.items[this.head]
  }

  isEmpty() {
    return this.head === this.tail
  }

  size() {
    return this.tail - this.head
  }
}
```
