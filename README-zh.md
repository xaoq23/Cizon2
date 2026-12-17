# Cizon

[English](README.md) | 简体中文

声明式、渐进式的现代 C++ 构建工具。

用 `cizon.toml` 声明构建配置，在终端用简洁命令完成 C++ 编译与运行，以接近 cargo 的体验服务**中小型项目**。

当前版本：**v0.13.1**。审计修复补丁：修复静态库/共享库链路中私有依赖接口的传递泄露与 `deps::prepare` 后二次头文件检查误扫展平私有依赖的问题，修正内置身份宏在用户 `[compiler].flags` 之前的注入顺序，为 `clone_pinned` 补齐 `--` 参数分隔符并在并行编译前预创建对象目录（功能集不变）。v0.13.0 新增非破坏式 VS Code 调试支持：`[project].vscode = true` 在 debug 构建时生成 `.vscode/tasks.json` 与 `.vscode/launch.json`（每个 bin 一个 `cppdbg` + gdb 配置，自动探测 gdb，已有文件绝不覆盖）。cizon 仍然不实现调试器。v0.12.x 把 `--verbose` 改为显示实际注入的 PATH 前缀，不再倾倒整条重建后 PATH。v0.12.0 新增链接可见性：`links` 默认私有——私有边仍把依赖归档链入最终产物，但不向消费者导出它的 `include`/`defines`；`{ name = "lib", visible = "public" }` 才让该接口沿链传播。裸名字与 table 可混写。v0.11.1 修复了 `cizon help toml` 对带行尾注释的 section 标题（如 `[subproject]`）的着色。v0.11.0 新增内置身份宏：`CIZON_PROJECT_NAME` 与（声明 `[project].version` 时的）`CIZON_PROJECT_VERSION` 是由声明该 target 的 cizon.toml（根或子项目）计算的字符串字面量。它们是 target 私有的“我是谁”，不沿 `links` 传播、不传给 git 依赖，因此根 bin 与子项目库可以各自报告自己的名字/版本而不冲突；`CIZON_` 前缀保留。此前 v0.10.2 完成审计修复，v0.10 提供本地 `[subproject]` 组合、per-target 编译定义（只沿 public 链接边传播）、`[project].defines`、临时 CLI `-D` 覆盖、`cizon clean`、`--verbose` 与 Cargo 风格彩色帮助。面向 Windows 与 Linux x86-64，支持 g++ 或 clang++，暂不支持 MSVC。macOS 未支持。

> **状态说明：** 个人维护的 pre-1.0 项目，持续演进。

## 特性

- 一个 `cizon.toml` 描述项目，没有构建脚本语言
- 自动探测 g++ / clang++；debug 与 release、不同编译器的产物物理隔离
- 按翻译单元增量：mtime + `-MMD`；头文件或编译参数变化会正确触发重编/重链
- 递归收集 `.cpp` / `.cc` / `.cxx`；`include/` 自动加入 `-I`，target 自己的 `include` 通过 public 链接边传播给消费者
- 多个 bin、静态库、共享库 target；`links` 默认私有（接口不外传、归档仍参与链接），用 `{ name = "lib", visible = "public" }` 显式外传依赖接口，归档顺序由依赖图解析
- v0.10：`[subproject]` 在单一根构建下组合本地库/test；它不是 workspace，子项目没有独立的构建、锁或发布生命周期
- `shared_lib` 在 Windows 产 DLL + import lib，在 Linux 产 `.so`（对象 `-fPIC`，按名链接并带 `$ORIGIN` rpath）；import lib 未变时不重链 bin
- `cizon run <bin>` 选择运行目标，`build` 构建全部 bin/库 target
- v0.7：`kind = "test"` + `cizon test`，框架无关、退出码即契约；`extern_links` 只把外部库名映射为 `-l`
- git 依赖 + 锁文件：`cizon add` / `cizon update` / `cizon sync`；`sync --check` 在 CI 中只校验锁、不写文件
- 内置字符串宏 `CIZON_PROJECT_NAME` 与（声明后）`CIZON_PROJECT_VERSION`，代码可报告自身身份；`CIZON_` 前缀保留
- `--quiet` 关闭 build/run/test 的进度行（错误、警告与程序输出仍照常）
- `--verbose` 在 stderr 打印编译器、归档器、链接器及选中的程序/test 命令；`cizon clean` 只删除 `build/`
- 可选生成 `compile_commands.json` 供 clangd / clang-tidy 使用；缺失时补 VS Code IntelliSense 配置
- 编译器警告按源文件分组高亮；构建状态区分 fresh / incremental / relinked / up to date
- 编译器 stderr 捕获后回放（非 UTF-8 内容按有损方式解码）；运行崩溃时把退出码翻译成人话

## 安装

构建与运行项目需要 Windows x86-64 或 Linux x86-64，以及 PATH 中的 `g++` 或 `clang++`；`new` / `help` / `version` 不需要编译器。Rust 工具链只在从源码构建时需要。

### 1. 从源码安装

```bash
cargo build --release
# 产物：target/release/cizon（Windows 为 cizon.exe）

# 或安装到 ~/.cargo/bin
cargo install --path .
```

`cargo install --path .` 会把二进制装到 `~/.cargo/bin`（Windows 为 `%USERPROFILE%\.cargo\bin`）；rustup 默认已把该目录加入 PATH，新开终端即可直接运行 `cizon`。

### 2. 从 GitHub Release 下载

