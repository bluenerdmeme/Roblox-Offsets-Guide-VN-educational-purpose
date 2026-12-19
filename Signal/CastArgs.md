# CastArgs
Ta tìm string `Argument %d missing or nil`
Xref đầu và compile string đó và kéo lên trên top ta được
```c
 v20 = a1;
  if ( a5 >= 1 )
  {
    v8 = a3 + 1;
    v21[0] = sub_1407F4530();
    memset(&v21[1], 0, 72);
    v17 = 0;
    v18 = 0;
    v19 = 0;
    LOBYTE(v9) = 1;
    v10 = sub_141F67170(a1: a2, a2: v8, a3: v21, a4: v9, a5: &v17);      <----- castargs ở đây nhé =))
    v11 = v17;
    if ( (_QWORD)v17 != 0 )
    {
      v12 = v17;
      if ( (((_QWORD)v18 - (_QWORD)v17) & 0xFFFFFFFFFFFFFFF0uLL) >= 0x1000 )
      {
        v11 = *(_QWORD *)(v17 - 8);
        v12 = v17 - v11;
        if ( (unsigned __int64)(v17 - v11 - 8) > 0x1F )
          sub_146523860();
      }
      sub_144F92FE0(a1: v11, a2: v12);
    }
```

    tại đây `sub_141F67170` là CastArgs và bỏ sub_14 đi
