# from array
## 2 pass 
first create then connect
```python
array = [1,2,3,4,5]

listnode = [ListNode(i) for i in array]

for i, node in enumerate(listnode):

if i == len(listnode) - 1:

node.next = None

else:

node.next = listnode[i+1]

  

sol = Solution()

sol.reorderList(head = listnode[0])
```

## 1 pass
```python
array = [1,2,3,4,5]

dummy = ListNode(0)
curr = dummy

for val in array:
    curr.next = ListNode(val)
    curr = curr.next

head = dummy.next

sol = Solution()
sol.reorderList(head)
```

