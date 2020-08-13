```
.text:00000001407B607B 8B 53 30                                                        mov     edx, [rbx+30h]
.text:00000001407B607E 4C 8D 44 24 60                                                  lea     r8, [rsp+2288h+var_2228]
.text:00000001407B6083 0F AF D0                                                        imul    edx, eax
.text:00000001407B6086 45 33 C9                                                        xor     r9d, r9d
.text:00000001407B6089 48 8B CB                                                        mov     rcx, rbx
.text:00000001407B608C 89 54 24 20                                                     mov     dword ptr [rsp+2288h+var_2268], edx
.text:00000001407B6090 41 8D 51 01                                                     lea     edx, [r9+1]
.text:00000001407B6094 E8 97 19 A4 FF                                                  call    sub_1401F7A30                       ; mutates [rsp+60h]
.text:00000001407B6099 4C 8B 44 24 60                                                  mov     r8, [rsp+2288h+var_2228]            ; loads [rsp+60h] into r8
.text:00000001407B609E 48 8B D7                                                        mov     rdx, rdi
.text:00000001407B60A1 8B 4E 14                                                        mov     ecx, [rsi+14h]
.text:00000001407B60A4 41 39 08                                                      > cmp     [r8], ecx                           ; crashes here 
.text:00000001407B60A7 4D 8D 48 10                                                     lea     r9, [r8+10h]
.text:00000001407B60AB 4C 89 4C 24 38                                                  mov     [rsp+2288h+var_2250], r9
.text:00000001407B60B0 41 0F 42 08                                                     cmovb   ecx, [r8]
```

Here, we have an invalid memory read from `nullptr`.

This is a byproduct of `sub_1401F7A30` failing to properly modify one of the argument it's given (it is defaulted to a null pointer), leading to an invalid read later because r8, which was loaded from [rsp + 60h], is a null pointer.

Analysis/fix ongoing.