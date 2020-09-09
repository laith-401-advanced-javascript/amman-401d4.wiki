#welcome to read 4 

#linked list 


##Linked List
  What is a Linked List?
  A linked list is a linear data structure similar to an array. However, unlike arrays, elements are not stored in a particular memory location or index. 
   Rather each element is a separate object that contains a pointer or a link to the next object in that list.

## An advantage of Linked Lists
  Nodes can easily be removed or added from a linked list without reorganizing the entire data structure. This is one advantage it has over arrays.

  Disadvantages of Linked Lists

  Search operations are slow in linked lists. Unlike arrays, random access of data elements is not allowed. Nodes are accessed sequentially starting from 
  the first node.
   It uses more memory than arrays because of the storage of the pointers.


## A linked list is a linear data structure, in which the elements are not stored at contiguous memory locations. The elements in a linked list are linked using pointers as shown in the below image:



![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/gq/2013/03/Linkedlist.png) 



Linked lists are among the simplest and most common data structures. They can be used to implement several other common abstract data types, including lists, stacks, queues, associative arrays, and S-expressions, though it is not uncommon to implement those data structures directly without using a linked list as the basis.

The principal benefit of a linked list over a conventional array is that the list elements can be easily inserted or removed without reallocation or reorganization of the entire structure because the data items need not be stored contiguously in memory or on disk, while restructuring an array at run-time is a much more expensive operation. Linked lists allow insertion and removal of nodes at any point in the list, and allow doing so with a constant number of operations by keeping the link previous to the link being added or removed in