在 [Releases](https://github.com/xaoq23/Cizon2/releases) 页面下载对应平台的资产与同名 `.sha256` 文件，不需要 Rust 工具链：

- Windows：`cizon-v0.13.1-windows-x86_64.exe`
- Linux：`cizon-v0.13.1-linux-x86_64`

Windows（PowerShell）校验：

```powershell
Get-FileHash .\cizon-v0.13.1-windows-x86_64.exe -Algorithm SHA256
Get-Content .\cizon-v0.13.1-windows-x86_64.exe.sha256
```

Linux 校验：

```bash
sha256sum -c cizon-v0.13.1-linux-x86_64.sha256
chmod +x cizon-v0.13.1-linux-x86_64
```

两个 SHA-256 值应完全一致。

### 3. 把 cizon 放入 PATH

Windows（PowerShell，把 `$dir` 换成下载目录或 `target\release`）：

```powershell
$dir = "C:\path\to\cizon"
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
[Environment]::SetEnvironmentVariable("Path", "$userPath;$dir", "User")
```

Linux：

```bash
install -Dm755 cizon-v0.13.1-linux-x86_64 ~/.local/bin/cizon
# 若 ~/.local/bin 不在 PATH 中，加入它：
export PATH="$HOME/.local/bin:$PATH"
```

重新打开终端（或 export PATH）后，用 `cizon version` 确认。

- 不要用 `setx PATH "%PATH%;..."`：它会把系统 PATH 并进用户 PATH，且超长时会被截断。
- `g++` / `clang++` 必须在 PATH 中；cizon 在构建时探测编译器。缺少 g++ 时会回退到 clang++ 并打印提示；两者都没有则构建失败。
- MSYS2 UCRT64：把 `<MSYS2>\ucrt64\bin`（例如 `C:\Users\<user>\msys2\ucrt64\bin`）加入 PATH，并安装 `mingw-w64-ucrt-x86_64-gcc`。
- Git Bash 会继承 Windows 的 PATH，同样适用。
- 共享库：Windows 在 exe 旁产 DLL + import lib；Linux 产 `.so`，通过 exe 的 `$ORIGIN` rpath 查找。

## 快速开始

```bash
cizon new hello
cd hello
cizon run
# Hello, World!
```

`new` 生成的文件：

```
hello/
├── cizon.toml
├── .gitignore
└── src/
    └── main.cpp
```

它不会执行 `git init`：版本控制交给用户自己决定。`.gitignore` 预先忽略了 `build/`、`deps/`、`compile_commands.json` 与 `.vscode/c_cpp_properties.json`。

## 命令

需要项目的命令（`build` / `run` / `test` / `add` / `update` / `sync` / `clean`）在 `cizon.toml` 所在目录执行；`new` 创建目录，`init` 初始化当前目录，`help` / `version` 不需要项目。不带子命令运行 `cizon` 会打印用法。帮助输出采用 Cargo 风格分节，TTY 下着色，重定向时自动输出纯文本。

| 命令 | 作用 |
|---|---|
| `cizon new <路径> [--kind <kind>]` | 创建项目骨架（`bin`、`static_lib` 或 `shared_lib`） |
| `cizon init [--kind <kind>]` | 在当前目录初始化（已有文件不覆盖） |
| `cizon build [--release] [--compiler <spec>] [--quiet] [--verbose]` | 构建全部 bin 与库 target（不构建 test） |
| `cizon run [--release] [--compiler <spec>] [--quiet] [--verbose] [<bin名>] [-- <程序参数...>]` | 构建 bin 及其依赖后运行，并转发参数 |
| `cizon test [--release] [--compiler <spec>] [--quiet] [--verbose] [<test名>...] [-- <测试参数...>]` | 构建并逐个运行 test target |
| `cizon add <git-url> [--tag <tag>]` | 添加 git 依赖并写入锁文件 |
| `cizon update <依赖名>` | 按 `cizon.toml` 的意图对齐锁（升级/降级通用） |
| `cizon sync [--check]` | 从 `cizon.lock` 恢复依赖，或只校验不写 |
| `cizon clean` | 只删除项目的 `build/` 目录 |
| `cizon help [<命令>\|toml]` / `cizon version` | 总览、单命令帮助或 cizon.toml 参考 / 版本 |

`--quiet` 用于 `build` / `run` / `test`：关闭 cizon 自己的进度行；错误、编译器警告与程序/测试输出仍照常打印。`--verbose` 打印实际的编译器、归档器与链接器命令（以及选中的程序或测试命令）；`--quiet` 与 `--verbose` 不能同时使用。可重复的 `-D<NAME>[=<VALUE>]` / `--define <NAME[=VALUE]>` 只对本次调用添加临时项目宏覆盖，后出现的值生效。

### `cizon new <路径> [--kind bin|static_lib|shared_lib]`

创建目录并写入 `cizon.toml`、`.gitignore`。项目名取路径的最后一段（`cizon new apps/hello` 得到项目名 `hello`）。

- 默认 `--kind bin` 保持零配置的隐式单可执行模板：`src/main.cpp`
- `--kind static_lib|shared_lib` 生成 target 模式的库项目：
  - `include/<name>/<name>.hpp`（公共头；shared 模板使用 C ABI）
  - `src/<name>.cpp`、`tests/<name>_test.cpp`（原生 assert）
  - `cizon.toml` 声明库 target 与链接它的 test target
- 路径不能包含 `.` 或 `..` 组件，也不能以 `-` 开头
- 目录已存在时拒绝执行；不会覆盖已有文件
- 不执行 `git init`

### `cizon init [--kind bin|static_lib|shared_lib]`

在当前目录初始化项目，项目名取目录名。默认 `bin` 模板写 `src/main.cpp`；库模板写上面描述的 `include/<name>/`、`src/`、`tests/` 结构。若当前目录已有 `cizon.toml`，或 `src/` 下已存在 `main.cpp` / `main.cc` / `main.cxx`，则拒绝执行，避免覆盖用户代码。

### `cizon build`

构建配置中规划出的全部 bin、静态库与共享库，只编译过期对象；test target 不参与 `build`。没有 bin 的项目（test-only 或纯库）也能正常执行 `build`：构建其库，不产出 exe，不报错。

| 选项 | 作用 |
|---|---|
| `--release` | 使用 `-O2 -DNDEBUG`（项目与依赖源码关闭 assert）；默认 debug 使用 `-g`。test 源码始终剥离 NDEBUG |
| `--compiler <spec>` | 本次构建临时指定编译器 |
| `-D<NAME>[=<VALUE>]` / `--define <NAME[=VALUE]>` | 临时定义或覆盖项目宏；可重复，后出现的值生效 |
| `--quiet` / `-q` | 关闭进度行；错误、警告与程序输出仍照常打印 |
| `--verbose` | 打印每条实际的编译器、归档器与链接器命令 |

- `--compiler` 可写 `g++`、`clang++` 或完整路径；裸名 `gcc` / `clang` 会归一化为 `g++` / `clang++`，`@版本` 后缀会被忽略（不做版本选择）
- 显式指定的编译器不可用时会直接报错，不会静默回退；未指定时按 g++ → clang++ 探测，g++ 缺失会打印回退提示
- CLI 宏只作用于当前进程：覆盖 `[compiler].flags` 与 target `defines`，不写入 `cizon.toml` 或 `cizon.lock`，不影响 git 依赖源码，并进入编译参数指纹触发下次重编与重链。`CIZON_` 前缀保留给内置宏，不能在此使用
- 产物位于 `build/<mode>-<compiler>/`；不同模式或编译器之间不会混链
- `build` 只接受上面的选项，不接受程序参数；要传参请用 `run`

```bash
cizon build
cizon build --release
cizon build --compiler clang++
cizon build -DLOG_LEVEL=2 -DFEATURE_X
cizon build --define LOG_LEVEL=3
```

### `cizon run`

构建全部 bin 及其依赖，再运行选中的 bin；test target 不参与。bin 名大小写不敏感。

```bash
cizon run                        # 项目只有一个 bin 时可省略名字
cizon run worker                 # 多 bin 时选择 worker
cizon run worker --verbose       # 显示构建命令与实际运行的程序命令
cizon run worker -- --port 8080  # -- 之后的参数原样传给程序
```

- 项目有多个 bin 且未给名字时，报错并列出可选的 bin
- 只能给一个 bin 名；给两个会被拒绝
- 程序参数必须放在 `--` 之后；`--` 之前的未知 `-` 选项会被当作 cizon 的参数并报错
- `-D<NAME>[=<VALUE>]` / `--define` 只对本次 run 的构建阶段应用临时宏覆盖
- `run` 透传程序退出码；进程崩溃时额外打印退出码解释（例如 `ACCESS_VIOLATION`、`DLL_NOT_FOUND`）
- 不支持 `run --all`：多进程/IPC 编排交给外部 harness

给程序传参时请直接调用 `cizon.exe`，或使用 PowerShell 别名（`Set-Alias cizon C:\path\to\cizon.exe`）。PowerShell 函数包装可能在参数进入 cizon 前吞掉裸 `--`。

### `cizon test`

构建选中的 test target（无过滤则全部），按声明顺序逐个运行。通过契约只有一条：**进程退出码 0 = 通过**；不解析 gtest/Catch2/doctest 的输出，也不做用例发现。

```bash
cizon test                              # 运行全部 test target
cizon test calc_test codec_test         # 只运行指定 target，名字大小写不敏感
cizon test calc_test --verbose          # 显示构建命令与每个测试进程命令
cizon test calc_test -- --gtest_filter=Add*  # -- 后参数透传给每个选中的测试进程
```

- 与 `build` / `run` 一样接受 `--release`、`--compiler <spec>`、`--quiet`、`--verbose` 以及临时 `-D` / `--define` 覆盖；构建阶段构建选中的 test target 与计划内全部库 target（不构建 bin），`build` / `run` 不会构建或运行 test target
- 任一 test 非 0 或崩溃即整体失败；cizon 继续跑完其余 test，最后汇总 `passed/failed/total`
- 子进程 stdout/stderr 都原样转发到 stderr（cizon 的 stdout 保持为空）；`Running`、`Passed` / `Failed` 与汇总也写 stderr
- 没有 test target 时打印 `no test targets` 并返回 0；显式指定不存在的 test 名则报错
- test target 的源码永不定义 `-DNDEBUG`，避免 `assert` 测试被优化掉后静默变绿
- 测试进程的工作目录是项目根；退出码翻译复用 `run` 的崩溃诊断（`ACCESS_VIOLATION`、`DLL_NOT_FOUND` 等）
- 第一版不并行、不设超时、不生成报告文件；labels/fixtures 等 CTest 属性等真实需求再做
- 测试框架的获取不归 cizon 管：已编译框架用 test target 的 `extern_links`，header-only 框架直接 vendor

### `cizon add <git-url> [--tag <tag>]`

浅克隆依赖到 `deps/<名字>`，向 `cizon.toml` 的 `[dependencies]` 追加条目，并写入 `cizon.lock`。依赖名取 URL 最后一段并去掉 `.git`，只允许字母、数字、`-` 和 `_`。

- `--tag` 可选；省略时克隆远端默认分支
- 依赖名已存在于 `[dependencies]`，或 `deps/<名字>` 已存在但不受管理时，拒绝执行
- 克隆或写文件失败会回滚 `cizon.toml`、`cizon.lock` 与 `deps/<名字>`
- 依赖缺少 `include/` 时打印一次性布局提示（不阻止添加）：header-only 库（如 doctest）可能已可通过自动 `-Ideps/<name>` 直接使用；需编译的库（如 googletest/Catch2）指路系统包管理器 + test target 的 `extern_links`

```bash
cizon add https://github.com/fmtlib/fmt --tag 11.0.2
```

### `cizon update <依赖名>`

按根目录或任一被包含子项目的 `cizon.toml` 中的 `git` / `tag` 重新解析依赖。升级和降级使用同一条命令：先改 `tag`，再执行 `update`。

- 依赖名不区分大小写，必须存在于合并后的 `[dependencies]` 集合中
- 有子项目时，`update` 只写根目录的 `cizon.lock`；`sync` 按该锁恢复合并后的依赖集
- `deps/<名字>` 有未提交改动时拒绝执行；需要保留的本地提交请先推送
- 先克隆到临时目录，成功后替换旧目录；失败时保留原有 checkout
- `build` 永远按 `cizon.lock` 的既定提交构建，不会自动追 `cizon.toml` 的新 `tag`

```bash
# 先把 cizon.toml 中的 tag 改成新版本
cizon update fmt
```

### `cizon sync`

从 `cizon.lock` 恢复所有依赖 checkout，不构建、不改 `cizon.toml`。克隆项目后用它把依赖落地（锁是唯一真相）。需要 git，不需要编译器。

`cizon sync --check` 是 CI 闸门：只校验锁与 `cizon.toml` 一致、每个 checkout 存在且位于锁定的 commit、工作区干净——不联网、不写文件；任何漂移都返回非 0。

```bash
git clone <项目> && cd <项目>
cizon sync
cizon build
# CI 中：
cizon sync --check
```

### `cizon clean`

只删除项目根目录下的 `build/`，包括其中不同 mode 与 compiler 的全部产物。若 `build` 本身是符号链接或 junction，只移除链接本身并保留目标。它不会删除 `cizon.toml`、`cizon.lock`、`deps/`、`compile_commands.json`、编辑器配置或源码。命令要求当前目录存在 `cizon.toml`，但不会校验配置内容，因此配置写错时仍能清理产物。对于真实的 build 目录，活动构建锁会直接报错而不是被忽略。

```bash
cizon clean
```

### `cizon help` / `cizon version`

`cizon help` 打印总览；`cizon help <命令>`（或 `cizon <命令> --help` / `-h`）打印该命令的详细帮助。`cizon help toml` 打印所有 `cizon.toml` 配置项的离线参考，包括默认值与约束。`cizon version` 打印版本；别名 `--version`、`-V`、`-v`。

## 构建输出

- `Compiling` / `Rebuilding g++ [n/m files]`：本次实际编译的翻译单元数 / 总数
- 编译器警告会按源文件分组：黄色 `Warning <相对路径> (编译器 版本)` 头；警告段与构建状态之间空一行，不打印装饰分割线；诊断正文中的项目绝对路径前缀会替换为相对路径，行号与错误文本保持不变
- 警告不会让构建失败；需要严格模式时设置 `[compiler] werror = true`
- 构建与 `Running` 状态写 stderr，程序 stdout 保持纯净，`cizon run > out.txt` 只包含程序输出
- `--verbose` 会在每条编译器、归档器、链接器、选中程序或 test 进程执行前向 stderr 打印 `Command`。它显示实际进程参数，包括用于原子替换的临时输出名
- ANSI 颜色按流判断：stdout 或 stderr 被重定向（管道、文件、CI）时该流自动关色；计时单位始终紧贴数字（`0.12s`），剥离转义码后的日志不会变成 `ms`
- `cizon test` 逐项打印 `Running` / `Passed` / `Failed`，最后输出 `test result: ok` 或 `FAILED`；任一 test 失败时命令退出 1，全部通过退出 0
- 开启 `compile_commands` 且 VS Code 配置缺失时，会输出一次 `Writing .vscode/c_cpp_properties.json`（stderr）并生成该文件
- `Finished` 的状态：

| 状态 | 判定 |
|---|---|
| `fresh build` | 所有翻译单元都编译了（含首次构建、flags/编译器版本变化导致的整批重编） |
| `incremental rebuild` | 只重编了一部分翻译单元 |
| `relinked` | 没有翻译单元重编，仅重链（exe/DLL）或重建归档 |
| `up to date` | 无需编译和链接 |

## 项目结构

```
project/
├── cizon.toml          # 项目配置
├── cizon.lock          # 有依赖时生成，锁定 commit
├── include/            # 公开头，自动 -I（可以不存在）
│   └── shape/          # 可选：按库名分层，减少撞名
├── src/                # 未显式配置 sources 的 bin 默认扫描目录
├── lib/                # 静态库源码示例目录；不是自动收集目录
│   └── detail/         # 私有头示例
├── tests/              # test target 的源码示例目录（需在 target 中声明）
├── deps/               # git 依赖，自动忽略
└── build/              # 构建产物
```

目录结构是约定，不是硬编码的框架：`sources` 可以指向项目内任意相对路径（文件或目录）。`src/` 只在 target 未写 `sources` 时作为 bin 的默认扫描目录；静态库、共享库必须显式写 `sources`。

### 公开头与私有头

- 项目根 `include/` 是唯一自动加入的项目公开头 `-I`；它可选，对所有 target 可见。依赖目录也会自动加入（`deps/<name>` 与 `deps/<name>/include`）
- 多库项目应把各库公共头留在库目录内（例如 `libs/net/include`），用 target 的 `include` 指向它。不要复制或搬到根 `include/`：target include 传播既保留归属，又给消费者同样的视图
- `lib/` 或实现文件旁边放私有头与实现细节，默认不在 include 路径里
- 私有头用相对路径包含，如 `#include "detail/shape_impl.h"`；不要放进 `include/`
- 不要在 `[compiler].flags` 里加 `-Ilib`：flags 是全局的，会把私有目录同时暴露给 bin
- 公共头应自包含，不要依赖私有头或实现目录
- 单 exe、没有外部消费者的项目可以把头放在 `src/` 旁边；header-only 库则全部放 `include/`
- 将来 install/export 只发布 `include/` 与库产物，不发布 `lib/` 源码与私有头

## cizon.toml

终端内可用 `cizon help toml` 查看所有配置项的离线参考。

cizon 只识别五个顶层配置段：`[project]`、`[compiler]`、`[dependencies]`、`[subproject]` 和 `[[target]]`。未知配置段、以及已知段内的未知键都会直接报错，避免 `[dependancies]`、`compiler = "..."` 这类笔误被静默忽略。

最小配置只需要项目名；默认扫描 `src/`：

```toml
[project]
name = "hello"
```

完整示例：

```toml
[project]
name = "hello"
version = "0.1.0"           # 可选；定义 CIZON_PROJECT_VERSION
edition = "c++23"           # 可选；缺省 -std=c++23
sources = ["src/main.cpp"]  # 可选；文件或目录；缺省扫描 src/
defines = ["FEATURE_X"]     # 可选；仅隐式单 bin 模式
compile_commands = true     # 可选；生成编译数据库与 VS Code 配置
vscode = true               # 可选；debug 构建时生成 .vscode/tasks.json 与 launch.json

[compiler]
cpp = "clang++"             # 可选；缺省按 g++ → clang++ 探测
flags = ["-Wall"]           # 项目源码的额外编译参数
link_flags = ["-lm"]        # 追加到 bin / 共享库链接命令末尾

[dependencies]
fmt = { git = "https://github.com/fmtlib/fmt", tag = "11.0.2" }
```

### `[project]`

| 键 | 必填 | 缺省 | 说明 |
|---|---|---|---|
| `name` | 否 | 目录名 | 项目名；决定默认 bin 名与 exe 名 |
| `version` | 否 | 无 | 定义字符串宏 `CIZON_PROJECT_VERSION`；不影响产物命名 |
| `edition` | 否 | `c++23` | 生成 `-std=...` |
| `sources` | 否 | 扫描 `src/` | 唯一 bin 的源码；仅在无 `[[target]]` 时可用 |
| `defines` | 否 | 空 | 隐式单 bin 的编译宏；与 `[[target]]` 同时使用会报错 |
| `compile_commands` | 否 | `false` | 生成 `compile_commands.json` 与 VS Code 配置 |
| `vscode` | 否 | `false` | debug 构建时生成 `.vscode/tasks.json` 与 `.vscode/launch.json`（已有文件绝不覆盖） |

- `name` 会成为文件名：不能包含路径分隔符或 Windows 保留字符，不能是 `.` / `..`、不能以 `.` 开头，也不能使用 `con`、`nul` 等设备名或 `obj` / `lib` / `deps-obj` 这些内部目录名。
- `version` 不能为空，也不能包含控制字符。声明后成为该项目自身 target 的字符串宏 `CIZON_PROJECT_VERSION`；未声明则该宏不存在（可用 `#ifdef` 判断）。改动只触发该项目 target 重编。
- 内置宏是“我是谁”而非“我给谁”：`CIZON_PROJECT_NAME`（始终定义）与 `CIZON_PROJECT_VERSION`（仅在该项目声明 `version` 时定义）由声明该 target 的 cizon.toml 计算，只拼进该 target 自己的 `compile_flags`，不进入 `defines`、不沿 `links` 传播，也不传给 git 依赖源码；根 bin 与子项目库因此各看各的名字/版本，不会冲突，消费方也不会继承依赖的身份。它们位于用户 flags 之前，`CIZON_` 前缀保留给 cizon：在 `defines`、CLI `-D` 或 `[compiler].flags` 中定义 `CIZON_*` 宏会报错。
- `edition` 在加载 `cizon.toml` 时校验：接受 98 / 03 / 11 / 14 / 17 / 20 / 23 / 26，可带 `c++` 或 `gnu++` 前缀，另接受别名 0x / 1y / 1z / 2a / 2b / 2c；裸值（如 `"17"`）会补成 `c++17`。非法值在编译器启动前直接报错
- `sources` 是项目内相对路径，可同时列文件和目录；目录会递归扫描 `.cpp` / `.cc` / `.cxx`。路径必须存在，不能是绝对路径或包含 `..`，目录也不能通过符号链接/junction 指向项目外。
- `sources` 与 `[[target]]` 互斥：一旦声明 target，源码必须写进各自的 target。省略 `sources` 时扫描 `src/`。
- `defines` 使用与 target defines 相同的 `NAME` / `NAME=VALUE` 语法，仅在无 `[[target]]` 时可用。它位于 `[compiler].flags` 之后，会被临时 CLI `-D` / `--define` 覆盖，且不会传给 git 依赖源码；有 target 时请分别写在各自的 `defines` 中。
- `compile_commands = true` 时，每次 build 生成 `compile_commands.json`；若 `.vscode/c_cpp_properties.json` 缺失还会补一份（已有文件不覆盖）。关闭后不再更新，但不会删除已生成文件。

### `[compiler]`

| 键 | 必填 | 缺省 | 说明 |
|---|---|---|---|
| `cpp` | 否 | 自动探测 | `g++` → `clang++` |
| `strict` | 否 | `false` | 展开为 `-Wall -Wextra -Wpedantic`（仅项目源码） |
| `werror` | 否 | `false` | 追加 `-Werror`（警告即错误，仅项目源码） |
| `flags` | 否 | 空 | 追加到项目源码的编译命令 |
| `link_flags` | 否 | 空 | 追加到 bin 与共享库的链接命令 |

- `cpp` 可写 `g++`、`clang++` 或完整路径；裸名 `gcc` / `clang` 归一化为 `g++` / `clang++`，`@版本` 后缀会被忽略。显式指定的编译器不可用时报错，不会回退；未指定时 g++ 缺失会回退到 clang++ 并打印提示。
- `strict` 与 `werror` 是警告策略的便利开关：`strict = true` 等价于 `-Wall -Wextra -Wpedantic`，`werror = true` 追加 `-Werror`。只作用于项目源码（不含依赖），用户 `flags` 在其后、仍可覆盖（如 `-Wno-...`）。优先用它们，而不是手抄同样的 `-W` flag。
- `flags` 作用于所有 project target 的源码，是全局的，没有任意 per-target flags；编译宏请用 target 的 `defines`。不要用 `-Ilib` 把私有目录暴露给所有 target——安装包请用 target 的 `prefix`。依赖源码按 `edition`、优化级与依赖 include 编译，不继承 `flags` 或 target `defines`。
- `link_flags` 只追加到 bin 和共享库的链接命令；静态库只归档、不链接。例如 GCC 下 `std::print` 需要 `-lstdc++exp`。

### `[dependencies]`

```toml
[dependencies]
fmt = { git = "https://github.com/fmtlib/fmt", tag = "11.0.2" }
```

- 每个依赖只支持 `git` 与 `tag` 两个键。键名即依赖名和 `deps/<名字>` 目录名，只允许字母、数字、`-`、`_`；依赖名不区分大小写，但所有文件必须使用相同的拼写。`git` 必填，`tag` 可选（省略时使用远端默认分支）。
- `cizon.lock` 是构建的唯一真相：`build` 只执行锁中已确定的提交，不会自动追随尚未 `update` 的新 `tag`。
- 依赖是项目级的，不支持 per-target 依赖；添加、更新、锁恢复与目录布局见下文[依赖与锁文件](#依赖与锁文件)。

### `[subproject]`（v0.10）

`[subproject]` 随 v0.10.0 提供。它让本地库/test 目录把 target 并入同一个根构建，无需重复声明，也无需搬动公开头。它**不是 workspace**：只有一个根 build、锁文件、compiler 和 edition；子项目没有独立的构建或发布生命周期。

根目录 `cizon.toml`：

```toml
[project]
name = "mesh"
version = "0.1.0"
edition = "c++20"

[subproject]
net = "libs/net"
storage = "libs/storage"

[[target]]
name = "mesh"
kind = "bin"
sources = ["src/main.cpp"]
links = ["net", "storage"]
```

`libs/net/cizon.toml`（`libs/storage/cizon.toml` 同理）：

```toml
[[target]]
name = "net"
kind = "static_lib"
sources = ["src"]
include = "include"
```

- 子项目只提供 `static_lib`、`shared_lib` 和 `test` target；里面写 `bin` 会在 plan 阶段报错。声明 `[subproject]` 的文件和每个子项目自身都必须至少声明一个 `[[target]]`。target 名全局唯一且不区分大小写。
- 路径必须位于根项目内，解析符号链接/junction 后也不能越界。`[subproject]` 路径相对声明它的那个 `cizon.toml` 解析；每个子项目的 `sources`、`include`、`prefix` 都相对它自己的目录解析。公开头留在所属库内，并沿 target `include` 照常传播。
- 根项目的 `[compiler]` 和 `[project].edition` 优先。子项目的 `[compiler]` 会被忽略并给出警告，不同的 edition 也会被忽略；两者都不会形成独立的工具链配置。
- 子项目的 `[dependencies]` 合并进根依赖集。依赖名不区分大小写，但所有文件必须使用相同的 key 拼写：仅大小写不同的重复项会报错，完全相同的 key 配不同的 git URL 或 tag 会报错，完全相同的声明去重。由于 checkout 从根目录克隆，子项目的 git 来源必须是绝对路径或 URL/SSH 形式，不能是相对路径。
- `cizon update <名字>` 可以更新任一被包含文件声明的依赖，但只写根目录的 `cizon.lock`。`cizon sync` 按该锁把合并后的全部依赖恢复到根目录 `deps/`；`sync --check` 不联网、不写文件，只做校验。
- 子项目可以嵌套。包含环是 plan 错误；菱形包含（两条路到达同一个规范目录）只包含一次。
- workspace/包生命周期、独立 compiler 或锁、条件化或大型 target 图、install/export 等需求请改用 CMake。

### `[[target]]`：库与 bin

一个项目可以带静态库、共享库 target，以及一个或多个 bin / test target：

```toml
[[target]]
name = "shape"
kind = "static_lib"
sources = ["lib/shape.cpp"]   # 必填；文件或目录（目录递归扫描）
include = "lib/shape/include" # 可选公共头根目录；通过 public 链接边导出
defines = ["SHAPE_DIAGNOSTICS"] # 可选编译宏；通过 public 链接边导出

[[target]]
name = "shape_dll"
kind = "shared_lib"
sources = ["capi"]            # 必填；C ABI 包装层源码
links = ["shape"]             # 打进 DLL 的静态库

[[target]]
name = "app"
kind = "bin"
sources = ["src"]             # 可选；缺省扫描 src/
links = ["shape_dll", "shape"]  # 先静态归档，再共享库 import lib

[[target]]
name = "worker"
kind = "bin"
sources = ["worker"]
links = ["shape"]

[[target]]
name = "shape_test"
kind = "test"
sources = ["tests"]
links = ["shape"]                       # 只链接项目内库
prefix = "deps/.install/googletest"     # 已安装包根目录；cizon 由此推导 -I/-L
extern_links = ["gtest_main", "gtest"]  # 外部已安装库，按声明顺序映射为 -l
```

声明第一个 `[[target]]` 会把项目从隐式模式切到显式模式：`src/` 自动生成的 bin 不再存在。最小迁移只需一个块（单个 bin 使用项目名，省略 `sources` 仍扫描 `src/`）：

```toml
[[target]]
kind = "bin"
```

每个 target 支持八个键：

| 键 | 必填 | 说明 |
|---|---|---|
| `name` | 视情况 | 单个 bin 可省略，默认项目名；库、test 和多个 bin 必须显式命名 |
| `kind` | 是 | `bin` / `static_lib` / `shared_lib` / `test` |
| `sources` | 视情况 | bin 可省略并扫描 `src/`；库和 test 必填且不能为空 |
| `include` | 否 | 项目内公共头根目录；库只沿 `visible = "public"` 的链接边传播给消费者，bin/test 只作用于自身 |
| `defines` | 否 | `NAME` 或 `NAME=VALUE` 形式的编译宏；库只沿 `visible = "public"` 的链接边传播，bin/test 只作用于自身 |
| `links` | 否 | bin/test 链接的项目内库、共享库打包的静态库，或静态库的静态依赖。裸名字为私有；`{ name = "lib", visible = "public" }` 才外传该依赖的接口 |
| `prefix` | 否 | 已安装包根目录；cizon 为该 target 展开 `-I<prefix>/include`（编译）与 `-L<prefix>/lib`（链接） |
| `extern_links` | 否 | 仅 test target：外部库名，链接时映射为 `-l<name>` |

规则：

- 不写 `[[target]]` 时就是传统的单可执行项目，源码来自 `[project].sources` 或 `src/`
- 写了 `[[target]]` 后隐式 bin 消失：每个 target 自己声明源码，`[project].sources` 会被拒绝；至少需要一个 target，纯库项目合法
- 支持纯库项目：`build` 产出声明的库，`run` 明确报告没有 bin，`test` 报告 `no test targets`。需要验证库时建议加 test target；需要 install/export 给其他项目使用的库请交给 CMake
- `src/` 中未被任何 target 编译的源文件会触发警告，因为隐式构建已不再接管它们
- 只有一个 bin 时 `name` 可省略并默认项目名；多个 bin 时每个都必须显式命名；test 必须显式命名
- test target 与 bin 共用编译/链接链路，但只由 `cizon test` 构建和执行；`build` / `run` 忽略它。没有 bin 的项目（test-only 或纯库）可以正常 `build`：构建库，不产出 exe，也不报错
- test 源码永不定义 `-DNDEBUG`，防止 `assert` 测试被编译掉后静默通过；release 构建会为项目与依赖源码定义 NDEBUG，而 `cizon test --release` 仍会从 test 源码中剥离它。因此带 assert 的 inline 头在 test 与库 TU 之间可能不一致；优先保证测试有效是接受的取舍
- `extern_links` 只允许 test target；cizon 不探测、不下载、不锁版本；`-l<name>` 解析失败会给出安装提示
- `extern_links` 按声明顺序追加；静态库依赖方在前（gtest_main 依赖 gtest，因此写 `["gtest_main", "gtest"]`）
- `prefix` 声明已安装包根目录（项目内相对路径，必须存在）；cizon 只为该 target 推导 `-I<prefix>/include` 与 `-L<prefix>/lib`，消费已安装库无需手写搜索路径 flag。它假设标准 `include/` + `lib/` 布局。`prefix` 是输入侧且不传播：库的公开头必须自包含，或通过项目级依赖获得外部 include。外部构建/安装产物放在 `deps/.build/<name>` / `deps/.install/<name>`，不要铺在项目根
- test target 的产物位于 `build/<mode>-<compiler>/`（Windows 为 `<name>.exe`，Linux 为 `<name>`），对象在 `build/<mode>-<compiler>/test-obj/<name>/`，与 bin 的 `obj/` 完全隔离
- target 名大小写不敏感且不能重复，还必须满足文件名校验：不能是 `obj` / `lib` / `deps-obj`、不能以 `.` 开头、不能使用 Windows 设备名等；target 名叫 `shared` 是允许的，内部目录是 `.shared`
- `sources` 必须是项目内相对路径（不能是绝对路径或包含 `..`）；文件或目录均可，目录递归扫描；允许跨目录同名源文件
- `include` 在自动的项目根 `include/` 之上增加 target 自己的公共头根目录；路径必须存在、是目录、在项目内，且不能是项目根。缺失路径在 plan 阶段直接报错，不拖到编译
- cizon 会检查根 `include/`、自动加入的依赖 include 根，以及 target/库的 `include` 根中的公开头相对路径冲突。根 `include/` 遮蔽已链接库/依赖的头，或多个已链接库的 include 根出现同名头，都会在 plan 阶段报错；Windows 上比较不区分大小写。两个依赖 include 根之间的冲突仍然允许，按依赖搜索顺序处理
- include 目录的符号链接/junction 也会参与重复检查，解析后必须仍在项目内；环保护会避免重复扫描
- 对 `static_lib` / `shared_lib`，`include` 是公共输出：库自己的源码使用它，消费者只通过 `visible = "public"` 的链接边（可传递）继承；私有边仍链接归档但不导出头文件；对 bin/test 只作用于自身
- `defines` 接受 `NAME` 或 `NAME=VALUE` 形式的简单对象宏，宏名必须是 ASCII 标识符，且不带 `-D` 前缀。库的 defines 沿直接/间接 `visible = "public"` 的链接边传播；bin/test 的 defines 只作用于自己的源码
- target defines 位于 `[compiler].flags` 之后，并会覆盖项目 target 的全局同名定义，且不产生重定义警告。git 依赖源码不继承它们。同一链接闭包内的相同定义去重；同一宏配不同值会在 plan 阶段报错。CLI `-D` / `--define` 在最后追加，仅对当前进程临时覆盖这些定义
- test 源码会在 defines 传播后剥离 `NDEBUG`，即使库或 test target 自己声明了它；release 库与普通 bin 仍会收到该定义
- `static_lib` 可以链接已存在的 `static_lib`（默认私有，显式 `visible = "public"` 才外传接口）；`shared_lib` 只能链接已存在的 `static_lib`；每个 `bin` / `test` 可以混合链接静态库与共享库，链接时先静态归档，再 import lib。私有依赖的归档仍会进入最终链接，否则其符号无法解析；隐藏的只是接口
- 静态依赖图内的链接顺序按“依赖方在前”自动推导，消费者无需手排归档顺序；出现环直接报错（cizon 不加 `--start-group`）
- `links` 必须引用配置中已存在的 target，重复条目会报错；共享库不能链接其他共享库，DLL 之间的传递依赖交给 CMake
- `include` 与 `prefix` 方向相反：`prefix` 是消费已安装包的输入（只给该 target 加 `-I`/`-L`，不传播）；`include` 是 target 自己的公共输出，沿 `visible = "public"` 的链接边传播
- 公共头放项目根 `include/` 或 target 的 `include` 根；库的私有头可放在源文件旁边
- 静态归档使用 `ar`（g++）或 `llvm-ar`（clang++）；产物为 `build/<mode>-<compiler>/lib/<name>/lib<name>.a`
- 共享库在 Windows 产 `build/<mode>-<compiler>/<name>.dll`，import lib 在 `build/<mode>-<compiler>/.shared/<name>/`；在 Linux 产 `build/<mode>-<compiler>/lib<name>.so`
- Windows 下 MinGW 使用 `lib<name>.dll.a`，clang++（MSVC target）使用 `<name>.lib`；cizon 显式传 import lib 参数
- Linux 下可能进入 `.so` 的对象（依赖对象、静态库、共享库自身）以 `-fPIC` 编译；消费者按名链接 `.so` 并带 `-Wl,-rpath,$ORIGIN`，exe 在自身目录找到它，无需 `LD_LIBRARY_PATH`
- Linux `.so` 带无版本 SONAME（`lib<name>.so`），消费者不依赖链接时的路径拼写；带版本的 SONAME / SOVERSION 仍属于 install/export，交给 CMake
- 导出使用显式 C ABI：`extern "C"` 搭配 Windows 的 `__declspec(dllexport)` 或 Linux 的 `__attribute__((visibility("default")))`（生成的 shared 模板包含两种分支）。cizon 不自动导出符号、不生成绑定，也不保证 C++ ABI
- MinGW 下 `shared_lib` 默认静态链接运行库，DLL 不依赖 `libstdc++`/`libgcc`/`libwinpthread`，Python `ctypes` 无需改 PATH。保持 C ABI 边界：DLL 与 exe 各有一套静态运行库时，不要跨边界传 C++ 对象或异常
- 每个 bin 产出 `build/<mode>-<compiler>/<name>`（Windows 为 `<name>.exe`）；`cizon run <bin>` 会构建全部 bin 后运行指定项，只有项目恰好一个 bin 时才能省略名字
- 不支持 `run --all`：cizon 不做多进程监督；IPC/多进程测试请用 shell/Python harness
- 对象路径镜像源相对路径：单 bin 为 `obj/<项目相对路径>.o`；多 bin 为 `obj/<bin>/<项目相对路径>.o`；静态库为 `lib/<name>/obj/...`，共享库为 `.shared/<name>/obj/...`，依赖对象在 `deps-obj/<dep>/`
- 同一目录下同名 stem（如 `util.cpp` + `util.cc`）仍会报错；改名即可
- `new` / `init` 默认生成隐式单可执行骨架；`--kind static_lib|shared_lib` 生成 target 模式的库项目（`include/<name>/`、`src/`、`tests/`），公共头保持库内归属

### 测试框架接入

`cizon test` 不认识框架，只按进程退出码判断。常见接入方式：

- **gtest（系统包）**：`pacman -S mingw-w64-ucrt-x86_64-gtest`，test target 写 `extern_links = ["gtest_main", "gtest"]`；UCRT64 的 sysroot 已包含头文件。
- **doctest / Catch2 v2（header-only）**：把单头文件放进 `include/`（例如 `include/doctest/doctest.h`），在测试源中定义 `DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN` 或 `CATCH_CONFIG_MAIN`，不需要 `extern_links`。
- **Catch2 v3（编译库）**：系统安装后写 `extern_links = ["Catch2Main", "Catch2"]`；没有系统包时用 CMake 构建，cizon 不负责下载或构建框架。

库名顺序按依赖方在前；静态库链接顺序敏感，gtest 必须写成 `gtest_main` 在前。

### 从 Python 调用 DLL

```python
import ctypes

lib = ctypes.CDLL("build/debug-g++/shape_dll.dll")
print(lib.shape_area(3, 4))   # DLL 导出的 extern "C" 函数
```

Python 只需要 DLL；import lib 面向 C/C++ 消费者。Python 与 Rust `libloading` 都依赖 C ABI。Rust 若在链接期使用 import lib，需要匹配工具链：MinGW 用 `.dll.a`，MSVC 用 `.lib`。直接导出 C++ ABI 不在当前契约内；请用 C 包装或纯虚/opaque handle 接口。

## 依赖与锁文件

```bash
cizon add https://github.com/fmtlib/fmt --tag 11.0.2
cizon update fmt
```

- `cizon.lock` 是机器文件，锁定的 commit 是唯一真相；`build` 只执行锁里已经确定的事。
- `add` / `update` 做浅克隆；`build` 在 `deps/` 缺失时按锁恢复。
- 升级/降级都只改 `cizon.toml` 里的 `tag`，再运行 `cizon update <名字>`。
- `update` 会替换整个 `deps/<name>`；目录有未提交改动时会拒绝。需要保留的本地提交请先推送到远端并更新 `cizon.toml` 后再更新。
- 依赖约定布局：`include/` 头文件 + 平铺的 `src/*.cpp`。cizon 会 checkout git 源码并直接编译这些源文件，但不执行依赖自带的构建系统或安装步骤。其他布局请使用 CMake。
- `deps/<name>` 缺少 `include/` 时，`add` 会给出一次性布局提示（后续 `build`/`test` 不再重复刷屏）：header-only 库可能已可用，需编译的库改用系统包管理器 + `extern_links`，或 vendor header-only 框架。
- 依赖源码对象会链接进 bin 与每个共享库；依赖是项目级的，不支持 per-target 依赖。
- 外部依赖若需自行 cmake 构建/安装，构建树与安装产物放在 `deps/.build/<name>`、`deps/.install/<name>`，不要散落在项目根；项目根只保留源码目录 + `deps/` + `build/`。
- `cizon.toml`、`cizon.lock` 的 git/tag、`deps/` 的 HEAD 与工作区不一致都会大声报错；任一依赖目录缺失时按锁恢复，不静默自愈。

## 编辑器（clangd / VS Code）

在 `cizon.toml` 中开启：

```toml
[project]
compile_commands = true
```

运行 `cizon build` 后，项目根会生成 `compile_commands.json`，包含项目源与依赖源的完整编译参数。关闭 `compile_commands` 后 cizon 不再更新数据库、也不再生成 VS Code 配置；两份文件若不再需要请手动删除。

微软 C/C++ 扩展不会自动读取 `compile_commands.json`。因此开启 `compile_commands` 后，若 `.vscode/c_cpp_properties.json` 不存在，cizon 会顺手生成一份，指向编译数据库、探测到的编译器与 `include/`；已有文件一律不覆盖，删掉后下次 build 会重新生成。写入失败时构建继续，只打一条警告。clangd 不读这个文件。新项目的 `.gitignore` 已忽略它；老项目若不想提交机器相关的编译器路径，请自行补上该行。

如果 clangd 在数据库生成之前就已经在运行，需要重启一次语言服务（VS Code：`clangd: Restart language server`）；之后数据库更新会被自动感知。MinGW/g++ 环境下 clangd 若仍找不到标准库，可在 clangd 参数中加 `--query-driver=<g++.exe 路径>`。

## 调试（VSCode）

`cizon build` 默认是 debug 构建（`-g`），产物路径固定，但断点调试需要 VSCode 的调试扩展（cpptools + gdb）接管进程；`cizon run` 本身只是直接执行产物。

设置 `[project] vscode = true` 后，每次 debug 构建都会按当前 plan 写入 `.vscode/tasks.json` 与 `.vscode/launch.json`：每个 bin 生成一个 `cppdbg` + gdb 配置，指向 `build/debug-<编译器>/<bin>`，`preLaunchTask` 为 `cizon: build`。文件只在缺失时创建，绝不覆盖已有配置。找到 gdb 时会填入 `miDebuggerPath`（先查编译器 bin 目录，再查 PATH），否则省略并给出警告。它与 `compile_commands` 是两个独立开关——都打开才有完整 IntelliSense。release 构建不生成调试配置。

生成内容与以下手写示例等价：

`.vscode/tasks.json`：

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "cizon: build",
      "type": "shell",
      "command": "cizon",
      "args": ["build"],
      "options": { "cwd": "${workspaceFolder}" },
      "problemMatcher": ["$gcc"]
    }
  ]
}
```

`.vscode/launch.json`：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "cizon: debug (g++)",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/debug-g++/hello.exe",
      "args": [],
      "stopAtEntry": false,
      "cwd": "${workspaceFolder}",
      "environment": [],
      "externalConsole": false,
      "MIMode": "gdb",
      "miDebuggerPath": "C:/Users/<user>/msys2/ucrt64/bin/gdb.exe",
      "preLaunchTask": "cizon: build"
    }
  ]
}
```

