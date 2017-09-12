This page lists the exercise/assignment problems according to chapter/section:

### Chapter 3
1. Write a class Employee, which represents an employee in a company. The employee has a 
employeeNumber (9 digit number), firstName, lastName and emailId as member variables. 
Create a few employee objects and store them in an array. Write the insertion sort algorithm, 
which takes an array of employee and sorts them in order of their employee number.

2. Write an algorithm which checks if there are duplicate characters in a string. The method 
signature would look something like public boolean hasDuplicateChars(String s) . If we pass 
"anaconda" the method should return true (repeated char 'a'). If we pass 'great', the method 
should return false, because there are no duplicate characters in the string. What is the time 
complexity of this algorithm? If we know that the string contains ONLY ASCII characters, 
can we improve the algorithm?

3. Write an algorithm that takes two strings and returns a boolean value indicating if the strings 
are anagrams. If you don't know what an anagram is, search for the word (not the algorithm) 
online. What is the time complexity of this algorithm? 


### Chapter 4
1. Append the last n nodes of a linked list to the beginning of the list. Will keeping the length 
as a member variable inside the LinkedList class, help?

2. Write a 'reverse' method in the LinkedList class, which reverses the order of the elements of 
the list.

3. Write a method to find kth element from a singly linked List from the end(not from the 
head) in one pass.  

4. Write an algorithm to remove duplicates from an unsorted linked list. What is the time 
complexity? (You can use the Set provided in the JDK). How will you solve it if additional 
memory is not allowed?

5. Implement an algorithm to delete a node from somewhere in the middle of a SINGLY linked 
list, given that you have access only to this node (and of course the subsequent nodes).​
E.g.​
INPUT: The node 'v' from the linked list u->v->w->x->y->z​
RESULT: The new list should look like this u->w->x->y->z  

6. How can you identify if a Linked List is circular? (Think about using two 
pointers/references)


### Chapter 5
1. Implement a stack using a linked list as an underlying data structure (instead of array) What 
advantage do you think will it have against using arrays? You can use a DoublyLinkedNode. 

2. Implement two stacks (create a new class, TwoStack) using a single array (say of size 100 - 
50 each). How will the push and pop methods change?

3. Implement a queue using a linked list as an underlying data structure. 

4. Write a method which evaluates a mathematical expression represented by a String (e.g. "3 
+ (2 * 8 + 9)"). You can assume that the expressions given are valid. The expression shown 
above is in the infix notation, which are harder to evaluate in a computer. So you can assume 
that the expression will be passed in the prefix form (e.g. "+ 3 (+ (* 2 8) 9)"). This way of 
writing expressions maybe easily evaluated using stacks (one for numbers & one for 
operator). You may assume that the expression will contain these 5 basic operators (+, -, *, / 
and %) and all operands will be integers, but the expression may evaluate to a double value 
because of division.


### Chapter 6
1. Write an add method, which takes two positive integers and returns their sum. Of course, for 
this problem, you need to use recursion. Think about what would be the base case (when a 
number becomes 0?). 

2. Write a recursive method to calculate the sum of squares of the first n natural numbers. n is 
to be given as an input.

3. What is the time complexity of the 'Tower of Hanoi' problem? Modify the program to track 
the number of moves (every time a disc is moved from one tower to another) and print it 
when the program completes execution.​
See how it changes when you change the number of discs to be moved. Does that give you 
an idea of time complexity?


### Chapter 7
1. Write a method in your BinarySearchTree class which counts the number of leaf nodes 
present in this tree.

2. Implement a recursive algorithm to find the height of a binary search tree.

3. Given a sorted array in increasing order of elements, write an algorithm to create a binary 
search tree with least height. Before implementing, think about the strategy you will adopt.


### Chapter 8
1. Implement the Quick sort algorithm from the pseudo code shown in the lectures.

2. Implement the Shell sort algorithm.

3. Implement the Counting sort algorithm.


### Chapter 9
1. Implement ascending heap (the node at the root is smallest). Make sure that all  
operations(insert/update/delete) work correctly.


### Chapter 10
1. Create a new HashTable class. Implement the hash table data structure using open 
addressing (quadratic probing). Think about, why do we need to override the hashcode 
method in java, in case one wants to use custom objects to be used as keys to a hash table. 
You can call the hashcode method to get the int rep of the object, and then call the hash 
function on that integer. After completing the above exercise, put some records in your hash 
table and see (using a debugger), how the underlying array data structure looks like.