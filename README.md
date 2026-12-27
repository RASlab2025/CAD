# RASlab · 穿戴式助盲设备 CAD

**[下载 R19 完整工程](https://github.com/RASlab2025/CAD/releases/download/R19/CAD-R19.zip)** · [仅打印和装配](https://github.com/RASlab2025/CAD/releases/download/R19/CAD-R19-print.zip) · [10 页图文手册](R19/R19_分批打印与装配手册.pdf) · [R19 发布页](https://github.com/RASlab2025/CAD/releases/tag/R19)

R19 采用右侧双铰链、左侧双卡扣和独立电池盖。日常换电只松开小盖的两颗手拧螺钉，无需拔线。检修时先断电，开至约 8° 拔电源和左振动接头，约 32° 拔右振动接头，三组分离后再开至 90°。

![R19 后舱打开姿态，线束未随动](R19/open.png)

## 打开装配体

完整解压 **CAD-R19.zip**，用 SOLIDWORKS 2024 打开 `CAD_R19/SW/R19_T_模块化总装.SLDASM`。保留 SW 目录内全部文件。拖动后舱左边缘可在 0°～90° 之间开合。软件限位不代表实物有硬止挡，线束和卡扣模型不会自动变形。

GitHub 自动生成的 Source code 包不含完整 SOLIDWORKS 工程。[工程清单与 SHA-256](versions/R19.md) · [试装说明](R19/R19.md) · [开合顺序图](R19/R19_开合顺序.png)

## 两批三盘打印

每行选一个 STL，按毫米、100% 比例各打一次。第一批先试轴销、卡扣和电池盒，再打印第二批。盘内已经包含成对的小件，无需重复加印。

|批次|打印盘|盘内零件|PETG 估算|
|---|---|---|---:|
|第一批|[1A](R19/R19_分批打印/1A_B02_B27x2.stl)|主框、导线夹 ×2|88.91 g|
|第一批|[1B](R19/R19_分批打印/1B_C01_C18_C19_C25x2.stl)|后舱、电池盖、托架、卡扣 ×2|123.70 g|
|第二批|[2A](R19/R19_分批打印/2A_A02_A01.stl)|前盖、视觉共架|134.11 g|

P2S / H2S 试切合计约 346.72 g。参考设置为 0.4 mm 喷嘴、0.20 mm 层高、4 圈墙、20% 填充、关闭自动支撑。已完成数字装配与切片检查，尚待实物验证。分电板仍为建议布局，首次装配需核对 PCB、线束和实际紧固件。

[查看装配流程图](R19/R19_装配流程图.png) · [查看三盘 STL](R19/R19_分批打印)

## 版本归档

[所有发布版本](https://github.com/RASlab2025/CAD/releases) · [R18 独立电池仓](R18/R18.md) · [R17 振动线束](R17/R17.md) · [R16 试装](R16.md)

R1 为方案归档，R2 起含总装，R2–R9 已补齐共用零件。请按版本分别解压，避免混用零件。

|版本|内容|工程包|
|---|---|---|
|[R19](versions/R19.md)|右铰链运动配合、独立电池仓与分批打印|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R19/CAD-R19.zip)|
|[R18](versions/R18.md)|独立电池仓|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R18/CAD-R18.zip)|
|[R17](versions/R17.md)|双振动线束与换电|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R17/CAD-R17.zip)|
|[R16](versions/R16.md)|换电与穿戴优化|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R16/CAD-R16.zip)|
|[R15](versions/R15.md)|无盖八节 AA 后舱|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R15/CAD-R15.zip)|
|[R14](versions/R14.md)|完整走线|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R14/CAD-R14.zip)|
|[R13](versions/R13.md)|双长线收纳|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R13/CAD-R13.zip)|
|[R12](versions/R12.md)|长线及磁环|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R12/CAD-R12.zip)|
|[R11](versions/R11.md)|40Pin 直插|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R11/CAD-R11.zip)|
|[R10](versions/R10.md)|分电板与开关|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R10/CAD-R10.zip)|
|[R9](versions/R9.md)|零件整合|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R9/CAD-R9.zip)|
|[R8](versions/R8.md)|装配与散热|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R8/CAD-R8.zip)|
|[R7](versions/R7.md)|厚度与线束调整|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R7/CAD-R7.zip)|
|[R6](versions/R6.md)|三层模块化|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R6/CAD-R6.zip)|
|[R5](versions/R5.md)|结构减重|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R5/CAD-R5.zip)|
|[R4](versions/R4.md)|打印装配调整|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R4/CAD-R4.zip)|
|[R3](versions/R3.md)|相机位置与穿戴结构|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R3/CAD-R3.zip)|
|[R2](versions/R2.md)|一体机首版|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R2/CAD-R2.zip)|
|[R1](versions/R1.md)|早期布局与方案资料|[ZIP](https://github.com/RASlab2025/CAD/releases/download/R1/CAD-R1.zip)|
