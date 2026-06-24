### genomic sequence assembly
In sequencing, you might find a new "read" that fits right in the middle of a 10,000-base sequence.

- **The Array Problem:** To insert in the middle of an array, you have to shift every single base after it one spot to the right.
    
- **The Linked List Solution:** Using your `insert` logic (the value swap and pointer change), you can drop a new fragment into the middle in **constant time ($O(1)$)**, regardless of how long the sequence is.

### Adjacency Lists (Sparse Graphs)

In a protein-protein interaction network, a single protein might only interact with 3 or 4 others, even though there are thousands of proteins in the cell.

- **Memory Efficiency:** If you used a matrix (like the one we used for SCCs), you'd have a giant grid of mostly zeros.
    
- **The Linked List Solution:** You only create a `Node` when a connection actually exists. If Protein A doesn't interact with Protein B, there is simply no node for it in A's list.
### 3. Sparse Matrices

In bioinformatics, you often deal with matrices where 99% of the entries are zero (like gene expression data across thousands of cells).

- **The Linked List Solution:** Instead of a 2D array, you store each row as a linked list. Each node contains a `(column_index, value)` pair. If a value is zero, you just don't create a node. This saves massive amounts of RAM when running high-intensity simulations.