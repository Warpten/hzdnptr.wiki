ℹ️ Functions contain the following piece of code.

```cpp
*(volatile int*)(0) = 0x0DEADCA7;
```

🔧 This bug is handled by a twofold approach.

We try to detect the function's epilogue by rough symbolic analysis of its execution tree.

If the epilogue is **found**, the instruction is patched to jump out of the function cleanly, effectively skipping the bug, and avoiding any possibly bogus code paths further down the function's code.

If the epilogue is not found or is too far away to jump to, an exception handler is installed and intercepts invalid memory writes. In that case, execution will continue through the function. This is a last-effort attempt at stopping the crash.