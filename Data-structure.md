`mmkv`的数据结构都在`/mmkv/algo`中，主要包括：
* ReservedArray
* Slist
* HashTable
* TreeHashTable
* Dictionary(HashTable wrapper)
* AvlDictionary(TreeHashTable wrapper)
* Blist
* AvlTree
* HashSet(HashTable wrapper)
这些数据结构均是`STL-like`风格，区别在于API命名风格不同。

# ReservedArray
`ReservedArray`是专门为`HashTable`准备的连续容器，不过相对`std::vector`，不支持append操作自动扩展，因为只有`data`和`end`两个指针维护一个内存区域。<br>
除了这个区别，最大的区别就是`ReservedArray`支持`reallocate`，其默认采用的内存分配器是`LibcAllocatorWithRealloc`（与STL的默认分配器的区别在于`::realloc()`）。具体来说，只有`trivial`类型和定义了静态数据成员`static [constexpr] bool can_reallocate = true`且默认构造函数不抛出异常的类才允许进行reallocate，其余的还是走老路子，即先分配新的内存区域再移动过去，释放原区域。<br>


# Slist
`Slist`是与`std::forward_list`类似的单链表，区别在于`Slist`没有哨兵且没有成环（因为没有哨兵作为尾后迭代器），为了节省空间（哈希表分离列表法可能会有很多空槽占用哨兵）。

# HashTable

# HashSet

# Dictionary

# Blist
`Blist`是类似`std::list`的双向链表，区别在于`Blist`没有哨兵且没有成环（同`Slist`的原因）。

# AvlTree
`mmkv`的有序集合，我没有选择**红黑树**或**跳表**，首先，跳表的性能并没有平衡树好，其次，红黑树的高度并不是严格的`O(lg(n))`而是`O(2lg(n+1))`。因此对于`读 > 写`的`mmkv`而言高度更严格平衡的`avl`树更为适合。

# TreeHashTable

# AvlDictionary


