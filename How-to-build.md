# Windows 编译说明：

1、安装 vs 2015（update 3）或 vc 2015 c++ build tools（update 3）。

2、设置 rustup 的代理 (环境变量）：(for chinese user only)
```
set RUSTUP_DIST_SERVER=http://mirrors.ustc.edu.cn/rust-static
set RUSTUP_UPDATE_ROOT=http://mirrors.ustc.edu.cn/rust-static/rustup
```
3、下载 rustup-init.exe 自动安装工具并按默认执行， 链接： [rustup_init.exe](https://static.rust-lang.org/rustup/dist/i686-pc-windows-gnu/rustup-init.exe)

4、使用 git clone 下载源码（部分用户反馈http下载导致无法编译）

`git clone https://github.com/fanvanzh/3dtiles.git`

* 中国区用户可设置 cargo 源代理, 编辑 $HOME/.cargo/config 文件:
```
[source.crates-io]
registry = "https://github.com/rust-lang/crates.io-index"
replace-with="ustc"
[source.ustc]
registry = "https://mirrors.ustc.edu.cn/crates.io-index"
```
* 命令行进入 3dtile 目录，执行命令：

`cargo build --release`

5、编译好的结果在 3dtile/target/release 目录

6、本工程的预编译lib和dll均为64位平台，暂不支持在32位平台。

# Linux 编译说明：

1、安装 GCC 编译环境

2、安装 rust，详见 rust 官方网站

3、使用 linux_osg_370 分支
```
git checkout linux_osg_370
```

4、执行 cargo build

仅适用于 centos-7.3-x86-64
```
cargo build --release
```
注意：
其他 linux 版本需要自行编译 osg 并更新 lib 目录，步骤如下：
```
git clone https://github.com/openscenegraph/OpenSceneGraph.git
-- config and make
-- copy lib into 3dtile/lib
cargo build --release
```


5、设置运行库路径然后运行
```
export LD_LIBRARY_PATH=./lib
./target/release/_3dtile
```