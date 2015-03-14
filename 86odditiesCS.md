# x86/x64 oddities cheat sheet

# x86/x64 oddities

<table>
  <tr><td>**OPCODE**</td><td>**DESCRIPTION**</td><td>**EXAMPLE**</td></tr>
  <tr><td>*66 0f??:* [bswap](http://code.google.com/p/corkami/wiki/x86oddities#bswap) `<`reg16`>`</td><td>xor `<`reg16`>`, `<`reg16`>`</td><td>*66 0fc8:* bswap ax</td></tr>
  <tr><td>*d5??:* [aad](http://code.google.com/p/corkami/wiki/x86oddities#aad) `<`imm8`>`</td><td>ax = ah `**` `<`imm8`>` + al</td><td>*d507:* aad 7</td></tr>
  <tr><td>*d4??:* [aam](http://code.google.com/p/corkami/wiki/x86oddities#aam) `<`imm8`>`</td><td>ah, al = al / `<`imm8`>`, al % `<`imm8`>`</td><td>*d403:* aam 3</td></tr>
  <tr><td>*f1:* [IceBp](http://code.google.com/p/corkami/wiki/x86oddities#IceBP)</td><td>SINGLE STEP exception after execution</td><td>...</td></tr>
  <tr><td>*d6:* [setalc](http://code.google.com/p/corkami/wiki/x86oddities#salc)</td><td>sbb al, al</td><td>...</td></tr>
  <tr><td>*0f 19-1f `**`:* [hint nop](http://code.google.com/p/corkami/wiki/x86oddities#hint_nop) ....</td><td>nop</td><td>*0f1980 00000080:* nop `[+ 8000000h`](`eax)`</td></tr>
  <tr><td>*0f 20-24 ??:* [mov](http://code.google.com/p/corkami/wiki/x86oddities#mov) to/from control/debug register</td><td>memory operand ignored</td><td>*0f 2000:* mov eax, cr0</td></tr>
  <tr><td>*8c ??:* [mov](http://code.google.com/p/corkami/wiki/x86oddities#mov) to/from segment</td><td>upper register cleared</td><td>*8cc8:* mov eax, cs</td></tr>
  <tr><td>*66 `*`:* [jmp/retn/call](http://code.google.com/p/corkami/wiki/x86oddities#16b_flow)</td><td>jump to IP</td><td>*66 e9 fcff:* jmp ip</td></tr>
  <tr><td>[smsw/sidt/str/sgdt/sldt/lsl/str](http://code.google.com/p/corkami/wiki/x86oddities#os/tool/vm_detection)</td><td>OS/VM detection</td><td>...</td></tr>
</table>

## 64 bits

<table>
  <tr><td>**OPCODE**</td><td>**DESCRIPTION**</td><td>**EXAMPLE**</td></tr>
  <tr><td>[cs = 33h](http://code.google.com/p/corkami/wiki/x86oddities#switching_between_32b_and_64b_modes) (Windows)</td><td>64b mode</td><td>*9a `<`addr32`>`3300:* call 0033:`<`addr32`>`</td></tr>
  <tr><td>(no REX) *63 ??:* movsxd `<`reg64`>`, `<`reg32`>`</td><td>mov `<`reg32`>`, `<`reg32`>`</td><td>*63c8:* movsxd ecx, eax</td></tr>
</table>

### ===Ange Albertini, [http://corkami.com]===
