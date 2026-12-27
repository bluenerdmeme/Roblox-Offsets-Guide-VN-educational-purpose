# OpcodeLookupTable
ta tìm string `%s%.*s` xref đầu và compile string ta có:
```c
        v217 = *(unsigned int **)(v212 + 80);
        if ( v217 < &v217[(int)v205] )
        {
          do
          {
            v218 = *v217 & 0xFFFFFF00 | (unsigned __int8)byte_77E8920[(_QWORD)_ImageBase + (unsigned __int8)*v217];  <- this line the byte is the # OpcodeLookupTable
            *v217 = v218;
            v217 += (int)sub_24E4350((unsigned __int8)byte_77EBEA0[(_QWORD)_ImageBase + (unsigned __int8)v218]);
          }
          while ( (unsigned __int64)v217 < *(_QWORD *)(v212 + 80) + 4LL * *(int *)(v212 + 176) );
          v2 = a1;
          v217 = *(unsigned int **)(v212 + 80);
        }

```
vậy `byte_77E8920` là offsets (bỏ `byte_14`)
