###Linked lists 
Linked lists are a straightforward data structure with hidden benefits and annoying limitations. Want to go backwards ? Nope. (There are doubly linked lists though) Want to see how long the list is? Order n.

But they occupy less memory, or rather they occupy memory that can be separated which makes it more useful. I don't know if this means a lot in today's world, but it's not a bad thing.

They have 
* O(1) (constant time) prepend 
* O(n) append (unless a pointer is kept to the end, in which case it can be O(1)).

* O(1) delete from the front
* O(n) delete from the tail, (unless a pointer is kept to the tail, in which case it can be O(1)).

These O(1) operations can be super powerful for applications where we insert or remove data often.

Arrays have a paltry O(n) insertion and deletion by comparison.
But arrays have O(1) read from a given index.