# 链表（Linked List）

特点：每个节点保存数据和指向下一个节点的指针。

```
class ListNode {
  constructor(value) {
    this.value = value
    this.next = null
  }
}

class LinkedList {
  constructor() {
    this.head = null
    this.size = 0
  }

  isEmpty() {
    return this.size === 0
  }

  // 添加到尾部
  append(value) {
    const node = new ListNode(value)

    if (this.head === null) {
      this.head = node
    } else {
      let current = this.head

      while (current.next !== null) {
        current = current.next
      }

      current.next = node
    }

    this.size++
  }

  // 添加到头部
  prepend(value) {
    const node = new ListNode(value)
    node.next = this.head
    this.head = node
    this.size++
  }

  // 根据值删除节点
  remove(value) {
    if (this.head === null) {
      return false
    }

    if (this.head.value === value) {
      this.head = this.head.next
      this.size--
      return true
    }

    let current = this.head

    while (current.next !== null) {
      if (current.next.value === value) {
        current.next = current.next.next
        this.size--
        return true
      }

      current = current.next
    }

    return false
  }

  // 查找节点
  find(value) {
    let current = this.head

    while (current !== null) {
      if (current.value === value) {
        return current
      }

      current = current.next
    }

    return null
  }

  // 转换为普通数组
  toArray() {
    const result = []
    let current = this.head

    while (current !== null) {
      result.push(current.value)
      current = current.next
    }

    return result
  }

  clear() {
    this.head = null
    this.size = 0
  }
}
```

常用方法：

| 方法        | 作用     | 复杂度  |
| --------- | ------ | ---- |
| `append`  | 添加到尾部  | O(n) |
| `prepend` | 添加到头部  | O(1) |
| `remove`  | 删除节点   | O(n) |
| `find`    | 查找节点   | O(n) |
| `toArray` | 转换为数组  | O(n) |
| `isEmpty` | 判断是否为空 | O(1) |



