C Program: Binary Tree Creation & Traversal

This project demonstrates how to create a *Binary Tree* dynamically and perform different tree traversals in C.

The program allows users to build a binary tree recursively and display:

* *Inorder Traversal*
* *Preorder Traversal*
* *Postorder Traversal*

---

Description

The program:

* Defines a binary tree node using struct
* Dynamically creates nodes using malloc()
* Uses recursion to:

  * Create the binary tree
  * Perform tree traversals
* Uses -1 as a sentinel value to indicate no node

This example is ideal for students learning *Binary Trees and Tree Traversals in Data Structures*.

---

Source Code

c 

#include <stdio.h>

#include <stdlib.h>

struct node {
    
    int data;
    
    struct node *left;
   
    struct node *right;
};

struct node* create() {
    
    int x;
    
    struct node *newnode;

    printf("Enter data (-1 for no node): ");
    scanf("%d", &x);

    if (x == -1)
        return NULL;

    newnode = (struct node*)malloc(sizeof(struct node));
    newnode->data = x;

    printf("Enter left child of %d\n", x);
    newnode->left = create();

    printf("Enter right child of %d\n", x);
    newnode->right = create();

    return newnode;
}

void inorder(struct node *root) {
    
    if (root != NULL) {
       
        inorder(root->left);
        printf("%d ", root->data);
        inorder(root->right);
    }
}

void preorder(struct node *root) {
    
    if (root != NULL) {
       
        printf("%d ", root->data);
        preorder(root->left);
        preorder(root->right);
    }
}

void postorder(struct node *root) {
   
    if (root != NULL) {
        
        postorder(root->left);
        postorder(root->right);
        printf("%d ", root->data);
    }
}

int main() {
    struct node *root;

    printf("Create Binary Tree\n");
    root = create();

    printf("\nInorder Traversal: ");
    inorder(root);

    printf("\nPreorder Traversal: ");
    preorder(root);

    printf("\nPostorder Traversal: ");
    postorder(root);

    return 0;
}


---

How to Compile and Run

Using GCC

1. Save the file as binary_tree.c
2. Open terminal or command prompt
3. Compile the program:

id="b91lkw"
gcc binary_tree.c -o binary_tree


4. Run the executable:

id="n7t8rc"
./binary_tree


(On Windows, use binary_tree.exe)

---

Example Input


Create Binary Tree
Enter data (-1 for no node): 1
Enter left child of 1
Enter data (-1 for no node): 2
Enter left child of 2
Enter data (-1 for no node): -1
Enter right child of 2
Enter data (-1 for no node): -1
Enter right child of 1
Enter data (-1 for no node): 3
Enter left child of 3
Enter data (-1 for no node): -1
Enter right child of 3
Enter data (-1 for no node): -1


---

Sample Output


Inorder Traversal: 2 1 3
Preorder Traversal: 1 2 3
Postorder Traversal: 2 3 1


---

Concepts Covered

* Binary Tree Data Structure
* Recursion
* Dynamic memory allocation (malloc)
* Tree Traversal Algorithms:

  * Inorder (Left → Root → Right)
  * Preorder (Root → Left → Right)
  * Postorder (Left → Right → Root)

---

Traversal Order Explained

| Traversal | Order               |
| --------- | ------------------- |
| Inorder   | Left → Root → Right |
| Preorder  | Root → Left → Right |
| Postorder | Left → Right → Root |

---

Time Complexity

For all traversals:

* *O(n)* where n = number of nodes

---

⚠️ Recommended Improvements

* Add memory deallocation (free all nodes)
* Add level-order traversal
* Convert into menu-driven program
* Implement Binary Search Tree (BST)

---
