tìm string:
`cannot change a protected metatable`
xref đầu -> 0x25130C4 trong `sub_2512EE0` (setmetatable của base lib)

coi nhánh userdata (tt == 8):
```c
  2512feb: cmp eax, 8
  2512fee: je 0x2513001
  ...
  2513001: mov rcx, qword ptr [rdi]   ; u = uvalue(slot)
  2513004: add rcx, 8                 ; this = &u->metatable
  2513008: lea rax, [rcx+rdx]         ; S = this + V (rdx = metatable mới)
  251300c: mov qword ptr [rcx], rax   ; lưu S
```
lea rax, [rcx+rdx] = this + V -> VMValue1
=> Udata + 0x08 (8) = metatable (UDATA_META_ENC = VMValue1)
