    package com.yorbit.java.programming;

    import java.util.Arrays;

    /**
    * Program to insert and traverse a Binary Tree
    * @author Prabhat
    * Date: Jan 04, 2020
    */
    public class BinaryTree {

	private Node rootNode;
	int i = 0;
	
	//To insert array of elements 
	public void insert(int[] elements) {
		for (int i = 0; i < elements.length; i++) {
			insert(elements[i]);
		}
	}
	
	//To insert single item 
	public void insert(int item) {
		//creating a root node initially when Binary Tree is empty
		if(rootNode == null) {
			rootNode = new Node(item);
			return;
		}
		
		addNode(rootNode, item);
	}
	
	/**Inserting the new node recursively in a subtree based on element value. 
	 * If the new element is less than the parent element, the node for the new element becomes the left child of the parent. 
	 * If the new element is greater than the parent element, the node for the new element becomes the right child of the parent.
	 */
	private void addNode(Node rootNode, int num) {
		
		Node newNode = new Node(num);
		if(num < rootNode.item) {
			if(rootNode.leftNode != null) {
				addNode(rootNode.leftNode, num);
			} else {
				rootNode.leftNode = newNode;
			}
		} else if(num > rootNode.item) {
			if(rootNode.rightNode != null) {
				addNode(rootNode.rightNode, num);
			} else {
				rootNode.rightNode = newNode;
			}
		}
			
	}
	
	public int[] getDate(String traversalType) {
		i = 0;
		Node node = this.rootNode;
		int[] output = new int[numberOfElements(node)];
		
		switch (traversalType) {
		case "inorder":
			return traverseInOrder(node, output);
			
		case "postorder":
			return traversePostOrder(node, output);
			
		case "preorder":
			return traversePreOrder(node, output);
			
		default:
			return null;
		}
		
	}
	/**
	 * Inoder traversal of a Binary Tree
	 * @param node
	 */
	
	private int[] traverseInOrder(Node node, int[] output) {
		
		if(node != null) {
			traverseInOrder(node.leftNode, output);
			output[i] = node.item;
			i++;
			traverseInOrder(node.rightNode, output);
		}

		return output;
	}
	
	public int[] traversePostOrder(Node node, int[] output) {

	    if (node != null) {
	        traversePostOrder(node.leftNode, output);
	        traversePostOrder(node.rightNode, output);
	        output[i] = node.item;
	        i++;
	    }
	    
	    return output;
	}
	
	public int[] traversePreOrder(Node node, int[] output) {
		
	    if (node != null) {
	    	output[i] = node.item;
	    	i++;
	        traversePreOrder(node.leftNode, output);
	        traversePreOrder(node.rightNode, output);
	    }
	    
	    return output;
	}
	
	/**
	 * Get the total number of elements in a Binary Tree
	 * @param rootNode
	 * @return
	 */
	private int numberOfElements (Node rootNode) {
		if(rootNode == null) {
			return 0;
		} else {
			int count = 1;
			count += numberOfElements(rootNode.leftNode);
			count += numberOfElements(rootNode.rightNode);
			return count;
		}
	}
	
	public static void main(String[] args) {
		BinaryTree tree = new BinaryTree();
		int[] input = {60, 55, 100, 57, 107, 67, 45};
		tree.insert(input);
		//int[] output = tree.getDate("inorder");
		//int[] output = tree.getDate("preorder");
		int[] output = tree.getDate("postorder");
		System.out.println(Arrays.toString(output));
	}

	
    }

   class Node {
	
	Node leftNode;
	Node rightNode;
	int item;
	
	public Node(int item) {
		this.item = item;
		this.leftNode = null;
		this.rightNode = null;
	}
   }