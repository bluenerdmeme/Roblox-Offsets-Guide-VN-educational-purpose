### vì hai offsets này ở cùng một chỗ :>
# FireRightMouseClick
tìm string `[FLog::DragDetectorLog] DragDetector::updateMouseState LeftMouseUp`
xref đầu và compile string trên ta được một đống code rất to nên là ta kéo lên trên cùng
ta đi tìm:
```c
        else if ( a3 == 2 )
        {
          *(_BYTE *)(a1 + 305) = 1;
        }
        else if ( a3 == 3 && *(_BYTE *)(a1 + 305) != 0 )
        {
          sub_1447304B0(a1, a2: v25, a3: a4);
        }
  ```
  với `sub_1447304B0` là offsets và bỏ `sub_14` đi
  # Firemouseclick
  vẫn là cùng chỗ trên t nhìn lên trên ta có:
  ```c
          if ( a3 == 1 )
        {
          if ( *(_BYTE *)(a1 + 304) != 0 )
            sub_144730310(a1, a2: v25, a3: a4); <-------- đây
          *(_BYTE *)(a1 + 304) = 0;
          v26 = v62;
          if ( v62 != 0 )
          {
            *(_QWORD *)v62 = 0;
            v27 = *(_QWORD *)(v26 + 8);
            *(_QWORD *)(v26 + 8) = 0;
            if ( v27 != 0 )
              sub_140751F50(a1: v27);
          }
        }
```
với `sub_144730310` là offsets (bỏ `sub_14` pls)