- 启用生成后，`program` 与 `<mode>-<compiler>` 作用域由 plan 自动填入；只有启用前就手写过文件时才需要自己改
- 若没找到 gdb，请手动补 `miDebuggerPath`；`cizon` 不在 PATH 时把 task 的 `command` 改成完整路径
- g++/MinGW 用 `cppdbg + gdb`；clang++（MSVC target）需要 cpptools 的 `cppvsdbg` 或 LLDB 扩展，配置方式不同
- MSYS2 UCRT64 下用 `pacman -S mingw-w64-ucrt-x86_64-gdb` 安装 gdb
- 用 `--release` 的产物调试体验较差；断点调试请使用默认 debug

## 增量与沙盒

- 源文件或头文件（经 `.d` 解析）变新：只重编受影响的文件
- 项目源码的编译参数（edition、优化级、`[compiler].flags`、依赖 include 集合）变化：项目对象失效并重编；依赖源码只跟随 edition、优化级与依赖 include，不继承 `[compiler].flags`
- 对象路径镜像源相对路径；旧版本对象布局会在首次构建时被识别并全量重编一次
- test target 的对象在 `build/<mode>-<compiler>/test-obj/<name>/`，链接状态独立；`cizon test <name>` 只构建选中的 test，不影响其他 test 的产物
- test 源码使用剔除 `-DNDEBUG` 后的编译参数；`extern_links` 变化会改变链接指纹并触发重链
- target include 路径变化：受影响的 target 与消费者失效并重编
- 链接输入（对象清单、静态库归档、`extern_links`、`link_flags`）变化：强制重链
- 静态库源变化：只重建对应归档并重链；只改 bin 不会重建归档
- 共享库源变化：重链 DLL；import lib 指纹不变时不重链 bin；导出变化才重链 bin
- 删除或重命名 target 会清理对应的 exe、归档/DLL、import lib 与状态文件
- 编译器版本变化：`build/<mode>-<compiler>/` 整目录作废
- 项目级锁（`build/.cizon-build.lock`）会拒绝第二个并发 build；确认没有 build 在运行时才删除陈旧锁文件

