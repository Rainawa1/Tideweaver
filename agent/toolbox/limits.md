# 硬限制（事实与可用替代）

| 限制 | 具体表现 | 可用替代 / 事实 |
|---|---|---|
| **无通用外网** | `curl https://pypi.org` 超时；只有题目 `container_addr` 与平台 API 可达 | 镜像内已装工具（见 `inventory.md`） |
| **无联网安装** | `pip install x` 无法访问源；`apt-get install` 无网络 | 运行期依赖已冻结，使用 `inventory.md` 已列库 |
| **无 C 编译器链** | 没有 `gcc` / `g++` / `cc` / `make`；有 `binutils`（as/ld） | `pwn.asm()` 可用（依赖 binutils `as`） |
| **无 nmap** | `nmap` → command not found | `nc -vz HOST PORT`、`socat`、python `socket` 可用 |
| **无 web_search** | 平台禁用 | 信息源仅有题面、附件、黑板事实 |
| **无 MCP 解题通道** | 平台明确不提供；`/mcp` 只服务产品面 | 解题通道只有 `solver.py`（HTTP） |
| **无 pwndbg / gef** | `gdb` 是裸的 | `gdb -q -batch -ex ...` 可用 |
| **无 32 位运行库** | 32 位 ELF 运行时 `Exec format error` | 事实：无法直接执行 32 位 ELF |
| **工作目录** | `/workspace`；`state.json` / `board/` / `notes/` 都在这 | 大文件路径：`<uc>/artifacts/` |
| **进程会被强杀** | 单题到点由外部 kill | 事实：未落盘内容会丢失 |

## 平台语义（容易踩的）

| 现象 | 含义 |
|---|---|
| `409 environment_limit` | 同时最多 3 个题目环境；可用 `solver.py close <uc>` 释放一个 |
| `409 start the challenge before submitting` | **离线题也必须先 `start`** |
| `rejected` | 判定正常，不加分不释放 |
| `401` | token 缺失/过期；先确认 attempt 是否已结束 |
| `accepted` | 平台自动释放该题环境，不用手动收尾 |
