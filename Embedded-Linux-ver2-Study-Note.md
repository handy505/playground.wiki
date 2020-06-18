# 未分類
樹莓啟動  
https://raspberrypi.stackexchange.com/questions/10442/what-is-the-boot-sequence  


# Ch4 Kernel

## Hardware and OS
OS: Windows / Linux  
HW: Intel-x86 / ARM  

## 早期Linux 與 ARM-SoC們的合作方式
1. linxu main line發行
2. SoC們(ST/Freescale/...)拿來試，寫好自已的BSP後發pull request給main line並說明如何解決merge conflicts

### 參與人員
1. Kernel maintainer
2. ARM System architecture maintianer
3. SoC Sub architecture(BSP) maintianer
ps.正如同ARM賣IP，IC廠做出SoC的分工(對照2,3點)

# Ch8 Driver
## Why driver ?
- 安全：把user space的程式隔離開來
- 抽象：把硬體細節抽象到較高的層次

對核心來說，可以把driver編成靜態連結，也可以動態載入

## 以下幾個詞都是一樣意思
- device driver
- loadable kernel module(LKM)
- loadable module
- module
- kernel device driver module

## driver的分類
- 字元型：鍵盤/滑鼠/串列埠
- 區塊型：硬碟/隨身碟

## Simple Demo Code
```
#include <linux/module.h>

static int __init hello_init(void){...}
static int __exit hello_exit(void){...}

module_init(hello_init);
module_init(hello_exit);

MODULE_AUTHOR("...")
MODULE_DESCRIPTION("...")
MODULE_LICENSE("...")
```

driver副檔名：*.ko，是一種專給kernel用的二進制格式，kernel object的意思。

## How to Build ?
driver是依賴著kernel在跑的，所以在建構driver的時候，要確認driver建構條件與kernel相同，如編譯參數/header path/kernel configuration。
在相同環境前提下建置出來的driver/kernel才能在後續順利合作。
最簡單的方式之一：在核心原始碼的環境下進行建構。

建構過程：
- 建立driver目錄，如example，並放好source code
- Kconfig裡加入example,並指定要編成靜態還是LKM
- 在make file裡新增example
- 寫支makefile給example用

## 載入/卸載
`# modprobe hello`
`# modprobe -r hello`


not finished...

# Ch9 File System
## 儲存裝置並不知道檔案/目錄這些組織方式的存在。是由檔案系統來做出邏輯組識與實體的對映，有了檔案系統，才有檔案的可能。

## 分割區：實體裝置上的邏輯切割
使用`fdisk`來處理

## ext2/ext3/ext4
1.`e2fsck` 檢查檔案系統是否完整  
2.為什麼怕直接斷電？  
由於儲存媒體壽命與系統效能的考量，檔案系統並不會，也不該在有資料寫入檔案的時候，就立即更新到實體裝置上。如果在系統未經關機程序(把資料好好的寫回儲存媒體)，就直接斷電。對檔案系統來說，很可能就是在一個不應該的狀態，下次開機後，就要做一致性檢查，但也可能發生無法修復的錯誤。  
3.ext3升級為日誌型，直接斷電重開後可以更快地把檔案回復到一致性的狀態。(但不代表檔案內容是正確的，只是檔案系統看待檔案的方式沒有發生盾)  
4.疑問：日誌型檔案系統，做檔案操作前，會先把變更紀錄寫進日誌，那日誌會存到實體裝置嗎？如果會，那對儲存媒體的壽命/效能的影響為何？如果不會，那是怎麼做到斷電後，還知道如何修正之前發生的錯誤？  

## ReiserFS
可以讓檔案具有不可分割的特性(原子級操作)，你說潮不潮。

## JFFS2
專處理小檔，特別對於Flash的特性而設計

## cramfs
把檔案系統塞進ROM

## NFS
把網路的遠端資源以檔案系統的型式掛載起來，就像在本機上操作一樣。
在嵌入式有限資源的開發環境下很好用。

## 虛擬檔案系統
把系統上的各種資訊，以檔案的方式呈現
- /proc(檔案系統的名稱就叫/proc，掛載點通常也是/proc路徑)
- sysfs

## 延申閱讀： ramfs


# Ch18 USB
## 1. 概觀
### 1.1 物理架構
- Host Controller
- Root Hub
- Device / Hub
### 1.2 邏輯架構
- 一部裝置，只有一個描述子(Descriptor)
- 一個描述子可以有好幾個組態(Configuration)
- 每個組態可以有多個介面(Interface)
- 每個介面可以紀錄多個端點(EndPoint)

系統透過descriptor的描述來了解裝置的能力與組態設定。
PID / VID / 序號 / 組態數量 / 介面數量 / 最大功率

### 1.3 版本
- USB1.0: 1.5Mbps(低速)
- USB1.1: 12Mbps(全速)
- USB2.0: 480Mbps(高速) ps: 高速竟然大於全速，邏輯壞掉了。
- USB3.0: 5Gbps
### 1.4 連接埠
### 1.5 線材
### 1.6 運作模式
- Host vs Device(Gadget/Peripheral)
- OTG = Host + Device
#### 邏輯上，把USB裝置看成 Interface + Endpoint的組合

## 2. 設定
有些功能是選擇性的，Linux核心預設並沒有打開。
如：usbfs
## 3. sysfs與USB裝置命名
解讀 `/sys/bus/usb/devices`內容
格式如下：`roothub-hubport:configuration.interface`

## 4. 工具
- USBFS
- `cat /proc/bus/usb/devices`
- usbview, `sudo apt-get install usbview`
- `lsusb -t`


## 5. 子系統(類別)
- MSD
- HID
- CDC
## 6. 除錯
- usbmon: usb封包側錄工具
- 當usb device插入主機，通常有兩大步驟
1.辨識：讀描述子，這步通常沒有問題，因為有標準化了。
2.找到驅動：這就看運氣了，系統上不一定有對應的裝置驅動程式。