## 故障排查

### GCC 下使用 `<print>` / `std::println` 链接失败

报错形如：

```
undefined reference to `std::__open_terminal(_iobuf*)'
undefined reference to `std::__write_to_terminal(void*, std::span<char, ...>)'
```

原因：libstdc++ 把 C++23 `<print>` 头里的函数归入实验库 `libstdc++exp`，需要显式链接；g++ 不会自动添加这个库。这是 libstdc++ 的打包方式，不是 MinGW 独有，也不是 cizon 的问题。

在 `cizon.toml` 的 `[compiler]` 中把它写进链接参数：

```toml
[compiler]
link_flags = ["-lstdc++exp"]
```

cizon 会把 `link_flags` 追加到链接命令末尾，加上后 `std::print` / `std::println` 即可正常链接。

替代方案：

- 改用 clang++（MSVC 目标，使用 MSVC STL）：不需要额外库；若 clang++ 仍使用 libstdc++，同样需要 `-lstdc++exp`
- 不使用 `<print>`，改用 `std::format` + `std::cout`

### 运行时 DLL 版本冲突（Windows）

症状：exe 启动即退出 `0xC0000135`（缺 DLL）或 `0xC0000139`（DLL 入口点缺失）。后者通常是 PATH 中较旧的 `libstdc++-6.dll` / `libgcc_s_seh-1.dll`（例如 Git for Windows 自带的 MinGW）遮蔽了编译器自带的运行库，gtest 等引用新符号的库会在启动时失败。

