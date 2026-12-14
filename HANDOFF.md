# 交接说明（给另一台电脑上的 WorkBuddy）

> 项目：黑猫 6.14 → x64 单 exe 外壳 + V1 老包转换（路线 A）
> 打包版本：**6.14.3**，git HEAD `9c015d5`，最新构建 tag `build-20261214-10`，
> 交接基线 tag `handoff-20261214-1`
> 打包日期：2026-12-14

---

## 0. 接手第一步（务必按这个顺序读）

1. **本文件 `HANDOFF.md`** —— 目录、环境、命令、边界。
2. **`blackcat64/docs/CONTEXT.md`** —— 压缩后的完整上下文（决策、格式事实、偏移、验收状态、环境坑）。**这是主要续接点**，不需要读历史对话。
3. **`blackcat64/docs/PATCH-notes.md`** —— 完整逆向记录，§1–§13，含字节偏移、反汇编证据、每次失败的根因与教训。改代码前必读对应章节。
4. **`.workbuddy/memory/2026-12-14.md`** —— WorkBuddy 当日记忆（侦察事实、用户决策、阶段性结论）。放在 `.workbuddy/` 下是为了让新会话的 WorkBuddy 自动带上。
5. `docs/PLAN-x64-单exe.md`、`docs/GRILL.md` —— 最初的路线规划与自评（路线 B/C 尚未做）。
6. `blackcat64/README.md` —— 面向使用者的功能/命令/构建说明。

**不要删 `.workbuddy/`**：它不是临时缓存，是项目记忆。

## 1. 目录结构

```
<解压目录>/
├─ HANDOFF.md                 本文件
├─ MANIFEST.txt                包内文件清单 + SHA256（校验用）
├─ .workbuddy/memory/           WorkBuddy 项目记忆（保留）
├─ docs/                        PLAN / GRILL
├─ work/recon-notes/            精简后的文本侦察证据（脚本、日志、tsv、asm）
├─ work/KoishiEx-master/        上游开源源码（去掉 63MB 的 .sdf 缓存）
└─ blackcat64/                 ★ 工程仓（git 在此目录内）
   ├─ .git/                     完整历史 + tag build-20261214-1 .. -10
   ├─ *.go / go.mod            Go 源码（main/dialog/patches/legacy/oodle/
   │                            peimport/hookconvert/main_test）
   ├─ hook/hook.c               x86 hook DLL 源码
   ├─ payload/                 内嵌原始二进制（原版 6.14.1，补丁在释放时应用）
   ├─ payload.manifest.tsv      10 个 payload 文件的哈希基线
   ├─ tools/                    构建、验收、侦察、转换工具（见下）
   ├─ docs/                      CONTEXT.md / PATCH-notes.md / GRILL / PLAN
   ├─ README.md
   └─ dist/                     只保留当前版本两个 exe
```

## 2. 环境依赖（另一台电脑需准备）

| 依赖 | 用途 | 获取/安装 |
|---|---|---|
| Windows x64 + PowerShell 5.1+ | 构建脚本、注册表关联、验收 | 系统自带 |
| **Go 1.23+ (x64)** | 编译启动器 | 解压到 `%USERPROFILE%\.workbuddy\tools\go`，或设 `GOROOT`。`tools/build.ps1` 按此顺序找 `go.exe` |
| Python 3.x | `tools/*.py`、验收 | 系统 Python 即可 |
| Python 包 `pefile` | `verify.py` [8]/[11] 解析 PE | `pip install pefile` |
| Python 包 `ziglang` | 仅在 **DLL 缺失或改过 `hook/hook.c`** 时需要，提供 `zig cc -target x86-windows-gnu` | `pip install ziglang` |
| Python 包 `capstone`（可选） | `analyze_dump.py` 反汇编崩溃点 | `pip install capstone` |

不需要 gcc / MSVC / Visual Studio。本机就是靠 `ziglang` 自带的 clang+lld 交叉编出 x86 DLL 的。

**运行时**（用户机器）：已安装 DNF 客户端，且能找到 `oo2core_9_win64.dll`（Oodle 压缩用，由 `oodle.go` 从客户端目录加载；不随包分发 RAD DLL）。启动器把 payload 释放到 `%LOCALAPPDATA%\BlackCat64\app`。

## 3. 常用命令

```powershell
cd blackcat64
git status                    # 应为干净
git tag -l                     # build-20261214-1 .. -10
go vet ./...
go test ./...                  # 4 个纯函数回归测试
powershell -NoProfile -ExecutionPolicy Bypass -File tools\build.ps1
python tools\verify.py         # 11 项验收（含真机等价的 IAT 重定向测试）
```

`build.ps1` 从 `main.go` 的 `launcherVersion` 读版本号，产出
`dist\BlackCat64-v<版本>.exe` 与 `-dbg.exe`；`verify.py` 也从同一处读来定位产物。
**发新版只需改 `main.go` 一行**，文件名、`-version` 输出、验收脚本自动一致。
改过 `hook/hook.c` 才需要手动跑 `python tools\build_hook.py`，并把
`payload/blackcat64_hook.dll` 与 `payload.manifest.tsv` **一起提交**（zig 输出带时间戳，不可复现）。

`tools/` 主要工具：`build.ps1`（构建）、`verify.py`（11 项验收）、
`build_hook.py` / `hook_test.c`（x86 DLL 与离线回归）、`build_fixture.py`（合成 V1 样本）、
`v2pack.py` / `oodle_codec.py` / `legacy_npk.py`（NPK 格式研究与往返自证）、
`npk_probe.py` / `npk_repair.py` / `bc_probe.py` / `analyze_dump.py`（侦察/排障）、
`prepare_payload.py`（payload 准备）、`convert-legacy.bat`（拖放转换，历史工具）。

