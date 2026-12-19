# Big note 🤯 : mấy ông nhớ dựa vào readme.md nhé và 1-6 nó từ luau_load
# 3 cái cuối thì k store từ luau_load nên ta sẽ dùng cách khác chính là mò từ luaF_newproto (sub_25518F0) rồi soi luaF_freeproto


# 1. PROTO_SOURCE_ENC

tìm string:
`%s: bytecode version mismatch (expected [%d..%d], got %d)`
xref đầu -> 0x24E549A
decompile -> sub_24E5380 (luau_load)

trong đó `sub_25518F0` chính là luaF_newproto. gọi ở `0x24E6A5F`:
```c
  v176 = sub_25518F0(*(_QWORD *)&v2);
  v552 = v176;
  *(_QWORD *)(v176 + 104) = v555 ^ (v176 + 104);
  *(_DWORD *)(v176 + 172) = v558;

  *(v176 + 104) = v555 ^ (v176 + 104)
```
=> Proto + 0x68 (104) = source
  ta có thể thấy nó là dạng store kiểu V ^ this  -> source enc = VMValue3
asm của 0x24E6A6C
``` asm
  24e6a6c: lea rcx, [rax+68h]
  24e6a70: xor rcx, [rbp+550h+var_5D0]
  24e6a74: mov [rax+68h], rcx
```
# 2. PROTO_DEBUGNAME_ENC
kéo tít xuống dưới, trong vòng lặp load từng proto:
``` asm
  *(v432 + 64) = sub_24E4770(...) - (v432 + 64);
```
=> Proto + 0x40 (64) = debugname 
  ta có thể thấy nó là dạng S = V - this -> V = S + this -> debug enc = VMValue4
asm (0x24E930B) :
```  24e9306: call sub_24E4770
  24e930b: lea rcx, [r15+40h]
  24e930f: sub rax, rcx
  24e9312: mov [rcx], rax
```

# 3. PROTO_LINEINFO_ENC
vẫn đoạn dưới, tìm phần lineinfo:
``` asm
  24e9418: lea r10, [rax+20h]
  24e941c: mov rcx, r10
  24e941f: sub rcx, rsi
  24e9422: mov [r10], rcx
  24e9425: mov [rax+0A8h], r15d
```
=> Proto + 0x20 = lineinfo (size ở +0xA8)
   S = this - V -> V = this - S -> lineinfo enc = VMValue2

# 4. PROTO_ABSLINEINFO_ENC

ngay dưới lineinfo luôn, nó là con trỏ derived từ lineinfo:
```asm
  24e9437: lea rcx, [r15+20h]     ; &lineinfo
  24e943b: add rcx, rax           ; + (buffer + offset)
  24e943e: lea rax, [r15+30h]     ; this = &abslineinfo
  24e9442: sub rax, rcx           ; S = this - V
  24e9445: mov [r15+30h], rax
```
=> Proto + 0x30 = abslineinfo
   S = this - V -> abslineinfo = VMValue2
* note cho abslineinfo nó chỉ free chung vùng vs lineinfo ( k free riêng)

# 5. PROTO_LOCVARS_ENC

kéo xuống dưới nữa:
```asm
  24e95b3: lea rbx, [r15+78h]     ; this = &locvars
  24e95b7: lea rax, [r14+rbx]     ; S = V + this
  24e95bb: mov [rbx], rax
  24e95be: mov [r15+9Ch], edi     ; sizelocvars
```
=> Proto + 0x78 = locvars (size ở +0x9C)
   S = V + this -> PROTO_LOCVARS_ENC = VMValue1

# 6. PROTO_UPVALUES_ENC
ngay dưới locvars ta:
```asm
  24e976d: lea rbx, [r15+88h]
  24e9774: lea rax, [r14+rbx]
  24e9778: mov [rbx], rax
  24e977b: mov [r15+0B8h], edi    ; sizeupvalues
```
=> Proto + 0x88 = upvalues (size ở +0xB8)
   S = V + this -> PROTO_UPVALUES_ENC = VMValue1