cizon 在 `run` / `test` 启动子进程时会把编译器 bin 目录置于 PATH 最前，主动规避这种遮蔽。若仍出现（例如直接双击 exe），把编译器 bin 目录放到 PATH 前面，或用 `-static` 链接。

## 使用注意

- 使用 `[[target]]` 时至少声明一个 target；纯库与 test-only 项目都合法。`cizon run <bin>` 只运行 bin，只有恰好一个 bin 时才能省略名字
- `cizon test` 只构建并运行 test target；全部退出 0 时命令返回 0，否则返回 1；没有 test target 时返回 0 并打印 `no test targets`
- test target 永不定义 `-DNDEBUG`；测试框架由用户提供，外部库通过 `extern_links` 显式接入
- 不支持 `run --all`；多进程/IPC 编排请放在外部 harness
- 静态库产物是 `.a`（GNU 归档）；Windows 下 `shared_lib` 产出 DLL 与 import lib，Linux 下产出 `.so` 且没有 import lib
- 共享库通过 C ABI 给 Python/Rust 使用；不保证直接导出 C++ ABI
- 多个 DLL 与 exe 放在同一目录，Windows loader 不需要额外 PATH
- 项目根 `include/` 是唯一自动加入的项目公开头 `-I`；target 的 `include` 显式声明并只沿 public `links` 边传播，依赖目录也会自动加入。私有头不要放进这些目录，也不要用全局 `-Ilib` 暴露
- `sources` 必须是项目内相对路径；旧对象布局首次构建会全量重编一次
- `[project].version` 用于定义 `CIZON_PROJECT_VERSION`，但不影响产物命名
- 项目级锁（`build/.cizon-build.lock`）会拒绝第二个并发 build；确认没有 build 在运行时才删除陈旧锁文件
- 关闭 `compile_commands` 不会删除已有的 `compile_commands.json` 或 `.vscode/c_cpp_properties.json`，不再需要时手动删除
- 配置段或已知段内的未知键会直接报错，不会静默忽略
- 编译器警告（例如忽略 `[[nodiscard]]` 返回值）不会让构建失败；需要严格模式时设置 `[compiler] werror = true`
- 多个 bin/test target 的 sources 重叠（递归目录常见）会打印警告；多个 `main` 会链接失败，请用显式文件或独立目录
- `run`/`test` 启动子进程时自动把编译器 bin 目录置于 PATH 最前，避免旧运行库 DLL 遮蔽（见故障排查）

