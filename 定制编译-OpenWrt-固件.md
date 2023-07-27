# 定制编译 OpenWrt 固件
> 请先阅读[仓库基本介绍](https://github.com/chenmozhijin/OpenWrt-K/wiki/%E4%BB%93%E5%BA%93%E5%9F%BA%E6%9C%AC%E4%BB%8B%E7%BB%8D)  

## 1.fork本仓库

回到Code页面点击右上角的Fork，再点击Create fork

## 2.修改配置

方法1(推荐)：[使用OpenWrt‐k配置构建工具](https://github.com/chenmozhijin/OpenWrt-K/wiki/%E4%BD%BF%E7%94%A8OpenWrt%E2%80%90k%E9%85%8D%E7%BD%AE%E6%9E%84%E5%BB%BA%E5%B7%A5%E5%85%B7)  
方法2(不推荐)：[手动修改配置](https://github.com/chenmozhijin/OpenWrt-K/wiki/%E6%89%8B%E5%8A%A8%E4%BF%AE%E6%94%B9%E9%85%8D%E7%BD%AE)

## 3. 运行编译工作流

> 此仓库在UTC 4：00即UTC+8 12：00自动运行，若不需要请删除[这两行](https://github.com/chenmozhijin/OpenWrt-K/blob/main/.github/workflows/build-openwrt.yml#LL27C1-L28C24)

1. 进入你fork的仓库
2. 点击上方的```"Actions"```
3. 点击左侧的```"Build OpenWrt-K"```（可能需要先开启GitHub Actions才能看到）
4. 然后点击```"Run workflow"```在点击绿色的```"Run workflow"```（可能需要先开启你fork的仓库GitHub Actions才能看到）
5. 刷新一下你将看到你运行的工作流，然后去做点别的是事过几个小时在来看看

> 注：你可以在build1的“加载自定义配置并生成配置文件”步骤检查你的配置

## 4. 下载固件

> 请确保你工作流运行成功

1. 进入你fork的仓库的```"Code"```页面
2. 点击右侧的```"Releases"```
3. 点击```"Show all xx assetss"```展开（生成的文件较少则无此按钮）
4. 下载你需要的镜像（校验信息在sha256sums中）

## 5.注意事项

1. 如果你fork了此仓库，则编译出的固件的固件版本与页脚中的```Compiled by 沉默の金```中的沉默の金会被修改为你的github名称，你可以在[settings/Public profile](https://github.com/settings/profile) Name一栏中修改
2. 部分软件包对firewall4的兼容不是很好，不建议编译。具体列表见 [openwrt/openwrt#16818](https://github.com/openwrt/packages/issues/16818)
3. 工作流中“下载AdGuardHome核心与DNS名单”与“下载openclash内核”两个步骤会根据你在配置文件中是否将luci-app-adguardhome或luci-app-openclash配置为编译进固件决定下载或清除残留文件，请配置好配置文件。
4. 默认不编译sfe，Releases allkmod.zip也没有如果需要修改openwrt固件编译配置时添加即可（必须设为添加进固件）。注意:kmod-shortcut-fe-cm与kmod-fast-classifier无法同时编译，同时编译会报不兼容。
5. 现在main/master分支部分架构升级到了6.1内核部分内核模块(kmod)可能有bug导致无法编译成功,而本仓库默认编译所有内核模块(kmod)导致编译失败。现在可以使用内核模块(kmod)编译排除列表排除那些内核模块(kmod)。
    > 注：内核模块(kmod)编译排除列表在仓库根目录的config/$配置名OpenWrt-K/compile.config中，不同内核模块(kmod)名之间用```,```(英文逗号)分隔，支持通字符```.*```。  
    > 例：如果build-Image_Builder中编译并生成安装包步骤遇到dahdi相关的错误，如：```base.c:45:10: fatal error: stdbool.h: No such file or directory```可以添加```,kmod-dahdi.*```到内核模块(kmod)编译排除列表。

7. 如你在编译与使用过程中遇到问题欢迎提[issue](https://github.com/chenmozhijin/OpenWrt-K/issues)或[discussions](https://github.com/chenmozhijin/OpenWrt-K/discussions)。
