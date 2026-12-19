# OpcodeLookupTable
ta tìm string `%s%.*s` xref đầu và compile string ta có:
```c
v217 = *(unsigned int **)(v212 + 80);
        if ( v217 < &v217[(int)v205] )
        {
          do
          {
            v218 = *v217 & 0xFFFFFF00 | byte_1477E8940[(unsigned __int8)*v217];      <------ đây nha
            *v217 = v218;
            v217 += (int)sub_1424E3CC0(a1: byte_1477EBEB0[(unsigned __int8)v218]);
          }
          while ( (unsigned __int64)v217 < *(_QWORD *)(v212 + 80) + 4LL * *(int *)(v212 + 176) );
          v2 = *(double *)&a1;
          v217 = *(unsigned int **)(v212 + 80);
        }

```
vậy `byte_1477E8940` là offsets (bỏ `byte_14`)
