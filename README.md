![Xuanzheng0901 · Firmware, Digital Power & Audio — 暮色里，一只猫和一台墨水屏播放器](./assets/dusk.png)

**我写的代码，有些能在示波器上看见，有些能在耳机里听见。**

平时用 C 给 STM32 和 ESP32 写固件，也自己画板子。调试时踩过的坑，顺手记在[博客](https://blog.xn--7br062ccfl55p.top/)里。

### <img src="./assets/tape.png" width="24" height="24" align="absmiddle" alt="">　[墨水屏音乐播放器](https://github.com/Xuanzheng0901/STM32F429_Player)

用 STM32F429 做了一台随身听。插上 SD 卡，拧旋钮选歌，接上电脑还能当 USB 声卡。

给它写[随机播放](https://github.com/Xuanzheng0901/STM32F429_Player/blob/main/User/components/player/player_shuffle.c)时，我用可逆置换打乱曲目编号。这样不用把整张歌单塞进内存，也能做到一轮之内不重样。

[硬件设计](https://github.com/Xuanzheng0901/STM32F429_Player/tree/main/Hardware)　·　[音频输出](https://github.com/Xuanzheng0901/STM32F429_Player/tree/main/User/components/audio)　·　[外设与引脚](https://github.com/Xuanzheng0901/STM32F429_Player/blob/main/PERIPHERALS.md)

### <img src="./assets/scope.png" width="24" height="24" align="absmiddle" alt="">　[STM32G474 数字电源](https://github.com/Xuanzheng0901/STM32G474-DigitalPower)

我把不同的电源拓扑做成了独立分支。拿[三相逆变](https://github.com/Xuanzheng0901/STM32G474-DigitalPower/tree/dcac-trip)来说，三相共用一张 600 点正弦表，读表时依次错开 200 个点，就有了 120° 的相位差。

[图腾柱 APFC](https://github.com/Xuanzheng0901/STM32G474-DigitalPower/tree/APFC)　·　[光伏 MPPT](https://github.com/Xuanzheng0901/STM32G474-DigitalPower/tree/MPPT)　·　[双有源桥 DAB](https://github.com/Xuanzheng0901/STM32G474-DigitalPower/tree/DAB)

### <img src="./assets/notes.png" width="24" height="24" align="absmiddle" alt="">　调试笔记

- [给定值为零，增量式 PID 为什么还有输出？](https://blog.xn--7br062ccfl55p.top/嵌入式学习/增量式PID初始输出不为0怎么办)
- [STM32H7 以太网收不到包，怎么查到 MPU 和 DMA？](https://blog.xn--7br062ccfl55p.top/嵌入式学习/Cortex-M7内核的MPU配置及与DMA的冲突解决方式)
- [在 RT-Thread 上移植 LwIP](https://blog.xn--7br062ccfl55p.top/嵌入式学习/基于RT-Thread移植LwIP)
