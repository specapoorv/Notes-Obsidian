`[ expression   for item in iterable ]`
`[ value_if_true if condition else value_if_false for item in iterable ]`
`{ key_expr: value_expr for item in iterable }`

```python
marks = {
    "A": 90,
    "B": 40,
    "C": 75
}

passed = [name for name, m in marks.items() if m >= 50]

[x for x in range(10) if x % 2 == 0]
["even" if x % 2 == 0 else "odd" for x in range(5)]
```

```python
map = {'A':'T', 'T':'A', 'G':'C', 'C':'G'}

#normally we would have done this

# for char in dna_input:

# dna_complement.append(map[char])

dna_complement = [map[char] for char in dna_input]
```


how to do 2 loops
result = []
for i in range(3):
    for j in range(2):
        result.append((i, j))

`result = [(i, j) for i in range(3) for j in range(2)]`

```python
[ expression 
  for outer_loop
  for inner_loop ]
```
```
[ expression for outer_loop for inner_loop if condition ]

if we have if else both then 
modified_list = [char for word in input_word_list for char in word if char not in vowels]




```
```python
modified_list = [char for word in input_word_list for char in word if char not in vowels]

# now this will give list of char and will mix all words, if we want to remove for each word the vowels then we need to add list comprehension inside expression

modified_list = [
    "".join(char for char in word if char not in vowels)
    for word in input_word_list
]
```


