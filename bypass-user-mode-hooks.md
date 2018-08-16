绕过用户模式钩子，通过加载ntdll在新的内存基地址

ntdll.NtCreateFile – to open the ntdll.dll file
ntdll.NtCreateSection – to create a section out of this file
ntdll.ZwMapViewOfSection – to map this section into the process address space

MD5：5e6764534b3a1e4d3abacc4810b6985d  
refe：https://blog.malwarebytes.com/threat-analysis/2018/08/process-doppelganging-meets-process-hollowing_osiris/  


This function maps ntdll from the \KnownDlls\ntdll.dll section into the current process the first time you use it and resolves the api from that. Loading ntdll this way can avoid tripping user-mode hooks

refe：https://github.com/ScorchSecurity/Toast  