## 后续改进与已知问题

尚未承诺的事项按真实需求与 AGENTS.md 的闸门推进。

### 调试集成（已实现）

目标是让断点调试成为一等开发体验，但 **cizon 不实现调试器、DAP/MI 协议或断点 UI**；断点、变量和调用栈仍由 gdb / lldb / cppvsdbg 负责。

- 产物契约：默认 debug `-g`、不 strip，产物路径固定为 `build/debug-<compiler>/<bin>`
- `cizon run` 保持直接执行，不改成调试器启动器；调试通过编辑器的 launch 配置 + `preLaunchTask` 构建
- 已实现：`[project] vscode = true`（默认关闭）在 debug 构建时按当前 plan 生成 `.vscode/launch.json` 与 `.vscode/tasks.json`；没有新增 `debug` 命令
- 生成策略非破坏：已有文件不覆盖；目标改名/切编译器后需删除文件再构建才会重新生成
- 本版调试器选择：g++/clang++（GNU 驱动）→ `cppdbg` + gdb；clang-cl/MSVC（`cppvsdbg`/PDB）与 LLDB 仍在边界外
- 测试覆盖配置内容、作用域/路径、已有文件不覆盖、找不到 gdb 时警告，不需要真正启动调试器
- 终端内 `cizon run --debug` 不能提供 VSCode 断点，不作为替代方案

