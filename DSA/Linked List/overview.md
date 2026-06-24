## Class LinkedList
```python
class Node:
    def __init__(self, initval=None):
        self.value = initval
        self.next = None

    def isempty(self):
        """Checks if the current node is the 'empty list' placeholder."""
        return self.value == None

    def append(self, v):
        """Recursive append: travels to the end of the chain to add a node."""
        if self.isempty():
            self.value = v
        elif self.next == None:
            # We reached the last node, attach the new one here
            self.next = Node(v)
        else:
            # Keep moving down the chain
            self.next.append(v)

    def appendi(self, v):
        """Iterative append: uses a loop to avoid recursion depth issues."""
        if self.isempty():
            self.value = v
            return
        temp = self
        # Walk until temp is the last node
        while temp.next != None:
            temp = temp.next
        temp.next = Node(v)

    def insert(self, v):
        """Inserts at the head using the 'Value Swap' trick."""
        if self.isempty():
            self.value = v
            return
        # 1. Create a new node
        newnode = Node(v)
        # 2. Swap values: current head gets new value, newnode gets old head value
        (self.value, newnode.value) = (newnode.value, self.value)
        # 3. Stitch pointers: head points to newnode, newnode points to old tail
        (self.next, newnode.next) = (newnode, self.next)

    def delete(self, v):
        """Iterative delete: searches for the first occurrence of v."""
        if self.isempty():
            return
        
        # Case 1: The value to delete is at the head
        if self.value == v:
            if self.next == None:
                self.value = None # List becomes empty
            else:
                # Bypass the head by copying the next node's data
                self.value = self.next.value
                self.next = self.next.next
            return
            
        # Case 2: Search the rest of the list
        temp = self
        while temp.next != None:
            if temp.next.value == v:
                # Reach over the node to be deleted
                temp.next = temp.next.next
                return
            temp = temp.next

    def deleter(self, v):
        """Recursive delete: follows the chain until v is found."""
        if self.isempty():
            return
            
        if self.value == v:
            if self.next == None:
                self.value = None
            else:
                self.value = self.next.value
                self.next = self.next.next
            return
        else:
            # Recursively call delete on the next node
            if self.next != None:
                self.next.deleter(v)
                # Cleanup: if a recursive call emptied a node, bypass it
                if self.next.value == None:
                    self.next = self.next.next

    def __str__(self):
        """Converts the list structure into a readable string format."""
        selflist = []
        if self.value == None:
            return str(selflist)
        
        temp = self
        selflist.append(temp.value)
        while temp.next != None:
            temp = temp.next
            selflist.append(temp.value)
        return str(selflist)
```

if you dont understand deleter see this
![[Pasted image 20260505184954.png]]

