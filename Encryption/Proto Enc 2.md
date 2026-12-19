# 7. PROTO_DEBUGINSN_ENC
# 8. PROTO_TYPEINFO_ENC
# 9. PROTO_USERDATA_ENC

Big note 🤯 : 3 field này ko thấy store trong luau_load (`sub_24E5380`) đâu nên ta phải mò qua mấy hàm khác:
  `sub_25518F0` = luaF_newproto   (lúc tạo Proto, set NULL cho mấy field bị wrap)
  `sub_25527C0` = luaF_freeproto  (lúc free Proto, đọc field ra để free)
  `sub_20095C0` = hàm set userdata cho Proto (để coi mode của +0x70)
  `sub_2009670` = hàm capability check (đọc p->userdata)

### bước 1: coi luaF_newproto (`sub_25518F0`)

kéo xuống gần cuối hàm ta thấy nó set NULL hết đám field bị wrap:

```c
  2551a3e: lea rax, [rbx+20h]     ; +0x20 = this
  2551a42: mov [rax], rax
  2551a45: lea rax, [rbx+30h]     ; +0x30 = this
  2551a49: mov [rax], rax
  2551a4c: lea rax, [rbx+78h]     ; +0x78 = this
  2551a50: mov [rax], rax
  2551a53: lea rax, [rbx+88h]     ; +0x88 = this
  2551a5a: mov [rax], rax
  2551a5d: lea rax, [rbx+68h]     ; +0x68 = this
  2551a61: mov [rax], rax
  2551a64: lea rax, [rbx+40h]     ; +0x40 = -this
  2551a68: neg rax
  2551a6f: mov [rbx+40h], rax
  2551a73: lea rax, [rbx+90h]     ; +0x90 = -this  <-- lạ
  2551a7a: neg rax
  2551a81: mov [rbx+90h], rax
  2551a88: lea rax, [rbx+80h]     ; +0x80 = -this  <-- lạ
  2551a8f: neg rax
  2551a96: mov [rbx+80h], rax
  2551a9d: lea rax, [rbx+70h]     ; +0x70 = this   <-- lạ
  2551aa1: mov [rax], rax
```

giải thích tại sao nhìn vô đây biết đc VMValue:
lúc này field chưa có giá trị gì hết nên V = 0, thay V = 0 vô cthức
```c
  VMValue1: S = V + this = this
  VMValue2: S = this - V = this
  VMValue3: S = V ^ this = this
  VMValue4: S = V - this = -this
```
=> cái nào bị set = `-this` (có `neg rax`) thì chắc chắn là VMValue4: ở đây là +0x40, +0x90, +0x80
=> cái nào set = `this` thì là 1 trong 3 mode VMValue1/2/3: ở đây là +0x70
=> giờ chỉ còn lạ 2 field +0x90 với +0x80 (đều VMValue4), phải coi luaF_freeproto để biết nó là field gì

### bước 2: coi luaF_freeproto (`sub_25527C0`)

trong hàm này nó free Proto theo thứ tự như này:

```c
  25527eb: freearray([p+50], sizecode [p+0xB0], Instruction)   -> code
  2552804: freearray([p+18], sizep   [p+0xB4], Proto*)         -> p
  2552820: freearray([p+48], sizek   [p+0xA4], TValue)         -> k
  255283c: lineinfo  [p+20], size [p+0xA8]     (VMValue2)
  2552867: locvars   [p+78], size [p+9C] * 24  (VMValue1)
  255288e: upvalues  [p+88], size [p+B8] * 8   (VMValue1)
  25528b3: [p+90],    size [p+B0] * 1          (VMValue4)  <-- cần tìm
  25528e4: if ([p+8]) ecb.destroy(L, f)         -> execdata
  2552902: [p+80],    size [p+98] * 1          (VMValue4)  <-- cần tìm
  2552933: [p+C0],    size [p+C8] * 16         (plain, feedbackvec)
  2552952: luaM_freegco(L, p, 0xF0, ...)
```

source Luau của luaF_freeproto free theo thứ tự y vậy:
```c
  freearray(code, sizecode, Instruction)
  freearray(p, sizep, Proto*)
  freearray(k, sizek, TValue)
  if (lineinfo) freearray(lineinfo, sizelineinfo, uint8_t)
  freearray(locvars, sizelocvars, LocVar)
  freearray(upvalues, sizeupvalues, TString*)
  if (debuginsn) freearray(debuginsn, sizecode, uint8_t)      <-- đây
  if (execdata) L->global->ecb.destroy(L, f)
  if (typeinfo) freearray(typeinfo, sizetypeinfo, uint8_t)    <-- đây
  if (feedbackvec) freearray(feedbackvec, feedbackvecsize, FeedbackVectorSlot)
```

