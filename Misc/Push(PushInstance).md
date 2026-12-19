# Push (PushInstance)
tìm string `InvalidInstance` xref đầu và decompile kéo lên trên tìm
```c
if ( v14 != 0 && v4 != 0 )
    {
      v15 = *(_BYTE *)(a1 + 2);
      if ( (v15 & 4) != 0 )
      {
        v16 = *(_QWORD *)(a1 + 32);
        *(_BYTE *)(a1 + 2) = v15 & 0xFB;
        *(_QWORD *)(a1 + 96) = *(_QWORD *)(v16 + 40);
        *(_QWORD *)(v16 + 40) = a1;
      }
      if ( (unsigned __int64)(*(_QWORD *)(a1 + 24) + 16LL) > *(_QWORD *)(*(_QWORD *)(a1 + 64) + 16LL)
        && (unsigned int)sub_1424C1280(a1, a2: 1) == 0 )
      {
        goto LABEL_62;
      }
      v17 = (_QWORD *)sub_1424C10D0(a1, a2: 4294957296LL);
      *(_OWORD *)*(_QWORD *)(a1 + 24) = *(_OWORD *)sub_14254F770(a1: *v17, a2: sub_141FFD560, a3: 0); <--- Push
      *(_QWORD *)(a1 + 24) += 16LL;
      v18 = *(_BYTE *)(a1 + 2);
      if ( (v18 & 4) != 0 )
      {
        v19 = *(_QWORD *)(a1 + 32);
        *(_BYTE *)(a1 + 2) = v18 & 0xFB;
        *(_QWORD *)(a1 + 96) = *(_QWORD *)(v19 + 40);
        *(_QWORD *)(v19 + 40) = a1;
      }

```
vậy sub_141FFD560 bỏ `sub_14` là push