### 可靠性

- exe、构建状态、`cizon.lock` 与 `compile_commands.json` 通过同目录临时文件替换；Unix 为原子 rename，Windows 先删除旧文件再 rename
- 关闭 `compile_commands` 不清理已生成的 `compile_commands.json` 与 `.vscode/c_cpp_properties.json`；需手动删除
- 删除依赖后 `cizon.lock`/`deps/` 不自动清理；可能需要独立的 remove 命令（会触发二级闸）

### 诊断与工程

- 配置结构错误来自 serde，`unknown field` 等提示为英文（低优先级风格项）
- Windows 测试本地跑；tag 触发的 Linux CI 跑完整套件
- `rustfmt`/`clippy` 尚未接入
- CTest 的 labels / fixtures / parallel / timeout / 报告文件等按真实需求再做

### 等真实需求再开

- 任意 per-target 编译 flags、PRIVATE/INTERFACE 宏定义、条件化 target 选择
- install/export、一次性 CMake 导出命令
- MSVC、交叉编译、外部包管理
- 编译器常见安装目录发现与版本选择

## 什么时候该用 CMake

Cizon 面向中小型项目（一个或多个 bin，可带静态库/共享库 target，支持无环的静态库公共依赖及其 include 传播）。v0.10 的 `[subproject]` 边界允许在单一根构建下组合本地库/test，但不提供独立的包生命周期。出现以下需求时，请直接使用 CMake：

