


## vì cả ba offsets cùng nằm tại một vị trí nên ta tìm string
`Attempt to migrate WeakObjectRef across VM boundary`
# lua_checkstack
vẫn như cũ ta chọn xref đầu và compile string và kéo lên trên ta thu được:
```c
    if ( (unsigned __int64)(*(_QWORD *)(a2 + 24) + 16LL) <= *(_QWORD *)(*(_QWORD *)(a2 + 64) + 16LL)
      || (unsigned int)sub_1424C1280(a1: a2, a2: 1) != 0 )
    {
      result = *(_QWORD *)(a2 + 24);
      *(_DWORD *)(result + 12) = 0;
      goto LABEL_28;
    }
LABEL_29:
    sub_1425697F0(a1: a2, a2: "stack overflow");
    sub_1424C53D0(a1: a2);
```
tại đây `sub_1424C1280` là lua_checkstack bỏ sub_14 đi
# LuaH_DummyNode
  gần string   ```csub_144FB2750(a1: "Attempt to migrate WeakObjectRef across VM boundary");```
  ta kéo xuống dưới rồi tìm phần có `unk_xxxxxxxx` (unk đầu tiên)
ta có:
```c
  v12 = *(_QWORD *)v11;
  if ( (unsigned int)(v9 - 1) >= *(_DWORD *)(*(_QWORD *)v11 + 8LL) )
  {
    v14 = *(char **)(v12 + 32);
    if ( v14 == (char *)&unk_146C1B170 )
    {
```
`unk_146C1B170` chính là LuaH_Dummynode bỏ `unk_14` đi
# LuaO_NilObject
vẫn là khu vực gần luah_dummynode ta thấy ở dưới nó vẫn có `unk`(unk thứ hai) khác đây chính là
```c
LABEL_26:
      i = (double *)&unk_146C1B2B8;
    }
    else
```
với `unk_146C1B2B8` là luaO_Nilobject bỏ `unk_14` 

