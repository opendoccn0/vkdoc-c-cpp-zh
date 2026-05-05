#   id idL idR  ..     Address         Left       Right
0:   1  -1  19   0   0x1a2a010:       (nil)   0x1a2a040
1:   3  -1   7   9   0x1a2a0d0:       (nil)   0x1a2a130
2:   5  -1  -1   7   0x1a2a190:       (nil)       (nil)
3:   7   5  -1   3   0x1a2a130:   0x1a2a190       (nil)
4:   9   3  15  19   0x1a2a0a0:   0x1a2a0d0   0x1a2a160
5:  15  -1  -1   9   0x1a2a160:       (nil)       (nil)
6:  19   9  23   1   0x1a2a040:   0x1a2a0a0   0x1a2a070
7:  23  -1  25  19   0x1a2a070:       (nil)   0x1a2a100
8:  25  -1  -1  23   0x1a2a100:       (nil)       (nil)
Freed 9 nodes from the tree
清单 8-37.
随机测试 srcht_*()——输出
```

第一组行记录了插入操作。由于标识符是随机选择的，当程序尝试插入重复的标识符时，会失败。

在插入日志之后，你会看到由 `srcht_list_tree()` 生成的树，在阅读完第 3 章后，你应该对此很熟悉。

最后，树的节点由 `srcht_traverse_tree()` 显示。你可以轻松地跟随从根节点到叶节点的链接。注意，尽管标识符分散在树中，但它们是从 1 到 25 按顺序排列的。这感觉几乎像魔法一样，不是吗？抱歉：我有点忘乎所以了。显然，这其中毫无魔法可言。

现在，如果你将清单 8-36 中程序的第 5 到 8 行替换为：

```
printf("Inserting the %d nodes [ ", n_i);
for (int k = 0; k < n_i; k++) printf("%d ", i_init[k]);
printf("] in sequence.\n");
```

然后将第 10 行替换为：

```
int id = i_init[k];
```

你就可以按顺序插入所有标识符。将数组缩短为七个元素后，输出如清单 3-38 所示。

```
Inserting the 7 nodes [ 1 3 5 7 9 11 13 ] in sequence.
Inserted node 1
Inserted node 3
Inserted node 5
Inserted node 7
Inserted node 9
Inserted node 11
Inserted node 13

'-.

'---.

'---.

'---.

'---.

'-.