- 具有独立构建、compiler、锁或发布生命周期的 workspace/monorepo 包
- 条件化或非常庞大的 target 图、任意 per-target 编译 flags、PRIVATE/INTERFACE 宏定义、生成源码
- install/export/find_package/打包发布、DLL 版本号/SONAME
- 共享库依赖共享库、直接分发 C++ ABI
- 代码生成（protobuf、Qt moc）、自定义构建步骤
- MSVC、交叉编译、复杂工具链条件
- vcpkg / Conan 等外部包管理

这些目前都不支持

## 开发

```bash
cargo test
cargo build --release
```

单 crate，仅依赖 `serde` 与 `toml`；不引入 clap / rayon / sha2。
功能与修复提交到 `dev`，确认可发布后合入 `main`。

推送 `v*` 标签会触发 `.github/workflows/release.yml`：构建 Windows 与 Linux 二进制，在 Linux 上跑测试套件（`.so` 支持的唯一门禁），上传 `cizon-v<version>-windows-x86_64.exe` 与 `cizon-v<version>-linux-x86_64` 及 SHA-256 文件，并创建或更新 GitHub Release。手动触发可指定已存在的 tag（例如 `v0.13.1`）。Windows 测试仍在本地跑。

更详细的边界、闸门与路线见[AGENTS.md](AGENTS.md)。
