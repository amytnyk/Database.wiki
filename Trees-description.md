## Two Three Tree (2–3 tree)

2–3 tree is a tree data structure, where every node with children (internal node) has either two children (2-node) and one data element or three children (3-nodes) and two data elements. 
Leaf nodes of this tree have no children and one or two data elements. (Wikipedia)

Always the left child is an element less than 1 data element of the parent vertex; the central child (if present) is an element that is between 1 and 2 data elements of the parent vertex; the right child is greater than the right data element of the parent vertex.

When at any vertex the number of data elements becomes 3, part of the tree is immediately rebuilt.
This is done by dividing the vertex with 3 data elements into a parent and children, each of which will have 1 data element.

Thus, the tree is always balanced (all leaf nodes are on the same level).

![Two Three Tree Example](https://github.com/amytnyk/Database/blob/main/assets/images/two_three_tree.png)

## BTree

Every node in BTree can have more than one data elements. In the BTree of order `m` every node (except root) should have at most `m` children (or `m - 1` elements) and at least `ceil(m / 2) - 1` elements.

Unlike AVL, RedBlack or other trees it's always perfectly balanced (ie. every leaf has the same depth)

![BTree Example](https://github.com/amytnyk/Database/blob/main/assets/images/btree.png)