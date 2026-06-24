```python
f = open("example.txt", "r")  # read mode

- `"r"` → read (default)
- `"w"` → write (overwrites file)
- `"a"` → append
- `"x"` → create (fails if file exists)
- `"b"` → binary mode (e.g., images)
- `"t"` → text mode (default)
  
```

![[Pasted image 20260325150304.png]]

after opening with `with` we can do these stuff

|Method|What it does|Example|
|---|---|---|
|`f.read(size=-1)`|Reads entire file (or `size` chars/bytes)|`f.read()`|
|`f.readline()`|Reads one line|`f.readline()`|
|`f.readlines()`|Reads all lines → list|`f.readlines()`|
|`f.write(string)`|Writes a string|`f.write("Hello\n")`|
|`f.writelines(iterable)`|Writes multiple strings (no newline auto-added)|`f.writelines(["A\n","B\n"])`|
|`f.seek(offset)`|Move cursor to position|`f.seek(0)`|
|`f.tell()`|Get current cursor position|`f.tell()`|
|`f.flush()`|Force write buffer to disk|`f.flush()`|
|`f.close()`|Closes file|`f.close()`|

