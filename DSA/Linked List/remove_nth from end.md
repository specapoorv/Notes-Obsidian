## solution with subtle problem
```python
# Definition for singly-linked list.
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class Solution:
    def removeNthFromEnd(self, head: ListNode, n: int) -> ListNode:
        fast = head
        slow = head

        for _ in range(n+1):
            fast = fast.next
        
        while fast:
            fast = fast.next
            slow = slow.next
        
        print(slow.val)#after this we have to remove
        to_remove = slow.next
        next = to_remove.next
        slow.next = next
        print(slow.next.val)



        
array = [1,2,3,4,5]
listnode = [ListNode(i) for i in array]
for i, node in enumerate(listnode):
    if i == len(listnode) - 1:
        node.next = None
    else:
        node.next = listnode[i+1]

sol = Solution()
sol.removeNthFromEnd(head = listnode[0], n = 2)

# head = listnode[0]
# while head:
#     print(head.val)
#     head = head.next
```

problem is in this is n = len(list) then theres no n+1 

correct way to do this is this 

```python
dummy = ListNode(0)
dummy.next = head

fast = dummy
slow = dummy
```

then just return dummy.next at the end
instead of head

![[Pasted image 20260329155230.png]]
