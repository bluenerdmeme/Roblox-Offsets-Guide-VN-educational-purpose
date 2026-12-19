tìm string `stack overflow`
xref đầu cà compile string đó tại đây ta thấy:
```c
LABEL_62:
  sub_1425697F0(a1, a2: "stack overflow");
  sub_1424C53D0(a1);
}
```
ta nháy chuột 2 lần vào phần thứ hai (ví dụ ở đây là `sub_1424C53D0`) ta lại có:
```c
void __fastcall __noreturn sub_1424C53D0(__int64 a1)
{
  sub_1424C71D0(a1, a2: 2);
}
```
với `sub_1424C71D0` là offsets LuaD_Throw (bỏ sub_14 đi =)))))
