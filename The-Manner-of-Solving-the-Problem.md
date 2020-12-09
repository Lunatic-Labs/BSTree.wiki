### How this project solved this problem

The problem of needing a binary search tree was solved with this project, as it is a way to implement a binary search tree in C++. 

Basically, this is how this project goes about solving the problem.

There is a header file called BSTreeNode, along with a c++ file called BSTreeNode.
In the BSTreeNode c++ file, this is where each individual node of the Tree is created, 
and constructed from the beginning. It is also where all of the functions listed below take place.
The BSTreeNode is the c++ file where all of the lowest level, "dirty work" of the project takes place.
For example, all of the printing functions take place in this file and are relatively simple.
It also contains most of the work for Inserting, Clearing, Searching, and the rest of the features. 
This file also contains all of the functions for the rotations and updates onto the AVL Tree.

The files called BSTree are ones that contain the same functions as the BSTreeNode files, but
in the BSTree files, you can tell that all of the functions contain something that looks like this -
> theTree->Insert(data); 

This just calls Insert on the root node of the Tree, calling the function in BSTreeNode called Insert. 
This is how I went about all of the functions and features of this project, all of the "dirty work" 
taking place at the node level instead of the whole tree level. 

Below is a list of Features of the Project:

BSTree:
> Insert - a function that inserts a value into the Tree.

> Search - a function that searches the Tree for a certain value.

> Size - a function that returns the size of the Tree.

> Clear - a function that completely clears the Tree of all values.

> isEmpty - a function that returns a boolean value, true if the Tree is empty, false if the Tree is not. 

> Print - a function that will do an in-order print of the Tree.

> Preprint - a function that will do a pre-order print of the Tree.

> Postprint - a function that will do a post-order print of the Tree. 

AVLTree:
> AVLInsert - a function that will insert a value into the tree, taking into account the AVL balancing of the Tree.

> ComputeACE - a function that will compute the ACE value of the tree.

> rebalance - a function that rebalances the AVL Tree.

> L_rotate - a function that does a single left rotate on a specified part of the Tree.

> R_rotate - a function that does a single right rotate on a specified part of the Tree.

> LR_rotate - a function that does a left-right rotate on a specified part of the Tree.

> RL_rotate - a function that does a right-left rotate on a specified part of the Tree.



