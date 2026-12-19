tìm string:
`cannot resume dead coroutine`
xref đầu -> 0x24CABE5 trong `sub_24CA3F0`

trong hàm đó soi đoạn check stack:
```asm
  24ca74e: lea r14, [rbx+48h]           ; this = &L->stacksize
  24ca752: mov eax, r14d                ; low32(this)
  24ca755: xor eax, dword ptr [r14]     ; V = S ^ this -> VMValue3
  24ca758: cmp edx, eax                 ; so sánh với size cần
  24ca75a: jg short loc_24CA766
  24ca75c: mov eax, r14d
  24ca75f: xor eax, dword ptr [r14]
```
ngó thêm lúc init thread (`sub_24CD5B0`, 0x24CD70C) cho chắc:
```asm
  24cd70c: lea rcx, [rbp+48h]
  24cd710: mov eax, ecx                 ; this (low 32)
  24cd712: xor eax, 2Dh                 ; S = this ^ 0x2D (LUA_MINSTACK=45)
  24cd715: mov [rcx], eax
```
xor với chính &field -> VMValue3
=> lua_State + 0x48 = stacksize (LSTATE_STACKSIZE_ENC = VMValue3)
