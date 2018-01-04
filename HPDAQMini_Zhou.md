2017-12-25
需要修改与思考的问题
1. SCH 首页结构与导航图
继续修改
2. FMC 有40%无用接口，并且分布随意
3. 查证VCCBRAM与MGTAVCC可否共享同一个通道
独立分开
4. DNA ID与硬件配置，原理图部分要支持
  a.加密需要写入指定的BRAM（FPGA内部），需外置电池供电，有电时具有加密功能，无电时加密功能失效
电路板上需要加一个外部电池封装
  b.efuse,OTP，无需外置电池供电，
  c.通过JTAG生成加密文件（.bit, .nky(密钥)）
5. FPGA pakage 文档的bank分布

6. Page8, 晶振电路两套，分别接在BANK115, BANK116

2017-12-28
1. 继续规范作图
page1:历史版本与修改概要说明
page2:以FPGA为中心的电路板结构图，电源分布图，FMC IO量化分类
电源分布图：修改小错误


2018-1-4:
1. P2: 修改电源描述结构图
2. P2： JTAG & USB module处 TDI与TDO反了
3. P3-4: 所有MGT信号均分、成组分配到FMC J1B和J1D bank;MGT时钟信号连接到FMC J1B和J1D的GBTCLK引脚，其他IO也重新编排
4. P13-15：将空闲IO接到FMC
5. 查WIFI电路
6. 查树莓派的原理图
7. P17: 将空闲MGT接到FMC, 修改MGTCLK的名字