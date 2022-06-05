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

## RedBlackTree

### Was invented in 1972 by Rudolf Bayer

### Where is used:
* Container map in C++
* TreeMap class in Java
* Other associative array implementations

### Features
The main idea and advantage of a REdBlackTree is that it does not always need to call balancing when adding and removing an element. 
Thus, without worsening the complexity of the algorithm, we can make some concessions to the requirements for the height of the tree.
We can increase the height of the tree without permanent balancing. The minimum and maximum height in the tree can differ by 2, for example, in one subtree we have a height of 10 and in another 20, while the complexity is o (2logn) and remains logarithmic.

In a red-black tree, the black height allows us to do this, that is, the number of black nodes from any leaf element is the same.
The main properties of the tree are preserved thanks to 5 main conditions. From which we get the rules for adding and removing elements.
1. Each node is either red or black and each node always has 2 children. even when it is a leaf, we add 2 leaf elements to it that have no other parameters than color - it is always black
2. Tree root is always black.
3. Rednode has only black children.
4. Black height always the same/
5. Each new elements always the red.

### In this pictures you can see that black height in each case the same. 
### Also on the images you can clearly see the feature of the height of the tree described earlier.
![](https://github.com/amytnyk/Database/blob/4bb6fa6b60703f31a42a3cbb0655d32d6265e8ed/assets/images/black_height1.png)

![](https://github.com/amytnyk/Database/blob/4bb6fa6b60703f31a42a3cbb0655d32d6265e8ed/assets/images/black_height2.png)

![](https://github.com/amytnyk/Database/blob/4bb6fa6b60703f31a42a3cbb0655d32d6265e8ed/assets/images/black_height3.png)