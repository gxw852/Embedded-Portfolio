# 嵌入式与飞控项目作品集

我用 STM32H743 设计了一块飞控板，完成了固件调试，并把它装上四旋翼进行户外试飞。

<p align="center">
  <a href="images/h743.jpg"><img src="images/h743.jpg" width="32%" alt="STM32H743 飞控板正面"></a>
  <a href="images/quad.jpg"><img src="images/quad.jpg" width="32%" alt="装好飞控和电池的四旋翼"></a>
  <a href="https://github.com/gxw852/Embedded-Portfolio/raw/refs/heads/main/videos/h743-flight.mp4"><img src="images/flight.gif" width="32%" alt="四旋翼户外试飞动图"></a>
</p>

<p align="center">
  <strong><a href="https://github.com/gxw852/Embedded-Portfolio/raw/refs/heads/main/%E9%A1%B9%E7%9B%AE%E4%BD%9C%E5%93%81%E9%9B%86.pptx">下载完整作品集（PPTX，含视频）</a></strong>　·　<a href="https://github.com/gxw852/Embedded-Portfolio/raw/refs/heads/main/videos/h743-flight.mp4">查看 40 秒试飞视频</a>
</p>

[飞控板](#stm32h743-四旋翼飞控)　·　[四合一电调](#at32f421-四合一电调)　·　[比赛飞控](#cyt4bb7-双核比赛飞控)　·　[激光与光流](#激光与光流二合一模块)　·　[音乐圆盘](#用电机演奏生日快乐歌)

## STM32H743 四旋翼飞控

我把主控、电源和传感器集成到飞控主板上，用转接板扩展接口。原理图中，ICM-42688-P 和 MPU-6500 分别接入 SPI4 和 SPI1，磁力计与气压计通过 I²C 连接主控。

<p align="center">
  <a href="images/h743-layout.png"><img src="images/h743-layout.png" width="26%" alt="飞控主板 PCB 布局布线"></a>
  <a href="images/adapter-side.jpg"><img src="images/adapter-side.jpg" width="34.65%" alt="转接板与主板的叠装方式"></a>
  <a href="images/mounted.jpg"><img src="images/mounted.jpg" width="34.65%" alt="飞控在机架中央的安装和接线"></a>
</p>

<details>
<summary>查看飞控原理图、转接板布线和装配细节</summary>

[主控与供电](images/h743-mcu.png) · [传感器](images/h743-sensors.png) · [接收机和端口](images/h743-connectors.png) · [转接板 PCB](images/adapter-layout.png)

<p align="center">
  <a href="images/bare-board.jpg"><img src="images/bare-board.jpg" width="32%" alt="焊接前的主板"></a>
  <a href="images/adapter.jpg"><img src="images/adapter.jpg" width="32%" alt="转接板与主板装配实物"></a>
  <a href="images/h743.jpg"><img src="images/h743.jpg" width="32%" alt="焊接后的主板"></a>
</p>

</details>

## AT32F421 四合一电调

这套电调可以控制四台无刷电机。我把 AT32F421 和栅极驱动电路放在控制板上，把四组三相桥、电流采样电路和电源接口集中在功率底板上。

<p align="center">
  <a href="images/esc-control-layout.png"><img src="images/esc-control-layout.png" width="28%" alt="控制板布线"></a>
  <a href="images/esc-power-layout.png"><img src="images/esc-power-layout.png" width="28%" alt="功率底板布线"></a>
  <a href="images/esc-control.jpg"><img src="images/esc-control.jpg" width="37.3%" alt="功率底板与焊接后的控制板"></a>
</p>

<details>
<summary>查看两块板的原理图、裸板和装配照片</summary>

[控制板原理图](images/esc-control-schematic.png) · [功率底板原理图](images/esc-power-schematic.png) · [电源线与板卡装配](images/esc-assembly.jpg)

<p align="center">
  <a href="images/esc-boards.jpg"><img src="images/esc-boards.jpg" width="45%" alt="功率底板和控制板裸板"></a>
  <a href="images/esc-back.jpg"><img src="images/esc-back.jpg" width="45%" alt="功率底板背面及电机焊盘"></a>
</p>

</details>

## CYT4BB7 双核比赛飞控

这架比赛用四旋翼采用 CYT4BB7 双核控制方案，项目重点是飞行控制与传感器融合。下图依次展示主板、整机布置和电机测试。

<p align="center">
  <a href="images/cyt4bb7-board.jpg"><img src="images/cyt4bb7-board.jpg" width="32%" alt="比赛飞控主板与排母"></a>
  <a href="images/cyt4bb7-quad.jpg"><img src="images/cyt4bb7-quad.jpg" width="32%" alt="装有桨叶保护罩的比赛机体"></a>
  <a href="https://github.com/gxw852/Embedded-Portfolio/raw/refs/heads/main/videos/cyt4bb7-demo.mp4"><img src="images/cyt4bb7-motors.jpg" width="32%" alt="比赛机体演示片段"></a>
</p>

[查看机体演示（21 秒）](https://github.com/gxw852/Embedded-Portfolio/raw/refs/heads/main/videos/cyt4bb7-demo.mp4)

## 激光与光流二合一模块

我把激光测距和光流传感器装在机身下方。激光测距提供离地高度，光流用于估计相对地面的水平运动，供飞控定高和定点使用。外壳为镜头和测距器件分别留出窗口。

<p align="center">
  <a href="images/flow-pcb.jpg"><img src="images/flow-pcb.jpg" width="32%" alt="传感器模块裸板"></a>
  <a href="images/flow-board.jpg"><img src="images/flow-board.jpg" width="32%" alt="模块内部电路和机架固定方式"></a>
  <a href="images/flow-cover.jpg"><img src="images/flow-cover.jpg" width="32%" alt="外壳上的光流镜头和激光测距窗口"></a>
</p>

## 用电机演奏生日快乐歌

这次我让电机当了一回扬声器。圆盘靠电机振动发声，通过改变振动频率演奏《生日快乐歌》。电脑端的上位机可以导入和修改曲目。

[听圆盘演奏（27 秒，含声音）](https://github.com/gxw852/Embedded-Portfolio/raw/refs/heads/main/videos/birthday-disc.mp4)

<a href="https://github.com/gxw852/Embedded-Portfolio/raw/refs/heads/main/videos/birthday-disc.mp4"><img src="images/birthday.jpg" width="30%" alt="生日音乐圆盘的电机和电路板"></a>
