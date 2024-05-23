# Windows 编译说明：

1、安装 vs 2015（update 3）或更高版本。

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