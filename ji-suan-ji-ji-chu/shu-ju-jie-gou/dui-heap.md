# 堆（Heap）

特点：一个完全二叉树。最小堆的父节点值小于或等于子节点值，根节点就是最小值。

```
class MinHeap {
  constructor() {
    this.items = []
  }

  getParentIndex(index) {
    return Math.floor((index - 1) / 2)
  }

  getLeftChildIndex(index) {
    return index * 2 + 1
  }

  getRightChildIndex(index) {
    return index * 2 + 2
  }

  swap(indexA, indexB) {
    const temp = this.items[indexA]
    this.items[indexA] = this.items[indexB]
    this.items[indexB] = temp
  }

  // 插入元素
  push(value) {
    this.items.push(value)
    this.heapifyUp()
  }

  // 取出最小值
  pop() {
    if (this.items.length === 0) {
      return undefined
    }

    if (this.items.length === 1) {
      return this.items.pop()
    }

    const root = this.items[0]
    this.items[0] = this.items.pop()
    this.heapifyDown()

    return root
  }

  // 查看最小值
  peek() {
    return this.items[0]
  }

  heapifyUp() {
    let index = this.items.length - 1

    while (index > 0) {
      const parentIndex = this.getParentIndex(index)

      if (this.items[parentIndex] <= this.items[index]) {
        break
      }

      this.swap(parentIndex, index)
      index = parentIndex
    }
  }

  heapifyDown() {
    let index = 0

    while (this.getLeftChildIndex(index) < this.items.length) {
      let smallerIndex = this.getLeftChildIndex(index)
      const rightIndex = this.getRightChildIndex(index)

      if (
        rightIndex < this.items.length &&
        this.items[rightIndex] < this.items[smallerIndex]
      ) {
        smallerIndex = rightIndex
      }

      if (this.items[index] <= this.items[smallerIndex]) {
        break
      }

      this.swap(index, smallerIndex)
      index = smallerIndex
    }
  }

  isEmpty() {
    return this.items.length === 0
  }

  size() {
    return this.items.length
  }
}
```

使用示例：

```
const heap = new MinHeap()

heap.push(8)
heap.push(3)
heap.push(5)
heap.push(1)

console.log(heap.peek()) // 1
console.log(heap.pop())  // 1
console.log(heap.peek()) // 3
```

常用方法：

| 方法        | 作用     | 复杂度      |
| --------- | ------ | -------- |
| `push`    | 插入元素   | O(log n) |
| `pop`     | 取出堆顶   | O(log n) |
| `peek`    | 查看堆顶   | O(1)     |
| `isEmpty` | 判断是否为空 | O(1)     |
| `size`    | 获取元素数量 | O(1)     |

