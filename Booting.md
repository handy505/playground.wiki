參考 https://wiki.beyondlogic.org/index.php?title=Understanding_RaspberryPi_Boot_Process  
1.Power On  
2.[GPU ROM firmware]讀SDCard上的bootcode.bin進記憶體。  
3.[GPU 跑 bootcode.bin]讀SDCard上的start.elf進記憶體。  
4.[GPU 跑 start.elf]讀confit.txt, kernel.img, cmdline.txt進共享記憶體。  
5.Reset，讓CPU跑起來。  