# Enc

# 1. Cách phân biệt các enc từ 1 - 4
```c
  *(_QWORD *)(a1 + off) - (a1 + off)     -> VMValue1   (storage - &field)
  (a1 + off) - *(_QWORD *)(a1 + off)     -> VMValue2   (&field - storage)
  *(_DWORD *)(a1 + off) ^ (a1 + off)     -> VMValue3   (xor)
  *(_QWORD *)(a1 + off) + (a1 + off)     -> VMValue4   (add)
```
decode ( đọc từ storage ra value)

```
  VMValue1 : V = S - this        (store: S = V + this)
  VMValue2 : V = this - S        (store: S = this - V)
  VMValue3 : V = S ^ this        (store: S = V ^ this)
  VMValue4 : V = S + this        (store: S = V - this)
```

và mấy og làm dumper đừng hardcoded nhé nó mà update là sai tùm lum hết =))
( và enc docs là  cho version-c1f9d027352b4852)
