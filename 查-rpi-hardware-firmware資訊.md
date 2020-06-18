```
vcgencmd measure_clock <clock>
<clock> = arm, core, h264, isp, v3d, uart, pwm, emmc, pixel, vec, hdmi, dpi

vcgencmd measure_volts <id>
option: core, sdram_c, sdram_i, sdram_p

vcgencmd measure_temp

vcgencmd codec_enable <codec>
option: H264, MPG2, WVC1, MPG4, MJPG, WMV9

vcgencmd get_config [config|int|str]
query all setting: vcgencmd get_config int

vcgencmd version query firmware version

vcgencmd otp_dump
28: serial number
30: revision
mac address was generated from serial number
refer with ifconfig and cat /proc/cpuinfo
```