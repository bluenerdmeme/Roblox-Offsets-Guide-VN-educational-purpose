# IdentityPtr
tìm string `Current identity is %d`
xref đầu và compile string rồi sau đó kéo lên trên cùng ta được:
```c
__int64 __fastcall sub_1421A3F40(__int64 a1)
{
  __int64 v2; // rax
  __int128 v3; // xmm0
  char v4; // al
  __int64 v5; // rcx
  __int64 v6; // rdx
  __int128 v8; // [rsp+20h] [rbp-28h]

  v2 = sub_140008840(a1: qword_148A92608, a2: 1);      <----- tại đây nha son 
```
vậy `qword_148A92608` là offsets (bỏ `qword_14`)
