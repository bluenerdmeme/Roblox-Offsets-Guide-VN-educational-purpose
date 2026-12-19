Tìm string `new overlap in different world` xref đầu compile string ta được:
```c
        if ( v55 == 0 || v54 == 0 || *(_QWORD *)(v55 + 512) != *(_QWORD *)(v54 + 512) )
          sub_144FAF8B0(a1: "new overlap in different world", a2: &Source);
        if ( (unsigned __int8)sub_1415C2520(a1: v55, a2: v54, a3: 0) == 0 )
          sub_14155F470(a1: *(_QWORD *)(v55 + 512), a2: v55, a3: v54, a4: 0, a5: 0); <----- nè 
        goto LABEL_76;
      }
LABEL_77:
```


và offsets sẽ nằm ở `sub` thứ hai(tức là `sub_14155F470`) và bỏ `sub_14` đi nhé =))