so vô là ra liền:
- cái free ngay TRƯỚC execdata, size = sizecode (+0xB0) -> debuginsn -> ở +0x90
- cái free ngay SAU execdata, size = sizetypeinfo (+0x98) -> typeinfo -> ở +0x80

## 7. PROTO_DEBUGINSN_ENC

field ở Proto + 0x90. asm lúc free nó trong `sub_25527C0`:
```asm
  25528b3: mov rcx, [rbx+90h]     ; S
  25528ba: lea rax, [rbx+90h]     ; this = &debuginsn
  25528c1: add rax, rcx           ; V = this + S
  25528c4: jz short loc_25528E4   ; V = 0 thì khỏi free
  25528c6: movsxd r8, dword ptr [rbx+0B0h]   ; size = sizecode
  25528cd: lea rdx, [rbx+90h]
  25528d9: add rdx, rcx           ; ptr = this + S
  25528df: call sub_254CCC0
```
`add rax, rcx` = this + S -> V = S + this -> VMValue4 (đúng y như lúc newproto set -this)
=> Proto + 0x90 = debuginsn, PROTO_DEBUGINSN_ENC = VMValue4

## 8. PROTO_TYPEINFO_ENC

field ở Proto + 0x80, asm lúc free trong `sub_25527C0`:
```c
  2552902: mov rcx, [rbx+80h]     ; S
  2552909: lea rax, [rbx+80h]     ; this = &typeinfo
  2552910: add rax, rcx           ; V = this + S
  2552913: jz short loc_2552933   ; V = 0 thì khỏi free
  2552915: movsxd r8, dword ptr [rbx+98h]    ; size = sizetypeinfo
  255291c: lea rdx, [rbx+80h]
  2552928: add rdx, rcx           ; ptr = this + S
  255292e: call sub_254CCC0
```
cũng `add rax, rcx` = this + S -> VMValue4
=> Proto + 0x80 = typeinfo, PROTO_TYPEINFO_ENC = VMValue4

## 9. PROTO_USERDATA_ENC

còn lại +0x70 là userdata (lúc newproto nó set = this nên mới biết nó là 1 trong 3 mode VMValue1/2/3).
để biết chắc mode nào thì kiếm hàm có đụng tới p->userdata thiệt (ko phải hàm copy nhé, hàm copy thì VMValue1 với VMValue2 đều ra cùng 1 công thức nên nhìn vô ko phân biệt đc =)))

trong binary có hàm `sub_20095C0` - hàm này set capabilities (userdata) cho 1 Proto rồi đệ quy xuống hết proto con:
```c
  20095c0: mov [rsp+10h], rbx
  20095c5: mov [rsp+18h], rbp
  20095ca: push rsi
  20095cb: sub rsp, 20h
  20095cf: lea rax, [rcx+70h]     ; this = &p->userdata
  20095d3: xor ebx, ebx
  20095d5: sub rax, rdx           ; S = this - V (rdx = userdata truyền vô)
  20095d8: mov rbp, rdx
  20095db: mov [rcx+70h], rax     ; lưu S
  20095df: mov rsi, rcx
  20095e2: cmp dword ptr [rcx+0B4h], ebx   ; sizep
  20095e8: jle short loc_2009623
  ...
  2009600: mov rcx, [rsi+18h]     ; p->p (array proto con)
  2009604: mov rdx, rbp
  2009607: mov rcx, [rdi+rcx]
  200960b: call sub_20095C0       ; đệ quy
  2009610: inc ebx
  2009612: lea rdi, [rdi+8]
  2009616: cmp ebx, dword ptr [rsi+0B4h]
  200961c: jl short loc_2009600
```
`sub rax, rdx` (S = this - V) -> VMValue2
=> Proto + 0x70 = userdata, PROTO_USERDATA_ENC = VMValue2

check chéo với hàm capability check `sub_2009670` (đọc p->userdata ra xài):
```c
  2009670: mov rax, [rcx+10h]
  2009674: mov r8, [rcx+80h]           ; base_ci
  200967b: mov r9, [rax+80h]
  2009682: mov rax, [rcx+40h]          ; ci
  2009686: cmp rax, r8
  2009689: jbe short loc_20096BD
  ...
  2009695: mov rdx, [rcx]              ; cl = closure
  2009698: cmp byte ptr [rdx+5], 0     ; isC ?
  200969c: je short loc_20096A4
  ...
  20096a4: mov rdx, [rdx+18h]          ; cl->l.p (Proto*)
  20096a8: lea rcx, [rip+0x72c36f1]
  20096af: add rdx, 70h                ; this = &p->userdata
  20096b3: sub rdx, [rdx]              ; V = this - S -> VMValue2
  20096b6: cmovne rcx, rdx
  20096ba: and r9, [rcx]
```
`sub rdx, [rdx]` = this - S -> VMValue2, khớp với lúc store
