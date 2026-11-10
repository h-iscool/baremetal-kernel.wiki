# [Stage1.asm](https://github.com/h-iscool/sstupid-bootloader/blob/main/stage1.asm)

Stage1.asm is the first stage, and first sector of our compiled image. Within it we load Stage2.asm as well as having padding to fit the sector and end with the bootloader signiture (0xAA55).


***