# Reflection Types
tìm string `DockWidgetPluginGuiInfo` (phải đúng chữ viết hoa vì có 2 string giống nhau)
xref đầu compile và ta thu được
```c
const char *__fastcall sub_141ACDED0(int a1)
{
  const char *result; // rax

  switch ( a1 )
  {
    case 0:   <--- lưu ý các số của case
      result = "Void";
      break;
    case 1:
      result = "Bool";
      break;
-- dài bỏ mẹ =))) --
```
từ các số sau case ta dùng máy tính để đổi `dec` sang `hex` (casio hoặc là calculator trên máy =)))
giả sử ta có `case 10:` thì ta đổi từ `dec` sang `hex` sẽ là `A`
[https://github.com/bluenerdmeme/Roblox-Offsets-Guide-VN-educational-purpose/blob/main/reflectionstype.png?raw=true](https://raw.githubusercontent.com/bluenerdmeme/Roblox-Offsets-Guide-VN-educational-purpose/refs/heads/main/reflectionstype.png)
vậy offsets sẽ là `0xA`
(nếu lười quá ném AI bảo nó đổi cũng được =)))))
