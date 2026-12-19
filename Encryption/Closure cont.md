tìm string:
`cannot run finalizers from a wrapped coroutine`
xref đầu -> 0x2542D91 trong `sub_2542B10` (auxwrapcont)

xem xrefs tới `sub_2542B10` ta thấy 0x254350B -> lea r8, sub_2542B10
nằm trong `sub_2543350` (luaB_cowrap, chỗ push closure với continuation)
```asm
  2543520: mov byte ptr [rdi], 7        ; tt = LUA_TFUNCTION
  2543529: lea rcx, [rdi+20h]           ; this = &cl->c.cont
  2543531: sub rcx, r8                  ; S = this - V (V = auxwrapcont)
  2543537: lea rax, sub_2542AD0         ; c.f = auxwrap (stored plain)
  254353e: mov [rdi+20h], rcx           ; lưu c.cont (đã encode)
  2543542: mov [rdi+28h], rax           ; c.f
```
S = this - V -> VMValue2
=> Closure + 0x20 = c.cont (CLOSURE_CONT_ENC = VMValue2)

check chéo lúc VM gọi continuation (`sub_24CA2A0` = luaD_precall):
```asm
  24ca2ff: lea rax, [rcx+20h]           ; this = &cl->c.cont
  24ca303: sub rax, qword ptr [rax]     ; V = this - S -> đúng VMValue2
  24ca30b: call qword ptr [rip+...]     ; call cl->c.cont(L, 0)
```
