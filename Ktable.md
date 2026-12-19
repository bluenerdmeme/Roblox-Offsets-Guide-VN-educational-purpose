# Ktable
Tìm string `Trying to call method on object of type: ``%s`` with incorrect arguments`
ở xref đầu ta decompile string trên kéo xuống dưới ta được:
```c
  if ( v3 == -24 )
LABEL_11:
    sub_144FB2750(a1: "Trying to call method on object of type: `%s` with incorrect arguments.");
  if ( v6 < 0
    || (v9 = qword_148A62940[v6], (v8 = (void (__fastcall **)(__int64))sub_140BB4070(a1: a3, a2: &v9)) == nullptr) )
  {
    sub_144FB2750(a1: "%s is not a valid member of %s");
  }
  (*v8)(a1);
}
```
```qword_148A62940``` chính là Ktable offsets nhưng bỏ sub_14
