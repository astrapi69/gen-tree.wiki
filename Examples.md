## Example: Creating a Tree Node

You can create a basic tree node by specifying the value and setting children if needed. Below is an example of how to use the `BaseTreeNode` class:

```java
BaseTreeNode<String, Long> rootNode = new BaseTreeNode<>("Root Node");
BaseTreeNode<String, Long> childNode1 = new BaseTreeNode<>("Child Node 1");
BaseTreeNode<String, Long> childNode2 = new BaseTreeNode<>("Child Node 2");

rootNode.addChild(childNode1);
rootNode.addChild(childNode2);

```
**Explanation**:

* `rootNode` is the root of the tree, and `childNode1` and `childNode2` are added as its children.


## Example: Traversing the Tree

You can traverse the tree and return all nodes in the tree using the `traverse()` method:

```java
Collection<BaseTreeNode<String, Long>> allNodes = rootNode.traverse();
for (BaseTreeNode<String, Long> node : allNodes) {
    System.out.println(node.getValue());
}
```
**Explanation**:

* The `traverse()` method returns a collection of all nodes in the tree, which is then iterated to print the values of each node.


## Example: Finding Nodes by Value

You can find all nodes with a specific value using the `findAllByValue()` method:

```java

Collection<BaseTreeNode<String, Long>> matchingNodes = rootNode.findAllByValue("Child Node 1");
matchingNodes.forEach(node -> System.out.println("Found node: " + node.getValue()));
```
**Explanation**:

* This example searches for all nodes in the tree with the value "Child Node 1" and prints them.

## Example: Sorting Children

You can set a comparator to sort the children of a node. For example, sorting nodes alphabetically:

```java
rootNode.setChildComparator(Comparator.comparing(BaseTreeNode::getValue));
rootNode.sortChildren();
```
**Explanation**:

* The children of `rootNode` are sorted alphabetically based on their values.

## Example: Checking Relationships

You can check relationships between nodes, such as whether a node is a child or sibling of another:

```java

boolean isChild = rootNode.isChild(childNode1);
boolean hasParent = childNode1.hasParent();
boolean isRoot = rootNode.isRoot();
```
**Explanation**:

* `isChild` checks if `childNode1` is a child of `rootNode`.
* `hasParent` checks if `childNode1` has a parent.
* `isRoot` checks if `rootNode` is the root of the tree.

## Example: Moving a Node

You can move a node to a new parent using the `move()` method:

```java

childNode1.move(childNode2);
```

**Explanation**:

* `childNode1` is moved to be a child of `childNode2`.
