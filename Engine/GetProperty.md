# GetProperty
tìm string 'Unable to query property {}. It is not scriptable'
xref đầu và decompile string rồi sau đó ta thấy
```c
  sub_141DEADA0(a1: v4 + 488, a2: &v38, a3: Buf2, a4: 0);   <------- đây là offset GetProperty
  if ( BYTE4(v38) != 0 )
    return 0;
  v6 = *(_QWORD *)(v4 + 520)
     + 16LL * (unsigned int)(*(_DWORD *)(v4 + 496) & *(_DWORD *)(*(_QWORD *)(v4 + 512) + 4LL * (unsigned int)v38));
  if ( v6 == 0 || *(_DWORD *)(v6 + 8) != 0 )
    return 0;
  v7 = *(_QWORD *)v6;
  if ( (*(_DWORD *)(v7 + 180) & 0x10) == 0 )
  {
    Buf2[0] = (void *)sub_14076DA10(a1: *(_QWORD *)(v7 + 8));
    sub_141DED340(a1: "Unable to query property {}. It is not scriptable", a2: Buf2);   <------- ae đang ở đây
```
vậy `sub_141DEADA0` là GetProperty (bỏ sub_14)
