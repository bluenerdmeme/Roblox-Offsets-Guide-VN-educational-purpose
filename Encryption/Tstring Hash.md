tìm string:
`string length overflow`
xref có tận 7 chỗ (nhiều hàm bị inline hoặc copy hàm string):
sub_24D0A80, sub_24F8140, sub_2504CA0, sub_2511E10, sub_253D0C0, sub_2547700, sub_2558790

chọn hàm có đoạn tạo TString + bảng hash là `sub_2558790` (hoặc `sub_2547700`, 2 hàm gần như giống nhau)

lúc init TString (hash = 0):
```c
  2558a74: mov byte ptr [r14], 5          ; tt = LUA_TSTRING
  2558a85: lea rax, [r14+10h]             ; this = &ts->hash
  2558a89: mov dword ptr [rax], eax       ; S = this (V = 0)
```
lúc lookup trong string table:
```c
  2558f80: mov ecx, dword ptr [r9+10h]    ; S = ts->hash (đã encode)
  2558f84: lea rax, [r9+10h]              ; this
  2558f88: mov r8, qword ptr [r9+8]       ; ts->next
  2558f8c: sub ecx, eax                   ; V = S - this -> VMValue1
  2558f8e: movsxd rdx, ecx                ; hash thật
  2558f91: and rdx, r10                   ; & (tb->size - 1)
```
lúc store hash (newlstr):
```c
  2559257: lea eax, [rbx+10h]             ; this = &ts->hash (low 32)
  255925a: add eax, esi                   ; S = this + hash
  255925c: mov dword ptr [rbx+4], 8000FFFFh
  2559263: mov [rbx+10h], eax             ; lưu S
  2559266: mov [rbx+14h], edi             ; len
```
sub ecx, eax (V = S - this) với add eax, esi (S = this + hash) đều là VMValue1
=> TString + 0x10 (16) = hash (TSTRING_HASH_ENC = VMValue1)
* len nằm ở +0x14
