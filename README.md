# My-first-repo
Python zero se seekhne ke liye ek simple repo.

## Python ki shuruaat (Zero se)
Yahaan hum bilkul basic se Python padhna shuru karenge. Har step par chhote example diye gaye hain.

### 1) Python install karo
- **Windows:** python.org se installer download karke install karo. Install ke time “Add Python to PATH” tick karna.
- **macOS:** `brew install python` (agar Homebrew hai).
- **Linux:** `sudo apt install python3` (Ubuntu/Debian).

Install check:
```bash
python --version
```

### 2) Pehla program
`hello.py` naam ki file banao aur ye likho:
```python
print("Hello, Python!")
```
Run karo:
```bash
python hello.py
```

### 3) Variables aur types
```python
name = "Aman"
age = 20
is_student = True
print(name, age, is_student)
```

### 4) Input lena
```python
name = input("Apna naam likho: ")
print("Namaste,", name)
```

### 5) If/else
```python
age = 18
if age >= 18:
    print("Adult")
else:
    print("Minor")
```

### 6) Loops
```python
for i in range(1, 6):
    print(i)
```

### 7) Functions
```python
def add(a, b):
    return a + b

print(add(2, 3))
```

## Aage kya?
- Nayi files banao aur upar wale topics ko practice karo.
- Har concept ka ek example banao aur run karke dekho.
- Jab ready ho, next topic: lists, dictionaries, aur files.
