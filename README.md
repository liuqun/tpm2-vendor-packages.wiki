# README
tpm2-vendor-packages is a collection of all TPM 2.0 packages from 3rd-party vendors

几款支持TPM 2.0的软件TPM仿真器
- Mircrosoft TPM 2.0 simulator 微软研发项目, 暂未开源, 但是免费提供了的一个Win32可执行文件Simulator.exe
- [ibmswtpm2](https://sourceforge.net/projects/ibmswtpm2/wiki) 开源项目, 作者 Ken Goldman. 该项目基于微软贡献的Simulator源码包并进行了修改移植, 使其能够在64位Linux平台下运行
- [swtpm](https://github.com/stefanberger/swtpm/wiki)/libtpms 开源项目, 作者 Stefan Berger, 通过 libtpms 同时支持 TPM 1.2 和 2.0 两种设备的仿真

还有一款古老的TPM1.2仿真器
- [tpm-emulator](https://github.com/PeterHuewe/tpm-emulator] 当前由 Peter Huewe 个人维护, 代码基于 Berlios 公司的 TPM 1.2 Emulator 衍生而来