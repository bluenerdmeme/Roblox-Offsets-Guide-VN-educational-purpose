# print
tìm string `Current identity is %d`
Xref đầu ta compile string và được 
```C
  sub_141DA7620();
  if ( (_DWORD)v8 == 5 && *((_QWORD *)&v8 + 1) != 0 )
    sub_141DA7620();  <---- đây là offsets =)))
  return 0;
```
`sub_141DA7620` chính là offsets tuy nhiên 0x1DA7620 mới là đúng nhưng các ông hãy bỏ sub_14 đi =))
