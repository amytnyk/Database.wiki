# Splay Tree
## **Description**
_Splay tree_ is a type of binary search trees.

It provides auto-balancing, however it is not always perfectly balanced.

In some cases tree operations may have difficulty up to `O(n)`.

For general normal-distributed _m_ keys with same frequency we get `O(m logn)` complexity.

However, splay tree becomes more efficient when we do operation with certain keys more often than with other one.

More frequent key become closer to the root, which provides better complexity, up to `O(1)`.
## **Realisation**
This effect is achieved by performing _split_ operation every time we do operation with a tree.

That means, that the node we are inserting or searching becomes a root of the tree.

This is provided by a series of specific rotations.

As a result not only node becomes a root, but also its children become closer to the root.

This way, tree remains nearly balanced.

## Usage
Splay trees are used for cases, where some key are accessed more often than other one.

This is caused by simple access to key, which were accessed a short time before.

## Rotations visualisation
In all cases we will perform a splay of _x_ node.
### Zig rotation
Is used when node parent is root. Node is left child.

**Single right rotation.**

Before:

![](https://github.com/amytnyk/Database/blob/main/assets/images/zig0.png)

After:

![](https://github.com/amytnyk/Database/blob/main/assets/images/zig1.png)

### Zag rotation
**Single left rotation.**

Similar to zig rotation, but when node is a right child (left rotation).
### Zig-Zig rotation
**Double right rotation.**

Before:

![](https://github.com/amytnyk/Database/blob/main/assets/images/zig_zig0.png)

After first rotation:

![](https://github.com/amytnyk/Database/blob/main/assets/images/zig_zig1.png)

After second rotation:

![](https://github.com/amytnyk/Database/blob/main/assets/images/zig_zig2.png)

### Zag-Zag rotation
**Double left rotation.**

Similar to zig-zig rotation, but from other side.
### Zig-Zag rotation
**Double left-right rotation**

Before:

![](https://github.com/amytnyk/Database/blob/main/assets/images/zig_zag0.png)

After first rotation:

![](https://github.com/amytnyk/Database/blob/main/assets/images/zig_zag1.png)

After second rotation:

![](https://github.com/amytnyk/Database/blob/main/assets/images/zig_zag2.png)

### Zag-Zig rotation
**Double right-left rotation.**

Similar to zig-zag rotation, but from other side.