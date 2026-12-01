# adac_link

Writes the Windows PE32+ executable: `.text`, `.data`, and `.idata` sections, 16 imports from `KERNEL32.dll` (including `LoadLibraryA` and `GetProcAddress` for dynamic DLL loading), and address fix-ups (the linking step).