注：`build.ps1` 必须保持**纯 ASCII**（Windows PowerShell 5.1 会把无 BOM 的 UTF-8 中文注释按 ANSI 读坏）。

## 4. 当前状态

**已完成并验证**：x64 单 exe 外壳、6 处字节补丁（含 LAA）、V1 名字密钥修正、
V1→V2 离线转换、`-convert` / `-convert-quiet`、双击直接选包打开、
启动器内嵌转换、**主程序自己的「系统菜单→打开」也自动转换**。

最后一项的曲折值得知道：v0.7.0 拦 `GetOpenFileNameW`（10/10 自动化通过），
但真人实测失败——黑猫用 **Vista 风格 IFileDialog(COM)**，不走那个 API。
6.14.3 改为在主程序 IAT 换掉 `KERNEL32!CreateFileW`：只读打开 `.npk` 时先静默转换再
重定向到 `*.converted.npk`，与对话框类型无关。菜单、命令行、拖放、最近文件全覆盖。
完整证据见 `PATCH-notes.md` §13；`verify.py` 新增 [10]「主程序带老包参数启动」的
真机等价测试和 [11] 版本号一致性，专门防止再次「装上但没生效」。

**验收**：`go vet` 无告警、`go test` PASS、`tools/verify.py` **11/11 PASS**。
真实用户目录实战（24 MB 的 `sprite_interface(1).NPK`）：标题
`恋恋のEx黑猫版.6.14.3`、无「内存不足」弹窗、日志出现 `CFW redirect`、第二次命中缓存。
菜单路径也已用键盘输入自动化复现通过。

**产物**：`dist\BlackCat64-v6.14.3.exe` 15,734,272 B，SHA256 `9ae8a96f…232872550b`；
`-dbg.exe` 同尺寸。版本号在文件名、`-version`、主窗口标题、PE FileVersion/ProductVersion 四处一致。

**已知边界 / 待办**：
- 内核仍是 32 位 `blackcat.exe`，**2 GB/4 GB 地址空间上限仍在**（LAA 已开），路线 B/C 未做。
- 保存（`GetSaveFileNameW`）不拦；主程序从一开始读 `*.converted.npk`，原 V1 文件不会被覆盖。
- 换文件名后需重新跑 `BlackCat64-v6.14.3.exe -assoc`（HKCU 里存的是完整路径）。
- 想做视觉最终确认：启动新版 → 系统菜单→打开 → 选 V1 老包。
- 版本资源无公司名/数字签名；Win7 未验证。

**红线（用户确认）**：只操作磁盘文件，不注入 DNF 进程、不碰 ACE、不做校验绕过。

## 5. 本次清理了什么 / 如何重建

为精简空间，交接前删除的都是**可再生中间产物**，未动任何源码、git 历史、payload 与文档：

| 删除项 | 体积 | 重建方式 |
|---|---|---|
| `work/KoishiEx-master/KoishiEx.sdf`（VS IntelliSense 缓存） | 63.5 MB | 打开 VS 自动生成；源码已保留 |
| `work/KoishiEx.tar.gz` | 22 MB | `https://codeload.github.com/Lucky-Koishi/KoishiEx/tar.gz/refs/heads/master` |
| `work/hookruntest*` / `hookselftest` / `recon` / `probe` 等释放副本 | ~100 MB | 由 payload 或 `-extract-only` 释放 |
| `work/*.npk` 副本、`legacy_out2/3` 解码 PNG、`_chk.exe` / `bc_picktest.exe` | ~90 MB | `tools/legacy_npk.py` / `build_fixture.py` 可再生成 |
| 截图 PNG/BMP、`_testhook.*`、zig 中间产物 | ~15 MB | 可再生 |
| `dist/BlackCat64-v0.7.0*.exe`（两个旧版） | 30 MB | 从 tag `build-20261214-9` checkout 后 `tools/build.ps1` 重建 |
| `blackcat64/tools/_hookbuild/`（gitignore） | 小 | `python tools/build_hook.py` |
| 根目录 `nul`（Git Bash 下 `2>nul` 误建的 COFF 垃圾文件） | 10 KB | 无 |

保留了 `work/recon-notes/`（纯文本侦察脚本/日志/tsv/反汇编片段）与
`work/KoishiEx-master/` 源码，作为 §12/§13 的证据来源。
`work/KoishiExAPI/`（闭源 API 的 .lib）未随包分发，仅有 `KoishiEx.h` 的要点已写进 CONTEXT/PATCH-notes。

## 6. 校验交接包

`MANIFEST.txt` 列出包内每个文件的相对路径、字节数与 SHA256（402 项）；
`HANDOFF.md` / `CONTEXT.md` / `PATCH-notes.md` / `.workbuddy/memory/2026-12-14.md`
四项必须存在。唯一不参与哈希校验的是 `blackcat64/.git/index`——它是 git 暂存区缓存，
**必须随包分发**（否则新机首次 `git status` 会把全部文件报成「已删除 + 未跟踪」），
但 git 运行时会刷新它，故列为可变例外。

解压后进入 `blackcat64/` 应得到：`git status` 干净、`git tag -l` 11 个 tag
（`build-20261214-1` .. `-10` 与交接基线 `handoff-20261214-1`）、`git ls-files` 43 项、
`BlackCat64-v6.14.3-dbg.exe -version` 输出 `BlackCat64 launcher 6.14.3`。
换行由 `.gitattributes` 的 `eol=lf` / `eol=crlf` 显式锁定，与另一台电脑的
`core.autocrlf` 设置无关。

（打包时已在全新临时目录解压并按上述步骤实测通过。）
