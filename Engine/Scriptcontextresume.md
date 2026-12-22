# Scriptcontextresume
tìm string `Invalid Facet Access` hoặc `The schema may only be set once.` (dài hơn với lại các ông phải kéo lên trên)
xref đầu và decompile string trên ta thấy gần đó có phần:

```c
   sub_144FAF870(a1: 0, a2: "Invalid Facet Access");
      sub_1420EC530(a1: v15 + 2680, a2: v48, a3: &v38, a4: v42);     <----- đây
```
`sub_1420EC530` là offsets (loại bỏ `sub_14`)
