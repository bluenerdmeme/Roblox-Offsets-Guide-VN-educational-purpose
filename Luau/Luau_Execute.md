# Luau_Execute
Tìm string `iterate over`
chú ý xref thứ hai kéo lên trên các ông sẽ thấy một `sub` đang dùng `a1` bên trong `else` cụ thể là
```c
if ( *(_BYTE *)(a1 + 4) )
                sub_xxxxxx(a1); // bản singlestep (thông dụng nhất)
              else
                sub_yyyyyy(a1, v63, v39); // không phải singlestep 
```
quay lại ván cờ thực tế ta thấy:
```c
            else
            {
            ........ (dài vl)
              {
                v69 = *(_QWORD *)(a1 + 32);
                *(_BYTE *)(a1 + 2) = v67 & 0xFB;
                *(_QWORD *)(a1 + 96) = *(_QWORD *)(v69 + 40);
                *(_QWORD *)(v69 + 40) = a1;
              }
              v70 = *(_QWORD *)(a1 + 64) - *(_QWORD *)(a1 + 128);
              sub_1424F78A0(a1); <----- đây là singlestep (Luau_Execute)
              sub_1424CA260(a1, a2: v70 - 48); <----- không phải singlestep
              if ( v68 == 0 )
                *(_BYTE *)(a1 + 6) = 0;
            }
```
vậy ở đây `sub_1424F78A0` là luau_execute (bỏ sub_14)  
