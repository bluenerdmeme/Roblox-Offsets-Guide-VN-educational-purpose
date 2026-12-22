# IsCoreScripts
tìm string `Cannot require a non-RobloxScript module from a RobloxScript`
xref đầu và hướng mắt lên chút ta sẽ thấy phần:
```c
      if ( (*(_BYTE *)(v165 + 304) & 1) == 0 )    <---- Đây nhé
        sub_144FB2750(a1: "Cannot require a non-RobloxScript module from a RobloxScript");
    }
    else if ( (*(_BYTE *)(v165 + 304) & 1) != 0 )
```
ta thấy phần `v165 + 304` với `304` là offsets nhưng các ông cần đổi từ `dec` sang `hex` bằng cách dùng máy tính hoặc bấm vào số `304` chuột phải và nhấn hexhexademical
nó sẽ ra ví dụ ở đây là `304 ----> 0x103`
