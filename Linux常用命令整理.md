# Linux 常用命令整理

> 基于原有笔记重新分类整理，并补充软件工程师日常开发、排查、部署所需命令。
> 约定：`<>` 表示需替换的参数，`#` 后为注释，涉及删除/覆盖的命令均已标注风险。

## 目录

1. [文件与目录操作](#一文件与目录操作)
2. [文件内容查看与比较](#二文件内容查看与比较)
3. [Vim 文本编辑器](#三vim-文本编辑器)
4. [查找与搜索](#四查找与搜索)
5. [文本处理三剑客与正则表达式](#五文本处理三剑客与正则表达式)
6. [权限与用户管理](#六权限与用户管理)
7. [进程与系统监控](#七进程与系统监控)
8. [磁盘与文件系统](#八磁盘与文件系统)
9. [网络命令](#九网络命令)
10. [软件包管理](#十软件包管理)
11. [服务管理与防火墙](#十一服务管理与防火墙)
12. [Shell 使用技巧与快捷键](#十二shell-使用技巧与快捷键)
13. [软件工程师日常补充](#十三软件工程师日常补充)
14. [常见故障排查速查](#十四常见故障排查速查)
15. [Linux 目录结构](#十五linux-目录结构)
16. [命令与参数词源速记](#十六命令与参数词源速记)
17. [附录：历史实操记录](#十七附录历史实操记录归档)

---

## 一、文件与目录操作

### 1.1 导航与查看

| 命令 | 说明 |
| --- | --- |
| `pwd` | 显示当前所在绝对路径（print working directory） |
| `ls` | 列出目录内容，默认不显示隐藏文件 |
| `ls -al` | 详细列表，含隐藏文件、权限、属主、大小、时间 |
| `ls -lh` | 大小以 K/M/G 人类可读格式显示 |
| `ls -lt` | 按修改时间排序（最新在前），加 `-r` 反转为最旧在前 |
| `ls -lS` | 按文件大小排序 |
| `cd <路径>` | 切换目录 |
| `cd ~` 或 `cd` | 返回当前用户家目录 |
| `cd ..` | 返回上一级目录 |
| `cd -` | 返回上一次所在目录（两个目录间来回切换很好用） |
| `tree -L 2` | 以树状结构显示目录（需安装），`-L` 限制层级 |

### 1.2 创建与删除

| 命令 | 说明 |
| --- | --- |
| `mkdir dirname` | 创建目录 |
| `mkdir -p a/b/c` | 递归创建多级目录，父目录不存在也会自动创建 |
| `touch filename` | 创建空文件；文件已存在则只更新修改时间 |
| `rm filename` | 删除文件 |
| `rm -i filename` | 删除前逐个询问确认（推荐养成习惯） |
| `rm -r dirname` | 递归删除目录及其内容 |
| `rm -rf dirname` | ⚠️ 强制递归删除，不提示、不可恢复。执行前务必用 `pwd` 和 `ls` 确认路径 |
| `rmdir dirname` | 只能删除空目录，比 `rm -r` 安全 |

> **安全习惯**：绝不要写 `rm -rf /`、`rm -rf /*`、`rm -rf $VAR/`（变量为空时会变成删根目录）。删除前先把命令里的 `rm` 换成 `ls` 跑一遍，确认命中范围再执行。

### 1.3 复制、移动与链接

| 命令 | 说明 |
| --- | --- |
| `cp file1 file2` | 复制文件，`file2` 存在时会被覆盖 |
| `cp -r dir1 dir2` | 递归复制目录 |
| `cp -p file1 file2` | 复制并保留权限、属主、时间戳（备份脚本常用） |
| `cp -a dir1 dir2` | 归档模式，等价于 `-rpP`，最完整地保留属性 |
| `cp -i file1 file2` | 覆盖前询问 |
| `mv file1 file2` | 移动或重命名；⚠️ 目标是已存在文件时直接覆盖且不提示 |
| `mv -i file1 /path/` | 覆盖前询问 |
| `ln -s <目标> <链接名>` | 创建软链接（符号链接），类似 Windows 快捷方式 |
| `ln <目标> <链接名>` | 创建硬链接，指向同一 inode，不能跨文件系统、不能链接目录 |
| `readlink -f <链接>` | 查看软链接最终指向的真实路径 |
| `rename 's/old/new/' *.txt` | 批量重命名（部分发行版需安装） |

**软链接 vs 硬链接**

- 软链接：独立文件，存的是路径字符串；源文件删除后链接失效（悬空）；可跨分区、可链接目录。
- 硬链接：同一份数据的另一个目录项，inode 相同；删除源文件后数据仍可访问；删除所有硬链接才真正释放空间。

### 1.4 文件属性与校验

| 命令 | 说明 |
| --- | --- |
| `file <文件>` | 判断文件真实类型（不依赖扩展名） |
| `stat <文件>` | 查看文件的详细信息（inode、访问/修改/变更时间） |
| `md5sum <文件>` | 计算 MD5，用于校验文件是否被篡改或传输损坏 |
| `sha256sum <文件>` | 计算 SHA256，比 MD5 更安全，校验镜像/安装包常用 |
| `du -sh <目录>` | 统计目录总大小 |
| `wc -l <文件>` | 统计行数，`-w` 词数，`-c` 字节数 |

---

## 二、文件内容查看与比较

| 命令 | 说明 |
| --- | --- |
| `cat filename` | 一次性输出全部内容，适合小文件 |
| `tac filename` | 逆序输出（最后一行在前） |
| `nl filename` | 输出时带行号 |
| `head -n 10 filename` | 显示前 10 行 |
| `tail -n 10 filename` | 显示后 10 行 |
| `tail -f filename` | 实时追踪文件末尾新增内容，看日志的标准姿势 |
| `tail -F filename` | 同上，但日志被轮转（rotate）后能自动重新打开新文件，长期挂后台更稳 |
| `less filename` | 分页浏览，支持前后翻页和搜索，大文件首选 |
| `more filename` | 分页浏览，功能比 `less` 弱 |

**`less` 常用按键**

| 按键 | 作用 |
| --- | --- |
| `空格` / `b` | 向下 / 向上翻一页 |
| `↓` / `↑` | 逐行滚动 |
| `g` / `G` | 跳到文件开头 / 结尾 |
| `/关键词` | 向下搜索，`n` 下一个、`N` 上一个 |
| `?关键词` | 向上搜索 |
| `-N`（进入后输入） | 显示行号；也可用 `less -N file` 启动 |
| `F` | 进入类似 `tail -f` 的实时跟踪模式，`Ctrl+C` 退出 |
| `q` | 退出 |

**文件比较**

| 命令 | 说明 |
| --- | --- |
| `diff file1 file2` | 比较两个文本文件差异 |
| `diff -u file1 file2` | unified 格式输出，即补丁的标准格式 |
| `diff -r dir1 dir2` | 递归比较两个目录 |
| `vimdiff file1 file2` | 在 Vim 中并排比较，可视化最强 |
| `cmp file1 file2` | 逐字节比较，适合二进制文件 |
| `comm -3 <(sort a) <(sort b)` | 比较两个已排序文件，输出差异列 |

---

## 三、Vim 文本编辑器

Vim 有三种模式，理解模式切换是用好 Vim 的前提：

```
        i / a / o / r
命令模式 ─────────────► 输入模式
   ▲  ◄───── Esc ──────
   │
   │  :  /  ?
   └──────────► 底线命令模式 ── Esc / 回车后返回
```

### 3.1 命令模式（普通模式）

| 按键 | 全称 | 作用 |
| --- | --- | --- |
| `i` | insert | 在光标**前**插入 |
| `a` | append | 在光标**后**插入 |
| `I` | — | 在行首插入 |
| `A` | — | 在行尾插入 |
| `o` | open | 在下方新建一行并插入 |
| `O` | — | 在上方新建一行并插入 |
| `r` | replace | 替换光标处单个字符 |
| `R` | — | 进入替换模式，连续覆盖 |
| `x` | — | 删除光标处字符 |
| `X` | — | 删除光标前字符 |
| `dd` | delete | 删除（剪切）整行，`3dd` 删 3 行 |
| `dw` | — | 删除一个单词 |
| `d$` / `D` | — | 删除到行尾 |
| `yy` | yank | 复制整行，`5yy` 复制 5 行 |
| `yw` | — | 复制一个单词 |
| `p` | paste | 在光标后粘贴，`P` 在光标前粘贴 |
| `u` | undo | 撤销 |
| `Ctrl + r` | redo | 重做（恢复被撤销的操作） |
| `.` | — | 重复上一次编辑动作，批量改格式神器 |
| `w` / `b` | word / back | 跳到下一个 / 上一个单词开头 |
| `0` / `^` / `$` | — | 跳到行首 / 行首第一个非空字符 / 行尾 |
| `gg` / `G` | — | 跳到文件开头 / 结尾 |
| `:n` 或 `nG` | — | 跳到第 n 行 |
| `Ctrl + f` / `Ctrl + b` | forward / back | 向下 / 向上翻页 |
| `Ctrl + d` / `Ctrl + u` | down / up | 向下 / 向上翻半页 |
| `H` / `M` / `L` | head / middle / low | 光标跳到当前屏幕顶部 / 中部 / 底部 |
| `zz` | — | 把当前行滚动到屏幕中央 |
| `/关键词` | — | 向下搜索，`n` 下一个、`N` 上一个 |
| `*` | — | 搜索光标所在单词 |
| `v` / `V` / `Ctrl+v` | visual | 字符 / 行 / 块选择模式，选中后可 `d`、`y`、`I` |
| `>>` / `<<` | — | 当前行右 / 左缩进一级 |
| `J` | join | 把下一行合并到当前行 |

### 3.2 底线命令模式（按 `:` 进入）

| 命令 | 作用 |
| --- | --- |
| `:w` | 保存（write） |
| `:w <文件名>` | 另存为 |
| `:q` | 退出，有未保存修改时会拒绝 |
| `:q!` | 强制退出不保存 |
| `:wq` 或 `:x` 或 `ZZ` | 保存并退出 |
| `:e <文件>` | 打开另一个文件 |
| `:r <文件>` | 把文件内容读入光标处 |
| `:set nu` / `:set nonu` | 显示 / 取消行号 |
| `:set paste` | 进入粘贴模式，避免缩进错乱 |
| `:noh` | 取消搜索高亮 |
| `:s/旧/新/g` | 替换当前行所有匹配 |
| `:%s/旧/新/g` | 替换全文所有匹配 |
| `:%s/旧/新/gc` | 替换全文，每次替换前询问确认 |
| `:10,20s/旧/新/g` | 只替换第 10～20 行 |
| `:10,20d` | 删除第 10～20 行 |
| `:!命令` | 不退出 Vim 执行一条 shell 命令，如 `:!ls -l` |

### 3.3 实用技巧

```bash
vim +100 file          # 打开并直接跳到第 100 行
vim +/ERROR file       # 打开并直接跳到第一处 ERROR
vim -d file1 file2     # 等价于 vimdiff，并排比较
vim -R file            # 只读模式打开
vim file1 file2        # 打开多个文件，:n 下一个，:N 上一个
```

- 误按 `Ctrl+S` 导致终端卡死：按 `Ctrl+Q` 恢复（终端流控）。
- 忘了加 `sudo` 编辑系统文件：不用退出，底线模式执行 `:w !sudo tee %` 即可强制写入。

---

## 四、查找与搜索

### 4.1 按文件名/属性查找：`find`

语法：`find <搜索路径> <条件> <动作>`

```bash
find /path -name "*.log"              # 按名称查找（区分大小写）
find /path -iname "*.log"             # 按名称查找，忽略大小写
find . -type f                        # 只找普通文件；-type d 只找目录；-type l 找软链接
find / -size +100M                    # 查找大于 100MB 的文件（-size -10M 小于 10MB）
find . -mtime +7                      # 7 天前修改过的文件（-mtime -1 表示 24 小时内）
find . -mmin -30                      # 30 分钟内修改过的文件
find . -user root                     # 属于 root 的文件
find . -perm 755                      # 权限恰好为 755 的文件
find . -empty                         # 空文件或空目录
find . -name "*.tmp" -delete          # ⚠️ 找到即删除，先用不带 -delete 的版本确认范围
find . -name "*.log" -exec rm {} \;   # ⚠️ 对每个结果执行命令，等价于上面的删除
find . -name "*.java" -exec grep -l "TODO" {} +   # 找出含 TODO 的 java 文件（+ 比 \; 快）
find . -name "node_modules" -prune -o -name "*.js" -print   # 排除某目录后查找
```

### 4.2 其他定位命令

| 命令 | 说明 |
| --- | --- |
| `locate <关键词>` | 从索引库快速查找文件，比 `find` 快得多；索引默认在 `/var/lib/mlocate`，需先执行 `updatedb` 更新 |
| `updatedb` | 手动刷新 `locate` 的文件索引 |
| `which <命令>` | 查找命令在 `$PATH` 中的实际位置，判断"到底执行的是哪个版本" |
| `whereis <命令>` | 查找命令的二进制、源码、手册页位置 |
| `type <命令>` | 判断是内建命令、别名还是外部程序 |

### 4.3 按内容搜索：`grep`

```bash
grep "keyword" file                 # 在单个文件中搜索
grep -r "keyword" dir/              # 递归搜索目录内所有文件
grep -rn "keyword" .                # 递归搜索并显示行号（最常用）
grep -rn --include="*.java" "keyword" .   # 只搜索指定类型文件
grep -rn --exclude-dir={target,node_modules,.git} "keyword" .   # 排除目录，搜代码必备
```

完整 `grep` 参数见[第五章](#51grep文本过滤)。

---

## 五、文本处理三剑客与正则表达式

`grep`、`sed`、`awk` 是 Linux 文本处理的核心组合：**grep 负责筛选行，sed 负责编辑行，awk 负责处理列**。

### 5.1 grep（文本过滤）

> grep = **G**lobal search **R**egular **E**xpression and **P**rint out the line
> 语法：`grep [option] [pattern] [file]`

| 参数 | 作用 |
| --- | --- |
| `-i` | 忽略大小写 |
| `-v` | 反向查找，只打印**不**匹配的行 |
| `-n` | 显示匹配行的行号 |
| `-r` | 递归查找子目录中的文件 |
| `-l` | 只打印匹配的文件名 |
| `-c` | 只打印匹配的行数 |
| `-o` | 只输出匹配到的关键词本身，而非整行 |
| `-w` | 全词匹配，避免 `cat` 命中 `category` |
| `-A n` | 同时显示匹配行**之后** n 行（After） |
| `-B n` | 同时显示匹配行**之前** n 行（Before） |
| `-C n` | 同时显示匹配行**前后**各 n 行（Context） |
| `-E` | 使用扩展正则 ERE，等价于 `egrep` |
| `-F` | 把模式当普通字符串处理，不解释正则，等价于 `fgrep`，搜含大量特殊字符的文本更快 |
| `--color=auto` | 高亮匹配内容 |

```bash
ps -ef | grep java | grep -v grep      # 查 java 进程并排除 grep 自身
grep -rn "Exception" app.log -A 20     # 定位异常并看后续 20 行堆栈
grep -c "ERROR" app.log                # 统计错误行数
grep -E "error|warn|fail" app.log      # 同时匹配多个关键词
```

### 5.2 sed（流编辑器）

> sed = **S**tream **Ed**itor
> 语法：`sed [option] 'sed内置命令' [file]`

**选项**

| 参数 | 作用 |
| --- | --- |
| `-n` | 取消默认输出，只输出被明确 `p` 的内容（sed 默认会输出所有行） |
| `-i` | ⚠️ 直接把修改结果写入原文件；不加 `-i` 时 sed 只改变屏幕显示，不动文件 |
| `-i.bak` | 修改前先备份为 `file.bak`，比裸 `-i` 安全 |
| `-e` | 执行多个编辑命令，无需管道串联 |
| `-r` | 支持扩展正则（新版可用 `-E`） |

**内置命令**（模式建议用单引号包裹）

| 命令 | 全称 | 作用 |
| --- | --- | --- |
| `a\` | append | 在匹配行**之后**追加文本 |
| `i\` | insert | 在匹配行**之前**插入文本 |
| `d` | delete | 删除匹配行 |
| `p` | print | 打印匹配行，通常与 `-n` 连用 |
| `s/正则/替换内容/g` | substitute | 替换，结尾 `g` 表示行内全局替换 |

```bash
sed -n '10,20p' file                     # 只打印第 10～20 行（查看大文件片段，比 head/tail 灵活）
sed -n '/ERROR/p' app.log                # 只打印含 ERROR 的行
sed 's/old/new/g' file                   # 预览替换效果，不写回文件
sed -i 's/old/new/g' file                # ⚠️ 直接替换并写回原文件
sed -i.bak 's/8080/9090/g' app.conf      # 替换并自动备份为 app.conf.bak
sed -i '3d' file                         # 删除第 3 行
sed -i '/^#/d' file                      # 删除所有注释行
sed '3a\# 新增配置项' file                # 在第 3 行后追加一行
sed -e 's/a/A/g' -e 's/b/B/g' file       # 一次执行多个替换
sed -n '/start/,/end/p' file             # 打印从含 start 的行到含 end 的行之间的内容
```

### 5.3 awk（列处理与统计）

> 名称取自三位创始人 **A**lfred **A**ho、Peter **W**einberger、Brian **K**ernighan 的姓氏首字母
> 语法：`awk [option] 'pattern {action}' [file]`
> pattern 可省略（省略即对每行执行 action）；整体用单引号，内部字符串用双引号。

**选项**

| 参数 | 作用 |
| --- | --- |
| `-F` | 指定输入字段分隔符，如 `-F:`、`-F','` |
| `-v` | 定义或修改一个 awk 内部变量，如 `-v name=张三` |
| `-f` | 从脚本文件中读取 awk 程序 |

**内置变量**

| 变量 | 全称 / 含义 |
| --- | --- |
| `$0` | 当前整行内容 |
| `$1`、`$2` … | 当前行的第 1、2 … 列 |
| `NF` | Number of Field，当前行的字段总数；`$NF` 即最后一列，`$(NF-1)` 倒数第二列 |
| `NR` | Number of Record，当前行号（多文件时累计） |
| `FNR` | 各文件分别计数的行号 |
| `FS` | 输入字段分隔符，默认为空白字符 |
| `OFS` | 输出字段分隔符，默认为空白字符 |
| `RS` | 输入记录分隔符（默认换行符） |
| `ORS` | 输出记录分隔符（默认换行符） |
| `FILENAME` | 当前处理的文件名 |
| `ARGC` | 命令行参数个数 |
| `ARGV` | 保存命令行各参数的数组 |

```bash
awk '{print $1, $3}' file                       # 打印第 1、3 列
awk '{print "n1:" $1, "$2:" $3}' file           # 双引号内是字面输出，$1/$3 是取值输出
awk -F: '{print $1, $6}' /etc/passwd            # 以冒号分隔，取用户名和家目录
awk 'NR==3' file                                # 只打印第 3 行
awk 'NR>=10 && NR<=20' file                     # 打印第 10～20 行
awk '$3 > 100 {print $1, $3}' file              # 按条件过滤：第 3 列大于 100
ifconfig eth0 | awk 'NR==2{print $2}'           # 取 IP（旧版命令示例）
ip addr | awk '/inet /{print $2}'               # 取 IP（新版命令）
awk '{sum += $1} END {print sum, sum/NR}' file  # 求和与平均值
awk '{count[$1]++} END {for (k in count) print k, count[k]}' access.log   # 按第 1 列分组计数
awk 'BEGIN {print "表头"} {print $0} END {print "共", NR, "行"}' file      # BEGIN/END 块
ps aux | awk '$3 > 50 {print $2, $3, $11}'      # 找出 CPU 占用超过 50% 的进程
```

### 5.4 其他文本处理工具

| 命令 | 说明 |
| --- | --- |
| `sort` | 排序：`-n` 按数值、`-r` 逆序、`-u` 去重、`-k 2` 按第 2 列、`-t:` 指定分隔符、`-h` 识别 K/M/G |
| `uniq` | 去除**相邻**重复行（必须先 sort）：`-c` 显示重复次数、`-d` 只显示重复项 |
| `cut` | 按列截取：`-d:` 指定分隔符、`-f1,3` 取第 1、3 列、`-c1-10` 取字符 |
| `tr` | 字符替换/删除：`tr 'a-z' 'A-Z'`、`tr -d '\n'`、`tr -s ' '` 压缩连续空格 |
| `xargs` | 把标准输入转成命令参数，配合 `find`、`grep -l` 使用；`-I{}` 占位、`-n1` 每次一个、`-P4` 并行 4 个 |
| `tee` | 一边输出到屏幕一边写入文件：`cmd \| tee out.log`，`-a` 追加 |
| `paste` | 按列合并多个文件 |
| `column -t` | 把文本对齐成整齐的表格，输出报表时很好用 |
| `iconv` | 文件编码转换，如 `iconv -f GBK -t UTF-8 a.txt -o b.txt` |
| `dos2unix` / `unix2dos` | Windows 与 Linux 换行符互转，脚本报 `bad interpreter` 时优先怀疑这个 |

### 5.5 正则表达式

正则分为 **BRE（Basic Regular Expression，基本正则）** 和 **ERE（Extended Regular Expression，扩展正则）**。
BRE 中 `+ ? | ( ) { }` 需转义才生效；ERE 直接使用，`grep` 需加 `-E`，`sed` 需加 `-r`。

**基本正则 BRE**

| 符号 | 示例 | 含义 |
| --- | --- | --- |
| `^` | `^abc` | 匹配以 abc 开头的行 |
| `$` | `abc$` | 匹配以 abc 结尾的行 |
| `^$` | `^$` | 匹配空行 |
| `.` | `a.c` | 匹配任意**单个**字符 |
| `\` | `\.` | 转义字符，让特殊符号变普通 |
| `*` | `ab*` | 前一个字符出现 0 次或多次 |
| `.*` | `.*` | 匹配任意长度任意内容 |
| `^.*` | `^.*abc` | 匹配以任意字符开头、含 abc 的内容 |
| `.*$` | `abc.*$` | 匹配 abc 及之后到行尾的内容 |
| `[abc]` | `[abc]` | 匹配集合中任意一个字符，`[a-c]` 等价 |
| `[0-9]` | `[0-9]` | 匹配任意一个数字 |
| `[^abc]` | `[^abc]` | 取反，匹配**除** a、b、c 之外的任意字符 |

**扩展正则 ERE**（`grep -E`、`sed -r`、`awk` 默认支持）

| 符号 | 示例 | 含义 |
| --- | --- | --- |
| `+` | `ab+` | 前一个字符出现 1 次或多次 |
| `?` | `ab?` | 前一个字符出现 0 次或 1 次 |
| `\|` | `err\|warn` | 或，同时过滤多个字符串 |
| `( )` | `(ab)+` | 分组，括号内视为一个整体 |
| `{n}` | `a{3}` | 前一个字符恰好出现 n 次 |
| `{n,}` | `a{3,}` | 前一个字符至少出现 n 次 |
| `{n,m}` | `a{3,5}` | 前一个字符出现 n 到 m 次 |
| `{,m}` | `a{,5}` | 前一个字符最多出现 m 次 |
| `[:/]+` | — | 匹配括号内的 `:` 或 `/` 一次或多次 |

**常用字符类**（BRE/ERE 通用，需写在 `[]` 内）

| 写法 | 含义 |
| --- | --- |
| `[[:digit:]]` | 数字，等价 `[0-9]` |
| `[[:alpha:]]` | 字母 |
| `[[:alnum:]]` | 字母和数字 |
| `[[:space:]]` | 空白字符（空格、制表符） |
| `[[:upper:]]` / `[[:lower:]]` | 大写字母 / 小写字母 |

**实战示例**

```bash
grep -E '^1[3-9][0-9]{9}$' file              # 校验中国大陆手机号
grep -E '^[0-9]{1,3}(\.[0-9]{1,3}){3}$' file # 粗略匹配 IPv4
grep -E '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}' file   # 提取邮箱
grep -E '^(ERROR|WARN)' app.log              # 提取错误与告警行
sed -E 's#(https?://[^/]+).*#\1#' urls.txt   # 只保留协议和域名部分
awk -F',' '$5 ~ /^[0-9]+$/ {sum+=$5} END{print sum}' data.csv    # awk 中 ~ 表示匹配正则
```

> 提示：`awk` 中 `~` 是"匹配"，`!~` 是"不匹配"；`sed` 分隔符可用 `#` 或 `|` 替代 `/`，处理路径时不必层层转义。

---

## 六、权限与用户管理

### 6.1 权限模型

`ls -l` 输出首列如 `-rwxr-xr--`，共 10 位：

```
-      rwx        r-x        r--
│      │          │          │
类型   属主(u)    属组(g)    其他人(o)
```

- 类型：`-` 普通文件、`d` 目录、`l` 软链接、`c` 字符设备、`b` 块设备、`s` socket、`p` 管道
- 权限值：`r`(读) = 4，`w`(写) = 2，`x`(执行) = 1

| 数字 | 权限 | 含义 |
| --- | --- | --- |
| `777` | rwxrwxrwx | 所有人可读写执行（⚠️ 生产环境禁用） |
| `755` | rwxr-xr-x | 属主全权，其他人只读可执行。目录和脚本的常用权限 |
| `644` | rw-r--r-- | 属主可读写，其他人只读。普通配置文件常用 |
| `600` | rw------- | 仅属主可读写。私钥、`.env`、`~/.ssh/id_*` 必须为此权限 |
| `400` | r-------- | 仅属主可读 |

> 目录的 `x` 表示"可进入"，缺少 `x` 时即使有 `r` 也无法 `cd` 进去。

### 6.2 修改权限与属主

```bash
chmod 755 file              # 数字模式设置权限
chmod +x script.sh          # 添加可执行权限
chmod -R 755 dir/           # ⚠️ 递归修改整个目录，注意别把敏感文件权限放大
chmod u+x,g-w,o-r file      # 符号模式：属主加执行、属组去写、其他人去读
chmod a+r file              # 所有人加读权限（a = all，u = user，g = group，o = other）
chown user file             # 修改属主
chown user:group file       # 同时修改属主和属组
chgrp group file            # 只修改属组
chown -R user:group dir/    # 递归修改目录
umask 022                   # 查看/设置默认权限掩码（新文件默认 644、目录默认 755）
```

### 6.3 用户与身份

```bash
sudo <命令>                 # 以 root 权限执行单条命令（需当前用户在 sudoers 中）
sudo -i                     # 切换到 root 的交互式 shell
su - username               # 切换用户并加载其环境；su - 等价于切到 root
whoami                      # 当前有效用户名
id                          # 当前用户的 uid、gid 及所属组
id username                 # 查看指定用户的身份信息
w                           # 查看当前登录用户及其正在执行的命令
who / users                 # 查看登录用户
useradd username            # 新建用户
usermod -aG docker username # 把用户追加到 docker 组（免 sudo 使用 docker）
passwd username             # 修改密码
userdel -r username         # ⚠️ 删除用户及其家目录
groups username             # 查看用户所属的全部组
last                        # 查看登录历史
```

> 常见坑：SSH 私钥权限过宽会被拒绝连接，报 `Permissions 0644 for 'id_rsa' are too open`，执行 `chmod 600 ~/.ssh/id_rsa` 修复。

---

## 七、进程与系统监控

### 7.1 查看进程

```bash
ps aux                       # BSD 风格，列出所有进程（a 所有用户，u 详细信息，x 含无终端进程）
ps -ef                       # System V 风格，含 PPID 父子关系
ps -ef | grep java           # 查找指定关键词的进程
ps -ef | grep java | grep -v grep    # 排除 grep 自身那一行
ps aux --sort=-%mem | head   # 按内存占用排序取前 10
ps aux --sort=-%cpu | head   # 按 CPU 占用排序取前 10
ps -ef --forest              # 以树状显示进程父子关系
pstree -p                    # 树状显示进程及 PID
pgrep -a java                # 按名称查 PID，比 grep 干净
```

**`ps` 输出关键列**

| 列 | 含义 |
| --- | --- |
| `USER` | 进程属主 |
| `PID` | 进程号 |
| `PPID` | 父进程号 |
| `%CPU` / `%MEM` | CPU / 内存占用百分比 |
| `VSZ` | 虚拟内存大小（KB） |
| `RSS` | 实际占用物理内存（KB） |
| `STAT` | 状态：`R` 运行、`S` 睡眠、`D` 不可中断睡眠（多在等 IO）、`Z` 僵尸、`T` 停止 |
| `START` / `TIME` | 启动时间 / 累计 CPU 时间 |
| `COMMAND` | 启动命令 |

> `STAT` 带 `D` 的进程通常卡在磁盘/网络 IO 上，`kill -9` 也杀不掉，要先解决 IO 问题；带 `Z` 的僵尸进程需处理其父进程。

### 7.2 实时监控

```bash
top                          # 实时进程与资源监控，按 q 退出
htop                         # 增强版 top，彩色、可鼠标操作（需安装）
```

**`top` 交互按键**

| 按键 | 作用 |
| --- | --- |
| `P` | 按 CPU 占用排序 |
| `M` | 按内存占用排序 |
| `T` | 按累计运行时间排序 |
| `k` | 输入 PID 杀进程 |
| `1` | 展开显示每个 CPU 核心 |
| `c` | 显示完整命令行 |
| `H` | 切换显示线程 |
| `E` | 切换顶部内存单位 |
| `q` | 退出 |

**其他监控工具**

| 命令 | 说明 |
| --- | --- |
| `uptime` | 系统运行时长、当前用户数、1/5/15 分钟平均负载 |
| `free -h` | 内存使用情况，`-h` 人类可读；重点看 `available` 而非 `free` |
| `vmstat 1` | 每秒输出一次 CPU、内存、swap、IO、上下文切换概览 |
| `iostat -x 1` | 磁盘 IO 详情，关注 `%util` 和 `await`（需 sysstat 包） |
| `sar -u 1 5` | CPU 使用率采样 5 次；`sar -r` 内存、`sar -n DEV` 网卡（需 sysstat） |
| `mpstat -P ALL 1` | 分核心查看 CPU 使用率，定位单核打满 |
| `pidstat -u 1` | 按进程采样 CPU，比 top 更适合记录 |
| `lsof -i:8080` | 查看占用 8080 端口的进程 |
| `lsof -p <PID>` | 查看进程打开的所有文件与连接 |
| `lsof +D <目录>` | 查看目录下被哪些进程占用 |
| `strace -p <PID>` | 跟踪进程的系统调用，排查"卡在哪"非常有效 |
| `dmesg -T \| tail` | 查看内核日志，排查 OOM Killer、硬件报错 |
| `journalctl -xe` | 查看 systemd 日志末尾及错误详情 |

> **负载解读**：`load average` 三个值分别是 1、5、15 分钟的平均运行队列长度。数值除以 CPU 核数，长期大于 1 说明有任务在排队。核数用 `nproc` 查看。

### 7.3 进程控制

```bash
kill PID                     # 发送 SIGTERM(15)，请求进程正常退出
kill -9 PID                  # 发送 SIGKILL，强制终止，进程无法捕获和清理，作为最后手段
kill -HUP PID                # 发送 SIGHUP，多数守护进程收到后重载配置
killall process_name         # 按名称终止所有同名进程
pkill process_name           # 按名称模式终止
pkill -u username            # 终止某用户的所有进程
pkill -f "python app.py"     # 按完整命令行匹配终止
```

**常用信号**

| 信号 | 编号 | 含义 |
| --- | --- | --- |
| `SIGHUP` | 1 | 挂起，常用于让服务重载配置 |
| `SIGINT` | 2 | 中断，等价于 `Ctrl+C` |
| `SIGKILL` | 9 | 强制杀死，不可被捕获、阻塞或忽略 |
| `SIGTERM` | 15 | 终止请求，`kill` 的默认信号，允许进程优雅退出 |
| `SIGSTOP` | 19 | 暂停进程，等价于 `Ctrl+Z` |
| `SIGCONT` | 18 | 恢复被暂停的进程 |

**作业控制与后台运行**

```bash
command &                          # 直接在后台运行
Ctrl + Z                           # 挂起当前前台任务
jobs -l                            # 查看当前 shell 的后台任务及编号
fg %1                              # 把 1 号任务调回前台
bg %1                              # 让 1 号任务在后台继续运行
nohup ./run.sh > app.log 2>&1 &    # 退出终端后继续运行，输出重定向到日志
disown -h %1                       # 让已启动的前台任务脱离终端控制
setsid ./run.sh                    # 在新会话中运行，完全脱离当前终端
```

> `nohup cmd > out.log 2>&1 &` 是后台长跑的标准写法：`> out.log` 接管标准输出，`2>&1` 把标准错误合并到同一处，末尾 `&` 放后台，`nohup` 保证 SSH 断开后不被 SIGHUP 杀掉。

---

## 八、磁盘与文件系统

### 8.1 空间查看

```bash
df -h                          # 查看各挂载点的磁盘使用量
df -ih                         # 查看 inode 使用情况（磁盘没满但报 No space 时查这个）
du -sh *                       # 统计当前目录下每个条目的大小
du -sh /* 2>/dev/null | sort -rh | head -20    # 从根目录找出最占空间的 20 项
du -sh /var/log/* | sort -rh | head            # 定位日志目录中的大文件
find / -type f -size +500M -exec ls -lh {} \; 2>/dev/null   # 全盘找大于 500MB 的文件
lsblk                          # 以块设备树状显示磁盘与分区
fdisk -l                       # 查看磁盘分区表详情（需 root）
blkid                          # 查看各分区的 UUID 与文件系统类型
```

> **清理思路**：`df -h` 看哪个分区满 → `du -sh /*` 逐层下钻 → 定位大文件或大目录 → 确认是日志/临时文件/构建产物再删。
> 常见可清理项：`/var/log/*`（用 `logrotate` 而非直接删）、`/tmp`、`~/.cache`、Docker 的 `docker system prune`、Maven 的 `~/.m2`、npm 的 `~/.npm/_cacache`。
> ⚠️ 删除仍被进程占用的大文件后空间不会释放，需 `lsof | grep deleted` 找到进程并重启，或用 `> file` 清空而非删除。

### 8.2 挂载

```bash
mount                          # 查看当前所有挂载点
mount /dev/cdrom /mnt/cdrom    # 把设备挂载到目录
mount -o loop image.iso /mnt   # 挂载 ISO 镜像文件
mount -t nfs server:/share /mnt   # 挂载 NFS 网络文件系统，-t 指定类型
umount /mnt/cdrom              # 卸载（注意是 umount 不是 unmount）
umount -l /mnt                 # 懒卸载，设备忙时先脱离目录树
fuser -mv /mnt                 # 查看谁在占用挂载点，卸载报 target is busy 时用
/etc/fstab                     # 开机自动挂载配置文件，修改后 mount -a 生效
```

> ⚠️ 修改 `/etc/fstab` 前务必备份，写错会导致系统无法正常启动。

---

## 九、网络命令

### 9.1 连通性与路由

| 命令 | 说明 |
| --- | --- |
| `ping host/IP` | 测试连通性；`-c 4` 发 4 个包后停止，`-i 0.5` 间隔，`-W 2` 超时秒数 |
| `traceroute host` | 追踪到目标的路由路径（Windows 下为 `tracert`） |
| `mtr host` | ping + traceroute 结合，持续统计每跳丢包率，排查网络质量首选 |
| `ip route` | 查看路由表 |
| `ip route get 8.8.8.8` | 查看到某目标会走哪条路由、用哪个网卡 |
| `route -n` | 查看路由表（旧版） |
| `hostname` | 查看主机名 |
| `hostnamectl` | 查看主机名及系统信息；`hostnamectl set-hostname new` 修改 |

### 9.2 网卡与 IP

| 命令 | 说明 |
| --- | --- |
| `ip addr`（简写 `ip a`） | 查看所有网卡及 IP（新版推荐） |
| `ip -4 addr show eth0` | 只看指定网卡的 IPv4 |
| `ifconfig` | 查看网络接口（旧版，部分系统需 `net-tools`） |
| `ip link set eth0 down/up` | 关闭 / 启用网卡 |
| `nmcli device status` | NetworkManager 环境下查看网络设备状态 |

### 9.3 端口与连接

```bash
ss -tulnp                      # 查看监听端口及进程（新版推荐）
ss -s                          # 连接统计概览
ss -tn state established       # 查看已建立的 TCP 连接
netstat -tulnp                 # 同上（旧版，需 net-tools）
netstat -an | grep ESTABLISHED | wc -l    # 统计已建立连接数
netstat -ant | awk '{print $6}' | sort | uniq -c | sort -rn   # 各状态连接数分布
lsof -i:8080                   # 查看 8080 端口被哪个进程占用
lsof -i -n -P | grep LISTEN    # 所有监听端口
nc -zv host 3306               # 测试远程端口是否可达（netcat）
telnet host 23                 # 测试端口连通性，Ctrl+] 后输入 quit 退出
```

**`ss`/`netstat` 参数含义**：`-t` TCP、`-u` UDP、`-l` 仅监听、`-n` 显示数字不做域名解析、`-p` 显示进程信息、`-a` 全部连接。

### 9.4 DNS 解析

```bash
nslookup domain                # 查询域名解析
dig domain                     # 详细 DNS 查询，排查解析问题首选
dig +short domain              # 只输出 IP
dig @8.8.8.8 domain            # 指定 DNS 服务器查询
host domain                    # 简化版解析查询
cat /etc/resolv.conf           # 查看系统配置的 DNS
cat /etc/hosts                 # 查看/编辑本地主机名映射，优先级高于 DNS
```

### 9.5 HTTP 请求与下载

**curl**

```bash
curl URL                                # 发送 GET 请求
curl -I URL                             # 只看响应头（HEAD 请求）
curl -i URL                             # 响应头 + 响应体
curl -v URL                             # 显示完整交互过程，含 TLS 握手，排查连接问题
curl -s URL                             # 静默模式，不显示进度条，适合脚本
curl -o file URL                        # 保存到指定文件；-O 用远端文件名
curl -L URL                             # 跟随 301/302 重定向
curl -k URL                             # 跳过 HTTPS 证书校验（仅测试环境）
curl -X POST URL -H "Content-Type: application/json" -d '{"k":"v"}'   # POST JSON
curl -X PUT URL -d "data"               # 指定请求方法
curl -u user:pass URL                   # Basic 认证
curl -H "Authorization: Bearer TOKEN" URL   # 自定义请求头
curl -b "cookie=1" -c cookie.txt URL    # 携带/保存 Cookie
curl -F "file=@a.png" URL               # 表单上传文件
curl -w "%{http_code} %{time_total}\n" -o /dev/null -s URL   # 只看状态码与耗时，压测/健康检查常用
curl --connect-timeout 5 URL            # 设置连接超时
curl http://localhost:8080/actuator/health   # 检查服务健康状态
```

**wget**

```bash
wget URL                        # 下载文件
wget -c URL                     # 断点续传
wget -O name URL                # 指定保存文件名
wget -b URL                     # 后台下载
wget -r -np URL                 # 递归下载但不追溯到父目录
wget --limit-rate=200k URL      # 限速下载
wget -i urls.txt                # 批量下载文件中列出的所有 URL
```

**tcpdump（抓包）**

```bash
tcpdump -i eth0 -nn                     # 抓取 eth0 上所有流量，不解析域名和端口名
tcpdump -i any port 8080 -nn            # 只抓 8080 端口
tcpdump -i eth0 host 10.0.0.1 -nn       # 只抓与某主机的通信
tcpdump -i eth0 -w cap.pcap             # 保存到文件，用 Wireshark 打开分析
tcpdump -i eth0 -A 'tcp port 80'        # 以 ASCII 显示包内容，可直接看到 HTTP 明文
tcpdump -i eth0 -c 100 port 3306        # 抓 100 个包后停止
```

> ⚠️ 抓包可能捕获到明文密码、Token 等敏感信息，产出的 `.pcap` 文件不要随意传播或提交到代码仓库。

### 9.6 远程登录与文件传输

```bash
ssh user@host                          # SSH 远程登录，默认 22 端口
ssh -p 2222 user@host                  # 指定端口
ssh -i ~/.ssh/key.pem user@host        # 指定私钥
ssh user@host "df -h"                  # 远程执行单条命令后返回
ssh -L 8080:localhost:8080 user@host   # 本地端口转发，把远端服务映射到本机
ssh -D 1080 user@host                  # SOCKS 代理
ssh-keygen -t ed25519 -C "your@email"  # 生成密钥对（比 RSA 更短更安全）
ssh-keygen -t rsa -b 4096              # 生成 RSA 密钥对
ssh-copy-id user@host                  # 把公钥推送到远端，实现免密登录
ssh-add ~/.ssh/id_ed25519              # 把私钥加入 ssh-agent
cat ~/.ssh/id_ed25519.pub              # 查看公钥内容（可公开），私钥绝不出本机

scp file user@host:/path               # 本地 → 远端
scp user@host:/path/file .             # 远端 → 本地
scp -r dir user@host:/path             # 递归传目录
scp -P 2222 file user@host:/path       # 指定端口（注意 scp 是大写 -P）

rsync -avz src/ user@host:/dst/        # 增量同步，只传差异，大目录/断点场景远优于 scp
rsync -avz --progress --delete src/ user@host:/dst/   # 显示进度并让目标与源完全一致
rsync -avz user@host:/src/ ./dst/      # 从远端拉到本地
rsync -avz --exclude '.git' src/ dst/  # 排除指定内容

sftp user@host                         # 交互式文件传输，get 下载、put 上传、ls、cd、bye
```

**SSH 免密登录配置要点**

- 公钥追加到远端 `~/.ssh/authorized_keys`，权限必须 `600`；`~/.ssh` 目录权限 `700`。
- 本地 `~/.ssh/config` 可给主机起别名，省去每次敲长命令：

```
Host dev
    HostName 10.0.0.5
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

配好后直接 `ssh dev` 即可。

---

## 十、软件包管理

### 10.1 各发行版对照

| 操作 | APT（Debian/Ubuntu） | YUM（CentOS 6/RHEL 6） | DNF（CentOS 8+/Fedora） |
| --- | --- | --- | --- |
| 更新源列表 | `sudo apt update` | `sudo yum makecache` | `sudo dnf makecache` |
| 安装 | `sudo apt install pkg` | `sudo yum install pkg` | `sudo dnf install pkg` |
| 卸载 | `sudo apt remove pkg` | `sudo yum remove pkg` | `sudo dnf remove pkg` |
| 卸载并删配置 | `sudo apt purge pkg` | `sudo yum erase pkg` | `sudo dnf erase pkg` |
| 升级全部 | `sudo apt upgrade` | `sudo yum update` | `sudo dnf update` |
| 搜索 | `apt search kw` | `yum search kw` | `dnf search kw` |
| 查看包信息 | `apt show pkg` | `yum info pkg` | `dnf info pkg` |
| 列出已安装 | `apt list --installed` | `yum list installed` | `dnf list installed` |
| 查询文件属于哪个包 | `dpkg -S /path/file` | `rpm -qf /path/file` | `dnf provides /path/file` |
| 清理缓存 | `sudo apt clean` | `sudo yum clean all` | `sudo dnf clean all` |
| 移除无用依赖 | `sudo apt autoremove` | `sudo yum autoremove` | `sudo dnf autoremove` |

> `sudo apt update` 只刷新软件源索引，`sudo apt upgrade` 才是真正升级软件包，两者常被混淆。

### 10.2 RPM

> rpm = **R**ed**h**at **P**ackage **M**anager

```bash
rpm -ivh package.rpm           # 安装：i=install，v=显示详情，h=显示进度条
rpm -Uvh package.rpm           # 升级安装，未安装则执行安装
rpm -Fvh package.rpm           # 只升级已安装的包
rpm -e package                 # 卸载（e = erase）
rpm -e --nodeps package        # ⚠️ 忽略依赖强制卸载，可能破坏其他软件
rpm -q package                 # 查询是否已安装
rpm -qa                        # 列出所有已安装的包
rpm -qa | grep mysql           # 搜索已安装的包
rpm -qi package                # 查看包的详细信息
rpm -ql package                # 列出包安装的所有文件
rpm -qf /usr/bin/java          # 反查某文件属于哪个包
rpm -V package                 # 校验包内文件是否被修改
```

### 10.3 YUM 补充

```bash
yum clean all                  # 清除 yum 缓存
yum makecache                  # 重建缓存
yum list                       # 列出所有可用包
yum list | grep nginx          # 查找包
yum search keyword             # 按关键词搜索
yum grouplist                  # 查看软件组
yum groupinstall "Development Tools"   # 安装整组开发工具（含 gcc、make 等）
yum install -y pkg             # 自动确认，脚本中使用
yum repolist                   # 查看已配置的仓库
yum history                    # 查看安装历史，可 yum history undo 回滚
```

本地光盘源配置示例（`/etc/yum.repos.d/local.repo`）：

```ini
[local]
name=Local Repo
baseurl=file:///mnt/cdrom/Server
enabled=1
gpgcheck=0
```

### 10.4 源码编译安装

适用于官方未提供包、或需要自定义编译选项的场景。

```bash
# 1. 安装编译环境
sudo yum groupinstall "Development Tools"      # 或 sudo apt install build-essential
sudo apt install gcc g++ make                  # gcc / gcc-c++ 编译运行环境

# 2. 解压源码
tar -xzvf nginx-1.24.0.tar.gz && cd nginx-1.24.0

# 3. 编译前检查与配置（生成 Makefile）
./configure --prefix=/usr/local/nginx          # --prefix 指定安装路径
./configure --help                             # 查看可用的编译选项

# 4. 编译并安装
make                                           # 编译，-j4 可指定 4 线程并行加速
make install                                   # 安装
make && make install                           # 常见的合并写法

# 5. 后续处理
echo '/usr/local/nginx/sbin' >> /etc/profile   # 把可执行文件目录加入 PATH
source /etc/profile
```

> 源码安装的软件不受包管理器管辖，`yum remove` / `apt remove` 卸不掉，需要 `make uninstall`（若源码提供）或手动删除 `--prefix` 目录。

### 10.5 语言级包管理器

| 生态 | 常用命令 |
| --- | --- |
| Python | `python3 -m venv venv`、`source venv/bin/activate`、`pip install -r requirements.txt`、`pip freeze > requirements.txt`、`pip list`、`pip config set global.index-url <镜像>` |
| Node.js | `npm install`、`npm ci`（严格按 lock 文件安装，CI 首选）、`npm run build`、`npx <pkg>`、`npm config set registry <镜像>`、`yarn install`、`pnpm install` |
| Java | `mvn clean package -DskipTests`、`mvn dependency:tree`、`gradle build`、`gradle clean build --no-daemon` |
| Go | `go mod tidy`、`go build -o app`、`go env GOPATH` |
| Rust | `cargo build --release`、`cargo clean` |

---

## 十一、服务管理与防火墙

### 11.1 systemd（CentOS 7+/Ubuntu 16.04+）

```bash
systemctl start nginx          # 启动服务
systemctl stop nginx           # 停止服务
systemctl restart nginx        # 重启（先停后启，会中断连接）
systemctl reload nginx         # 重载配置（不中断服务，优先使用）
systemctl status nginx         # 查看服务状态与最近日志
systemctl enable nginx         # 设置开机自启
systemctl disable nginx        # 取消开机自启
systemctl is-active nginx      # 只返回是否运行中，适合脚本判断
systemctl is-enabled nginx     # 只返回是否开机自启
systemctl list-units --type=service             # 列出所有已加载的服务
systemctl list-units --type=service --state=running   # 只看运行中的
systemctl list-unit-files --type=service        # 列出所有服务单元文件
systemctl daemon-reload                         # 修改 .service 文件后必须执行
systemctl cat nginx                             # 查看服务的 unit 文件内容
systemctl edit nginx                            # 创建 override 配置覆盖默认参数
```

**日志查询 journalctl**

```bash
journalctl -u nginx                    # 查看指定服务的全部日志
journalctl -u nginx -f                 # 实时跟踪，等价于 tail -f
journalctl -u nginx --since "1 hour ago"
journalctl -u nginx --since "2026-01-01 09:00" --until "2026-01-01 10:00"
journalctl -u nginx -n 100             # 只看最后 100 行
journalctl -u nginx -p err             # 只看错误及以上级别
journalctl -xe                         # 查看末尾日志并解释失败原因，排障常用
journalctl --disk-usage                # 查看日志占用空间
journalctl --vacuum-time=7d            # 只保留 7 天日志，磁盘紧张时用
journalctl -b                          # 只看本次启动以来的日志
```

**自定义服务单元文件**（`/etc/systemd/system/myapp.service`）

```ini
[Unit]
Description=My Application
After=network.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/start.sh
Restart=on-failure
RestartSec=5
Environment=JAVA_HOME=/usr/lib/jvm/java-17

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp     # 设置自启并立即启动
```

> 相比旧的 `nohup ... &`，用 systemd 托管服务能获得自动重启、开机自启、统一日志和资源限制，是部署常驻服务的正确方式。

### 11.2 传统服务管理（CentOS 6 及更早）

```bash
service nginx start            # 启动
service nginx stop             # 停止
service nginx restart          # 重启
service nginx status           # 查看状态
service --status-all           # 查看所有服务
chkconfig --list               # 查看各服务的开机自启状态
chkconfig --add tomcat         # 添加自定义服务
chkconfig tomcat on            # 设为开机自启
chkconfig tomcat off           # 取消开机自启
chkconfig --del tomcat         # 移除服务
```

### 11.3 firewalld（CentOS 7+ 动态防火墙）

```bash
systemctl status firewalld.service     # 查看防火墙服务状态（后缀 d 表示守护进程 daemon）
systemctl start/stop/restart firewalld

firewall-cmd --state                                  # 查看防火墙运行状态
firewall-cmd --get-active-zones                       # 查看活动区域
firewall-cmd --zone=public --list-all                 # 查看 public 区域的全部规则
firewall-cmd --list-all                               # 查看默认区域规则
firewall-cmd --list-ports                             # 查看已开放端口

firewall-cmd --permanent --zone=public --add-port=8080/tcp   # 永久开放 8080 端口
firewall-cmd --permanent --zone=public --add-service=http    # 永久开放 http 服务
firewall-cmd --permanent --zone=public --remove-port=8080/tcp  # 移除端口
firewall-cmd --reload                                 # 重载规则使 --permanent 生效
firewall-cmd --zone=public --query-port=8080/tcp      # 查询 8080 是否已开放
firewall-cmd --zone=public --add-port=8080/tcp        # 临时开放，重启后失效
firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=10.0.0.0/24 port port=3306 protocol=tcp accept'   # 限定来源 IP
```

> ⚠️ `--permanent` 写入配置文件但不立即生效，必须再执行 `--reload`；不加 `--permanent` 立即生效但重启丢失。两步都做才不会踩坑。

### 11.4 ufw（Ubuntu）与 iptables

```bash
# ufw —— Ubuntu 简化防火墙
sudo ufw status verbose            # 查看状态与规则
sudo ufw allow 22/tcp              # 放行端口
sudo ufw allow from 10.0.0.0/24    # 放行网段
sudo ufw delete allow 8080         # 删除规则
sudo ufw enable                    # ⚠️ 启用，先确认 22 已放行，否则可能把自己锁在外面
sudo ufw disable                   # 关闭

# iptables —— 底层规则，firewalld/ufw 都是它的封装
sudo iptables -L -n -v             # 列出所有规则，-n 不解析域名，-v 显示计数
sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT   # 追加放行规则
sudo iptables -I INPUT -p tcp --dport 8080 -j ACCEPT   # 插入到链首（优先级更高）
sudo iptables -D INPUT -p tcp --dport 8080 -j ACCEPT   # 删除规则
sudo iptables -F                   # ⚠️ 清空所有规则
sudo iptables-save > rules.bak     # 导出规则备份
sudo iptables-restore < rules.bak  # 恢复规则
service iptables stop / start      # 旧版启停方式
```

### 11.5 定时任务 cron

```bash
crontab -l                     # 查看当前用户的定时任务
crontab -e                     # 编辑定时任务
crontab -r                     # ⚠️ 删除当前用户的全部定时任务，无确认提示，慎用
crontab -u user -l             # 查看指定用户的任务（需 root）
systemctl status crond         # 查看 cron 服务状态
tail -f /var/log/cron          # 查看 cron 执行日志（部分发行版在 journalctl -u crond）
```

**cron 表达式格式**：`分 时 日 月 周 命令`

| 字段 | 取值范围 |
| --- | --- |
| 分钟 | 0–59 |
| 小时 | 0–23 |
| 日 | 1–31 |
| 月 | 1–12 |
| 星期 | 0–7（0 和 7 都代表周日） |

| 符号 | 含义 |
| --- | --- |
| `*` | 任意值 |
| `*/5` | 每隔 5 个单位 |
| `1,3,5` | 枚举多个值 |
| `1-5` | 范围 |

```cron
0 2 * * *      /opt/scripts/backup.sh >> /var/log/backup.log 2>&1   # 每天凌晨 2 点
*/5 * * * *    curl -s http://localhost:8080/health > /dev/null      # 每 5 分钟
0 0 * * 1      /opt/scripts/weekly.sh                                # 每周一 0 点
30 8 1 * *     /opt/scripts/monthly.sh                               # 每月 1 号 8:30
```

> **cron 三大坑**：① 环境变量极简，`java`、`node` 可能找不到，命令一律写绝对路径，或在脚本开头 `source /etc/profile`；② 命令中的 `%` 需转义为 `\%`；③ 输出必须重定向，否则会不断发本地邮件塞满 `/var/spool/mail`。写完先用 `*/1 * * * *` 测一分钟，确认生效再改回正式周期。

---

## 十二、Shell 使用技巧与快捷键

### 12.1 管道与重定向

```bash
command1 | command2            # 管道：把前一个命令的标准输出作为后一个的标准输入
cmd > file                     # 标准输出覆盖写入文件（⚠️ 原内容丢失）
cmd >> file                    # 标准输出追加到文件末尾
cmd 2> file                    # 只重定向标准错误（stderr，文件描述符 2）
cmd > file 2>&1                # 标准输出与错误都写入同一文件（顺序不能颠倒）
cmd &> file                    # 同上的 bash 简写
cmd > /dev/null 2>&1           # 丢弃所有输出
cmd < file                     # 从文件读取标准输入
cmd1 < file1 > file2           # 组合使用
sort a.txt b.txt | uniq > c.txt    # 多级管道
```

**文件描述符**：`0` = 标准输入 stdin，`1` = 标准输出 stdout，`2` = 标准错误 stderr。

### 12.2 命令组合与执行

| 写法 | 含义 |
| --- | --- |
| `cmd1 && cmd2` | cmd1 **成功**（退出码 0）才执行 cmd2 |
| `cmd1 \|\| cmd2` | cmd1 **失败**（退出码非 0）才执行 cmd2 |
| `cmd1 ; cmd2` | 顺序执行，互不影响 |
| `(cmd1; cmd2)` | 在子 shell 中执行，`cd` 等环境变化不影响当前 shell |
| `{ cmd1; cmd2; }` | 在当前 shell 中成组执行（注意大括号内需要空格和分号） |
| `cmd1 & cmd2 &` | 并行后台执行，`wait` 等待全部结束 |
| `$(cmd)` | 命令替换，把命令输出作为参数，如 `echo $(date)` |
| `` `cmd` `` | 命令替换的旧写法，嵌套困难，推荐统一用 `$()` |
| `echo $?` | 查看上一条命令的退出码，0 表示成功 |
| `cmd1 \|\| { echo "failed"; exit 1; }` | 失败时输出信息并退出，脚本常用容错写法 |

### 12.3 变量与环境

```bash
name=value                     # 定义局部变量（等号两边不能有空格）
echo $name                     # 取值
export name=value              # 定义环境变量，子进程可见
export PATH=$PATH:/opt/bin     # 追加到 PATH
env                            # 查看所有环境变量
printenv PATH                  # 查看指定环境变量
unset name                     # 删除变量
echo $PATH                     # 查看可执行文件搜索路径
echo $HOME / $USER / $SHELL / $PWD    # 常用内置变量
source ~/.bashrc               # 重新加载配置，使修改立即生效（等价于 . ~/.bashrc）
set -x                         # 开启命令回显，调试脚本
set -e                         # 任一命令失败立即退出脚本
set -u                         # 使用未定义变量时报错
set -o pipefail                # 管道中任一环节失败即整体失败
```

**配置文件加载顺序**

| 文件 | 作用 |
| --- | --- |
| `/etc/profile` | 所有用户的全局配置 |
| `/etc/profile.d/*.sh` | 全局配置的模块化拆分，推荐把自定义环境放这里 |
| `~/.bash_profile` | 用户登录 shell 时加载 |
| `~/.bashrc` | 用户交互式非登录 shell 时加载，别名和函数通常放这里 |
| `/etc/bashrc` | 全局的非登录 shell 配置 |

> 修改 `/etc/profile` 或 `~/.bashrc` 后需 `source` 或重新登录才生效。PATH 追加时务必保留 `$PATH` 原值，写错会导致 `ls`、`vim` 等基础命令全部找不到；此时可用绝对路径 `/bin/ls` 救急。

### 12.4 别名与历史命令

```bash
alias ll='ls -alF'             # 定义别名
alias gs='git status'
alias grep='grep --color=auto'
unalias ll                     # 取消别名
alias                          # 列出所有别名
history                        # 查看历史命令（带编号）
history | grep docker          # 在历史中搜索
history -c                     # 清空当前会话历史
!123                           # 执行历史中第 123 条命令
!!                             # 重复执行上一条命令
sudo !!                        # 用 sudo 重跑上一条命令（超高频用法）
!$                             # 引用上一条命令的最后一个参数
!git                           # 执行最近一条以 git 开头的命令
```

### 12.5 终端快捷键

| 快捷键 | 作用 |
| --- | --- |
| `Ctrl + C` | 终止当前前台程序（发送 SIGINT） |
| `Ctrl + Z` | 挂起当前程序到后台，用 `fg` 恢复 |
| `Ctrl + L` | 清屏，等价于 `clear` |
| `Ctrl + D` | 发送 EOF，退出当前 shell / 交互程序 |
| `Ctrl + A` | 光标移到行首 |
| `Ctrl + E` | 光标移到行尾 |
| `Ctrl + U` | 删除光标前的所有内容 |
| `Ctrl + K` | 删除光标后的所有内容 |
| `Ctrl + W` | 删除光标前一个单词 |
| `Ctrl + Y` | 粘贴刚删除的内容 |
| `Ctrl + R` | 反向搜索历史命令，输入关键词后回车执行、按 `→` 编辑 |
| `Ctrl + T` | 交换光标处与前一个字符 |
| `Alt + B` / `Alt + F` | 光标按单词左移 / 右移 |
| `Tab` | 命令、路径、参数自动补全；连按两次列出所有候选 |
| `↑` / `↓` | 浏览历史命令 |
| `Ctrl + S` / `Ctrl + Q` | 暂停 / 恢复终端输出（误按 Ctrl+S 卡住时用 Ctrl+Q 解开） |
| `Shift + PageUp/Down` | 终端回滚缓冲区翻页 |

> `Ctrl + R` 是效率提升最明显的快捷键之一，输入几个字母就能捞出上周敲过的长命令。

### 12.6 帮助系统

```bash
man command                    # 查看命令手册，最权威；q 退出，/ 搜索
man 5 passwd                   # 查看手册第 5 节（文件格式），第 1 节是命令
command --help                 # 查看简要用法
info command                   # 更详细的 GNU 文档
tldr command                   # 社区维护的实用示例（需安装 tldr）
which command && command --version   # 确认实际执行的是哪个版本
```

---

## 十三、软件工程师日常补充

### 13.1 Git 版本控制

```bash
# 仓库初始化与克隆
git init                                   # 初始化本地仓库
git clone <url>                            # 克隆远程仓库
git clone --depth 1 <url>                  # 浅克隆，只取最新提交，大仓库提速明显
git clone -b <branch> <url>                # 克隆指定分支

# 日常提交流程
git status                                 # 查看工作区状态
git diff                                   # 查看未暂存的改动
git diff --staged                          # 查看已暂存待提交的改动
git diff HEAD~1 HEAD                       # 比较最近两次提交的差异
git add <file>                             # 暂存指定文件
git add .                                  # 暂存当前目录全部改动
git add -p                                 # 交互式逐块暂存，拆分提交时非常有用
git commit -m "msg"                        # 提交
git commit --amend                         # 修改最近一次提交（信息或内容）

# 分支操作
git branch                                 # 列出本地分支
git branch -a                              # 列出含远程的全部分支
git branch <name>                          # 创建分支
git checkout <branch>                      # 切换分支
git switch <branch>                        # 切换分支（新语法，语义更清晰）
git switch -c <branch>                     # 创建并切换
git merge <branch>                         # 把指定分支合并到当前分支
git rebase <branch>                        # 变基，让提交历史更线性
git branch -d <name>                       # 删除已合并的分支；-D 强制删除
git cherry-pick <commit>                   # 把某个提交单独摘到当前分支

# 同步远程
git remote -v                              # 查看远程仓库地址
git pull                                   # 拉取并合并（= fetch + merge）
git pull --rebase                          # 拉取并变基，避免无意义的 merge 提交
git fetch                                  # 只拉取不合并
git push                                   # 推送
git push -u origin <branch>                # 首次推送并建立跟踪关系
git push --force-with-lease                # 比 --force 安全的强推，远端有他人新提交时会拒绝

# 查看历史
git log                                    # 查看提交历史
git log --oneline --graph --all --decorate # 图形化精简历史，最常用
git log -p <file>                          # 查看某文件的完整改动历史
git log --author="name" --since="1 week ago"
git show <commit>                          # 查看某次提交的详细内容
git blame <file>                           # 逐行查看是谁在何时改的

# 撤销与回退
git restore <file>                         # 丢弃工作区改动（新语法）
git restore --staged <file>                # 取消暂存
git checkout -- <file>                     # 丢弃工作区改动（旧语法）
git reset --soft HEAD~1                    # 撤销提交，改动保留在暂存区
git reset --mixed HEAD~1                   # 撤销提交，改动保留在工作区（默认）
git reset --hard HEAD~1                    # ⚠️ 撤销提交并丢弃所有改动，不可恢复
git revert <commit>                        # 生成一个反向提交来撤销，历史安全，适合已推送的分支
git stash                                  # 暂存当前改动
git stash list / pop / apply / drop        # 查看 / 恢复并删除 / 恢复保留 / 丢弃暂存
git reflog                                 # 查看所有 HEAD 变动记录，误操作后的救命稻草
```

**实用配置与技巧**

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global core.autocrlf input        # Linux 下推荐，避免换行符污染
git config --global alias.st status            # 自定义简写
git config --global alias.lg "log --oneline --graph --all"
git config --global pull.rebase true           # pull 默认走 rebase
```

- `.gitignore` 必须覆盖：构建产物（`target/`、`dist/`、`build/`）、依赖目录（`node_modules/`）、IDE 配置（`.idea/`、`.vscode/`）、日志（`*.log`）、环境文件（`.env`、`*.local`）、系统文件（`.DS_Store`）。
- ⚠️ 密钥、Token、数据库密码一旦提交进 Git，即使后续删除也仍存在于历史中，必须立刻轮换凭据并用 `git filter-repo` 清理历史。
- `git reset --hard` 和 `git clean -fd` 执行前先用 `git stash` 保一手，或至少 `git status` 确认范围。

### 13.2 开发环境版本管理

```bash
# 查看当前环境与解释器位置
which java && java -version
readlink -f $(which java)          # 反向追踪 java 命令最终指向的真实安装路径
ls -lrt /usr/bin/java              # 查看软链接指向（旧笔记做法，readlink -f 更直接）
echo $JAVA_HOME
echo $PATH | tr ':' '\n'           # 逐行显示 PATH，排查命令找不到/版本不对
python3 -c "import sys; print(sys.executable)"
node -v && npm -v && which node

# 版本管理器
nvm ls                             # 列出已安装的 Node 版本
nvm install 20 && nvm use 20       # 安装并切换
nvm alias default 20               # 设置默认版本
pyenv versions                     # 列出 Python 版本
pyenv local 3.11.5                 # 为当前目录锁定 Python 版本
update-alternatives --list java    # 查看系统已注册的 java 候选
sudo update-alternatives --config java   # 交互式切换默认 java
sdk list java                      # SDKMAN 管理 JDK 版本
```

> "在我机器上能跑"的头号原因就是版本和环境不一致。养成习惯：进项目先 `which` + `--version` 确认用的是哪一套，再看 `PATH` 顺序。

### 13.3 日志排查一条龙

```bash
tail -f app.log                                  # 实时看日志
tail -f app.log | grep --line-buffered "ERROR"   # 实时过滤错误（--line-buffered 保证实时性）
tail -n 1000 app.log | grep "Exception"          # 最近 1000 行中的异常
grep -n "OutOfMemoryError" app.log               # 带行号定位
grep -c "ERROR" app.log                          # 统计错误总数
grep "ERROR" app.log | awk '{print $1}' | sort | uniq -c | sort -rn   # 按日期统计错误分布
grep -rn "Exception" /var/log/app/ -A 30         # 目录递归搜索并带出 30 行堆栈
grep -E "ERROR|FATAL" app.log | tail -50         # 最近 50 条严重错误
less app.log                                     # 进入后按 G 跳到末尾，?ERROR 向上搜
zgrep "keyword" app.log.2026-01-01.gz            # 直接在压缩日志中搜索，无需先解压
sed -n '/2026-01-01 10:00/,/2026-01-01 11:00/p' app.log   # 提取指定时间段日志
awk '$1 >= "2026-01-01" && $1 <= "2026-01-02"' app.log    # 按时间范围过滤
wc -l app.log                                    # 日志总行数
du -sh /var/log/* | sort -rh | head              # 日志占了多少空间
```

**Nginx / Web 访问日志分析**

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -20      # 访问量 Top 20 IP
awk '{print $7}' access.log | sort | uniq -c | sort -rn | head -20      # 访问最多的 URL
awk '{print $9}' access.log | sort | uniq -c | sort -rn                 # 状态码分布
awk '$9 >= 500 {print $7}' access.log | sort | uniq -c | sort -rn       # 5xx 集中在哪些接口
awk '{sum+=$10} END {print sum/NR}' access.log                          # 平均响应字节数
awk '$9 == 404 {print $7}' access.log | sort -u                         # 所有 404 的路径
grep "POST /api/login" access.log | wc -l                               # 某接口调用次数
```

> 字段位置取决于日志格式，上述基于 Nginx 默认 `combined` 格式（`$remote_addr - $remote_user [$time_local] "$request" $status $body_bytes_sent ...`）。分析前先用 `head -3 access.log` 确认实际格式。

### 13.4 Docker 容器

```bash
# 镜像
docker images                                   # 列出本地镜像
docker pull nginx:1.25                          # 拉取镜像
docker build -t myapp:1.0 .                     # 构建镜像
docker build -t myapp:1.0 -f Dockerfile.prod .  # 指定 Dockerfile
docker rmi <image>                              # 删除镜像
docker history <image>                          # 查看镜像各层构成，排查体积过大

# 容器生命周期
docker run -d --name myapp -p 8080:80 nginx     # 后台运行并映射端口
docker run -it ubuntu:22.04 /bin/bash           # 交互式进入容器
docker run -d -p 3306:3306 -v /data/mysql:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=xxx mysql:8            # 挂载数据卷 + 传环境变量
docker run --rm -it alpine sh                   # 退出后自动删除，临时调试用
docker ps                                       # 查看运行中的容器
docker ps -a                                    # 查看所有容器（含已停止）
docker start / stop / restart <container>       # 启停
docker rm <container>                           # 删除容器
docker rm -f $(docker ps -aq)                   # ⚠️ 强制删除所有容器

# 进入与排查
docker exec -it <container> /bin/bash           # 进入运行中的容器（alpine 用 /bin/sh）
docker logs -f <container>                      # 实时查看容器日志
docker logs --tail 200 <container>              # 查看最后 200 行
docker logs --since 10m <container>             # 最近 10 分钟日志
docker inspect <container>                      # 查看容器完整配置（IP、挂载、环境变量）
docker stats                                    # 实时查看各容器资源占用
docker top <container>                          # 查看容器内进程
docker cp <container>:/path/file .              # 从容器拷贝文件到宿主机
docker diff <container>                         # 查看容器内被改动的文件

# 网络与清理
docker network ls
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container>
docker port <container>                         # 查看端口映射
docker volume ls
docker system df                                # 查看 Docker 磁盘占用
docker system prune -a                          # ⚠️ 清理所有未使用的镜像、容器、网络，释放空间很有效但会删掉停止的容器
```

**docker-compose**

```bash
docker compose up -d                  # 后台启动全部服务（新版；旧版为 docker-compose）
docker compose down                   # 停止并删除容器与网络
docker compose logs -f <service>      # 跟踪指定服务日志
docker compose ps                     # 查看服务状态
docker compose restart <service>      # 重启单个服务
docker compose exec <service> sh      # 进入服务容器
docker compose pull                   # 拉取最新镜像
docker compose config                 # 校验并展开配置文件
```

### 13.5 tmux 与 screen（会话保持）

SSH 断开后前台任务会被杀掉，长时任务必须放进会话管理器。

```bash
# tmux（推荐）
tmux                              # 新建会话
tmux new -s work                  # 新建并命名为 work
tmux ls                           # 列出所有会话
tmux attach -t work               # 重新接入 work 会话
tmux kill-session -t work         # 关闭指定会话
tmux kill-server                  # 关闭所有会话
```

**tmux 快捷键**（前缀键默认 `Ctrl + b`，先按前缀再按功能键）

| 快捷键 | 作用 |
| --- | --- |
| `Ctrl+b` `d` | detach，脱离会话但保持后台运行 |
| `Ctrl+b` `c` | 新建窗口 |
| `Ctrl+b` `n` / `p` | 下一个 / 上一个窗口 |
| `Ctrl+b` `0-9` | 切换到指定编号窗口 |
| `Ctrl+b` `%` | 左右分屏 |
| `Ctrl+b` `"` | 上下分屏 |
| `Ctrl+b` `方向键` | 在面板间切换 |
| `Ctrl+b` `x` | 关闭当前面板 |
| `Ctrl+b` `z` | 当前面板全屏 / 还原 |
| `Ctrl+b` `[` | 进入复制/翻页模式，`q` 退出 |

```bash
# screen（老系统常见）
screen -S work                    # 新建命名会话
screen -ls                        # 列出会话
screen -r work                    # 重新接入
Ctrl+a 然后 d                      # 脱离会话
Ctrl+a 然后 k                      # 关闭当前窗口
```

### 13.6 性能与资源限制

```bash
ulimit -a                         # 查看所有资源限制
ulimit -n                         # 查看最大打开文件数，高并发服务报 "Too many open files" 时必看
ulimit -n 65535                   # 临时调大（仅当前 shell 生效）
# 永久调整：编辑 /etc/security/limits.conf
#   * soft nofile 65535
#   * hard nofile 65535
sysctl -a | grep somaxconn        # 查看内核参数
sysctl -w net.core.somaxconn=1024 # 临时修改
cat /proc/cpuinfo | grep "model name" | wc -l   # CPU 逻辑核心数
nproc                             # 核心数（更简洁）
cat /proc/meminfo                 # 内存详情
cat /proc/loadavg                 # 负载
cat /proc/<PID>/limits            # 查看指定进程的资源限制
cat /proc/<PID>/status            # 查看进程状态详情
vmstat 1 10                       # 采样 10 次系统整体状态
```

### 13.7 脚本编写基础

一个规范的 Bash 脚本模板：

```bash
#!/usr/bin/env bash
# 用途：部署脚本示例
# 用法：./deploy.sh <env>

set -euo pipefail          # 遇错退出、未定义变量报错、管道失败即失败
IFS=$'\n\t'                # 防止文件名含空格时被错误分词

ENV="${1:?用法: $0 <dev|prod>}"    # 缺参数时直接报错退出
LOG_FILE="/var/log/deploy.log"
readonly APP_DIR="/opt/myapp"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

cd "$APP_DIR" || { log "目录不存在: $APP_DIR"; exit 1; }

log "开始部署 $ENV"
git pull --rebase
npm ci
npm run build
systemctl restart myapp

if curl -sf http://localhost:8080/health > /dev/null; then
    log "部署成功"
else
    log "健康检查失败，回滚"
    exit 1
fi
```

**写脚本的关键注意点**

- 所有变量引用都加双引号：`"$file"` 而非 `$file`，避免路径含空格时被拆分。
- 用 `[[ ]]` 而非 `[ ]`，前者是 bash 关键字，支持 `&&`、`==`、正则，且不因空变量报错。
- 路径含变量时用 `${VAR}` 明确边界，如 `${PREFIX}_bak` 而不是 `$PREFIX_bak`。
- `$(...)` 捕获输出，`$((...))` 做算术运算：`count=$((count + 1))`。
- 临时文件用 `mktemp`，并在 `trap 'rm -f "$tmp"' EXIT` 中清理，保证异常退出也不留垃圾。
- 脚本写完先 `bash -n script.sh` 做语法检查，再用 `shellcheck script.sh` 静态检查（强烈推荐）。
- 给脚本加可执行权限：`chmod +x script.sh`。

---

## 十四、常见故障排查速查

### 14.1 场景化速查表

| 现象 | 排查命令 | 关注点 |
| --- | --- | --- |
| 服务起不来 | `systemctl status <svc>`、`journalctl -u <svc> -xe`、`<svc> -t`（配置检查） | 报错原文、端口冲突、权限、配置语法 |
| 端口被占用 | `ss -tulnp \| grep 8080`、`lsof -i:8080` | 拿到 PID 后 `ps -fp <PID>` 看是谁 |
| 端口通不了（远程） | `ping`、`nc -zv host port`、`telnet host port`、`firewall-cmd --list-ports` | 分层判断：网络层通不通 → 端口开没开 → 防火墙拦没拦 |
| CPU 打满 | `top` 按 `P`、`mpstat -P ALL 1`、`pidstat -u 1`、`top -Hp <PID>` | 定位到进程再到线程，Java 可 `jstack` 配合 |
| 内存不足 / OOM | `free -h`、`ps aux --sort=-%rss \| head`、`dmesg -T \| grep -i kill` | `available` 才是真可用；`dmesg` 里找 OOM Killer 记录 |
| 磁盘满 | `df -h`、`df -ih`、`du -sh /* \| sort -rh \| head` | 区分空间满还是 inode 满 |
| 磁盘 IO 高 | `iostat -x 1`、`iotop`、`pidstat -d 1` | `%util` 接近 100% 说明磁盘饱和，看 `await` 判断延迟 |
| 进程卡死不响应 | `strace -p <PID>`、`cat /proc/<PID>/status`、`jstack <PID>` | `STAT` 为 `D` 是在等 IO；Java 看线程栈找死锁 |
| 命令找不到 | `which cmd`、`echo $PATH`、`type cmd` | 未安装 or PATH 没配 |
| 命令版本不对 | `which -a cmd`、`readlink -f $(which cmd)` | PATH 中有多个同名可执行文件，顺序决定优先级 |
| 脚本执行报 `bad interpreter` | `head -1 script.sh`、`file script.sh`、`dos2unix script.sh` | 多为 Windows 换行符 `\r\n` 或 shebang 写错 |
| 权限被拒绝 | `ls -l`、`id`、`getenforce`、`tail /var/log/audit/audit.log` | 属主/权限位/SELinux 三种可能 |
| 域名解析异常 | `dig +short domain`、`cat /etc/resolv.conf`、`cat /etc/hosts` | `/etc/hosts` 优先级高于 DNS，常有残留测试配置 |
| 接口返回慢 | `curl -w "%{time_total}\n" -o /dev/null -s URL`、`tcpdump`、看应用日志耗时 | 先分清是网络耗时还是服务端处理耗时 |
| 文件被谁改了 | `auditctl -w /path/file -p wa`、`inotifywait -m /path` | 需提前开启监控 |
| 定时任务没执行 | `crontab -l`、`grep CRON /var/log/syslog`、`journalctl -u crond` | 服务是否运行、PATH 是否缺、表达式是否写错 |

### 14.2 Java 应用排查（补充）

```bash
jps -lv                              # 列出所有 Java 进程及启动参数
jstack <PID> > stack.txt             # 导出线程栈，排查死锁、线程阻塞、CPU 高
jmap -heap <PID>                     # 查看堆内存配置与使用
jmap -histo <PID> | head -20         # 对象直方图，看哪类对象占内存最多
jstat -gcutil <PID> 1000 10          # 每秒输出一次 GC 情况，共 10 次
jcmd <PID> GC.heap_info              # 堆信息（JDK 8+ 推荐入口）
jcmd <PID> Thread.print              # 等价于 jstack

# 经典套路：定位吃 CPU 的 Java 线程
top -Hp <PID>                        # 找到 CPU 最高的线程 TID（十进制）
printf "%x\n" <TID>                  # 转成十六进制
jstack <PID> | grep -A 30 <十六进制TID>   # 在线程栈中定位到具体代码
```

### 14.3 排查通用方法论

1. **先看现象边界**：单机还是全集群？一直还是偶发？某个接口还是全部？
2. **分层定位**：网络（ping/nc）→ 端口（ss/lsof）→ 进程（ps/top）→ 应用日志 → 代码。
3. **保留现场**：重启前先把 `top`、`jstack`、`dmesg`、相关日志导出保存，重启后现场就没了。
4. **对比变更**：故障前做了什么？发布、配置改动、扩缩容、依赖升级，八成故障来自变更。
5. **一次只改一个变量**：并行改多处会导致无法判断哪个措施起了作用。

---

## 十五、Linux 目录结构

遵循 FHS（Filesystem Hierarchy Standard，文件系统层次标准）。

| 目录 | 全称 / 含义 | 说明 |
| --- | --- | --- |
| `/bin` | Binaries | 常用命令的二进制可执行文件，所有用户可用 |
| `/sbin` | Superuser Binaries | 系统管理类命令，通常只有 root 可用 |
| `/boot` | — | 内核引导文件，含 `vmlinuz`、GRUB 配置。⚠️ 误删会导致无法启动 |
| `/dev` | Device | 设备文件，磁盘、终端等。`/dev/null` 是黑洞设备 |
| `/etc` | Etcetera | 系统与应用的配置文件，纯文本，改前建议备份 |
| `/home` | — | 普通用户的家目录，如 `/home/zhangsan` |
| `/root` | — | root 用户的家目录 |
| `/lib` | Library | 系统共享库（相当于 Windows 的 DLL） |
| `/lib64` | — | 64 位共享库 |
| `/usr` | Unix System Resources | 用户级程序与数据，占空间最大的目录之一 |
| `/usr/bin` | — | 绝大多数用户命令 |
| `/usr/sbin` | — | 系统管理命令 |
| `/usr/lib` | — | 程序使用的库文件 |
| `/usr/local` | — | 本地自行编译安装的软件，约定放这里（`--prefix` 默认值） |
| `/usr/src` | Source | 内核及软件源码 |
| `/usr/share` | — | 架构无关的共享数据，如 man 手册、图标、时区库 |
| `/var` | Variable | 经常变动的数据 |
| `/var/log` | — | 系统与应用日志 |
| `/var/lib` | — | 应用状态数据，如 MySQL 数据目录、Docker 镜像 |
| `/var/spool` | — | 队列数据，如邮件、cron 任务 |
| `/var/cache` | — | 应用缓存，如 yum/apt 下载的安装包 |
| `/tmp` | Temporary | 临时文件，所有用户可写，重启或定期清理 |
| `/proc` | Processes | 虚拟文件系统，内核与进程的实时信息，不占磁盘 |
| `/sys` | System | 虚拟文件系统，设备与驱动的层次信息 |
| `/run` | — | 系统启动以来的运行时数据（PID 文件、socket），tmpfs，重启即清空 |
| `/mnt` | Mount point | 临时挂载点，管理员手动挂载常用 |
| `/media` | — | 可移动设备自动挂载点，如 U 盘、光驱 |
| `/misc` | — | 部分发行版用于自动挂载 |
| `/opt` | Optional | 第三方大型应用的安装目录，如 `/opt/tomcat` |
| `/srv` | Services | 服务数据，如 Web、FTP 站点内容 |
| `/lost+found` | — | 文件系统异常修复后，找回的碎片文件存放处 |
| `/selinux` | — | SELinux 安全模块相关信息 |

**记忆要点**：配置在 `/etc`，日志在 `/var/log`，自己装的软件在 `/usr/local` 或 `/opt`，用户文件在 `/home`，运行时信息在 `/proc`、`/sys`、`/run`。

---

## 十六、命令与参数词源速记

记住英文全称能大幅降低记忆负担。

### 16.1 常见英文单词

| 英文 | 含义 | 常见出处 |
| --- | --- | --- |
| list | 列表 | `ls` |
| change | 切换、改变 | `cd`、`chmod`、`chown` |
| directory | 目录 | `pwd`、`mkdir`、`rmdir` |
| print | 打印、输出 | `pwd`、`grep -p` |
| working | 工作 | `pwd` = print working directory |
| make | 创建、制作 | `mkdir`、`make` |
| copy | 拷贝 | `cp` |
| move | 移动 | `mv` |
| remove | 删除 | `rm` |
| interactive | 交互 | `cp -i`、`rm -i` |
| ignore | 忽略 | `grep -i`（ignore-case） |
| verbose | 详细的 | `-v` |
| update | 更新 | `apt update`、`rpm -U` |
| preserve | 保留 | `cp -p` |
| force | 强制 | `-f` |
| recursion / recursive | 递归 | `-r` |
| touch | 触摸 | `touch` 创建文件或更新时间戳 |
| concatenate | 连接 | `cat` |
| tape archive | 磁带归档 | `tar` |
| create | 创建 | `tar -c` |
| extract | 提取 | `tar -x` |
| view | 视图 | — |
| file | 文件 | `-f` |
| path | 路径 | `$PATH` |
| source | 源、来源 | `source`、`/usr/src` |
| find | 查找 | `find` |
| locate | 定位 | `locate`，索引库在 `/var/lib/slocate`，需 `updatedb` |
| which | 哪个 | `which` 在 `$PATH` 中查找命令 |
| mode | 模式 | `chmod` = change mode |
| owner | 所有者 | `chown` = change owner |
| group | 组 | `chgrp` = change group |
| mount | 挂载 | `mount`、`/mnt` |
| superuser | 超级用户 | `sudo`、`/sbin` |
| global regular expression | 全局正则表达式 | `grep` |
| stream editor | 流编辑器 | `sed` |
| process status | 进程状态 | `ps` |
| substitute | 替换 | `sed s///` |
| number of fields / records | 字段数 / 记录数 | awk 的 `NF` / `NR` |
| append / insert | 追加 / 插入 | sed 的 `a` / `i`，vim 的 `a` / `i` |
| yank | 拉取（复制） | vim 的 `yy` |
| delete | 删除 | vim 的 `dd` |
| undo | 撤销 | vim 的 `u` |
| visual | 可视 | vim 的 `v` |
| head / middle / low | 头 / 中 / 底 | vim 的 `H` / `M` / `L` |

### 16.2 tar 参数详解

> tar = **T**ape **AR**chive，磁带归档

| 参数 | 含义 |
| --- | --- |
| `-c` | create，打包创建一个新的归档文件 |
| `-x` | extract，解包释放归档文件 |
| `-t` | list，只查看归档内容不解压 |
| `-z` | 通过 gzip 压缩 / 解压缩（`.tar.gz`、`.tgz`） |
| `-j` | 通过 bzip2 压缩 / 解压缩（`.tar.bz2`） |
| `-J` | 通过 xz 压缩 / 解压缩（`.tar.xz`），压缩率最高 |
| `-v` | verbose，显示处理过程 |
| `-f` | file，指定归档文件名，**必须紧跟文件名**，永远放在参数最后 |
| `-C` | 指定解压到的目标目录 |
| `-r` | append，向已有归档追加文件 |
| `-u` | update，只追加比归档内更新的文件 |
| `--exclude` | 排除指定文件 |
| `-p` | 保留原始权限 |

```bash
tar -czvf archive.tar.gz dir/            # 压缩目录为 .tar.gz
tar -xzvf archive.tar.gz                 # 解压 .tar.gz 到当前目录
tar -xzvf archive.tar.gz -C /opt         # 解压到指定目录
tar -tjvf archive.tar.bz2                # 只查看 .tar.bz2 内容
tar -xzvf archive.tar.gz --exclude='*.log'   # 解压时排除日志
tar -czvf bak.tar.gz dir/ --exclude='dir/cache'
tar -xzvf node-v20.tar.xz                # 解压 .tar.xz（现代 tar 能自动识别压缩格式）
```

> 记忆口诀：**c 创建、x 解压、t 查看**；压缩格式 **z=gzip、j=bzip2、J=xz**；`v` 显示详情、`f` 指定文件名、`C` 指定目录。
> 新版 tar 可自动识别压缩格式，`tar -xvf file.tar.gz` 不写 `z` 也能解压。

### 16.3 rpm 参数详解

> rpm = **R**ed**h**at **P**ackage **M**anager

| 参数 | 全称 | 含义 |
| --- | --- | --- |
| `-i` | `--install` | 安装 |
| `-U` | `--update` | 升级，未安装则安装 |
| `-F` | `--freshen` | 只升级已安装的包 |
| `-e` | `--erase` | 卸载 |
| `-q` | `--query` | 查询 |
| `-V` | `--verify` | 校验包完整性 |
| `-v` | verbose | 显示详情 |
| `-h` | hash | 显示安装进度条 |
| `--nodeps` | — | ⚠️ 忽略依赖关系，可能破坏系统 |
| `--force` | — | ⚠️ 强制安装 |

### 16.4 yum 名称由来

> yum = **Y**ellowdog **U**pdater **M**odified，源自 Yellow Dog Linux 的更新工具，后经改良。
> 优势是自动解决 RPM 的依赖关系，可配置光盘源、网络源实现离线/内网安装。

---

## 十七、附录：历史实操记录（归档）

以下为原笔记中的完整实操过程，基于 RHEL 5 / CentOS 5 时代环境（`service`、`chkconfig`、`ifconfig`、`rpm` 手动装依赖），命令在新版系统上多数已被 `systemctl`、`dnf`、`ip` 等替代，此处仅作历史归档与思路参考，**不建议在现代生产环境照搬**。

### 17.1 挂载光盘并安装 telnet（远程连接，端口 23）

```bash
mount /dev/cdrom /mnt/cdrom                            # 挂载光盘到 /mnt
cd /mnt/cdrom/Server                                   # 进入安装包目录
rpm -ivh telnet-server-0.17-39.e15.x86_64.rpm          # 安装 telnet 服务器端
vim /etc/xinetd.d/telnet                               # 修改配置文件（disable = no）
service xinetd status                                  # 查看 xinetd 服务状态
service xinetd restart                                 # 重启 xinetd 服务
netstat -tunl -apu | grep 23                           # 查看 23 端口状态
service iptables stop                                  # 关闭防火墙（各系统命令有区别）
service iptables start                                 # 开启防火墙
```

> ⚠️ telnet 全程明文传输，账号密码可被抓包直接读取，现代环境一律使用 SSH 替代。

### 17.2 安装 MySQL 并开启远程连接（端口 3306）

```bash
cd /mnt/cdrom/Server
rpm -ivh perl-DBI-1.52-2.el5.x86_64.rpm                # 安装依赖
rpm -ivh mysql-5.0.77-3.el5.x86_64.rpm                 # 安装 MySQL 客户端
rpm -ivh perl-DBI-MySQL-3.0007-2.el5.x86_64.rpm        # 安装依赖
rpm -ivh mysql-server-5.0.77-3.el5.x86_64.rpm          # 安装 MySQL 服务端
rpm -q mysql-server                                    # 确认服务端已安装
mysqladmin -u root password '123456'                   # 设置 root 密码
mysql -u root -p123456                                 # 登录 MySQL
netstat -tnl | grep 3306                               # 查看 3306 端口监听情况
```

开启 root 远程访问权限（在 MySQL 内执行）：

```sql
-- 语法：grant <权限> on <库.表> to '<用户>'@'<主机>' identified by '<密码>' [with grant option]
grant all privileges on *.* to 'root'@'%' identified by '123456' with grant option;
-- all privileges：当前用户的所有权限
-- *.*         ：所有数据库的所有表
-- 'root'@'%'  ：授权给 root 用户，% 表示允许任意 IP
-- with grant option：允许级联赋权
flush privileges;                                      -- 刷新权限使其生效
exit                                                   -- 退出数据库
```

> ⚠️ 给 root 开放 `%` 全网访问 + 弱密码，是数据库被入侵的最典型原因。生产环境应：创建最小权限的专用账号、限定来源 IP 段、使用强密码，且 3306 端口不暴露公网。

### 17.3 源码安装与 Tomcat 注册为系统服务

```bash
# 源码安装通用流程
gcc gcc-c++                                  # 安装编译运行环境
./configure --prefix=/usr/local/xxx          # 编译前检查，指定安装路径
make && make install                         # 编译并安装

# 版本管理相关
which java                                   # 查找 java 命令位置
ls -lrt /usr/bin/java                        # 反向查找环境变量 java 的路径

# 把 Tomcat 注册为系统服务
cp -p /usr/local/tomcat/bin/catalina.sh /etc/init.d/tomcat   # 复制启动脚本到 init.d 并重命名
chmod 755 /etc/init.d/tomcat                                 # 赋予可执行权限
chkconfig --add tomcat                                       # 添加为系统服务
chkconfig tomcat on                                          # 设为开机自启
service tomcat start                                         # 启动服务
```

### 17.4 CentOS 7 firewalld 端口管理

```bash
systemctl status firewalld.service                        # 查看防火墙服务状态（d = daemon 守护进程）
# systemctl = system control，CentOS 7 起用于动态管理系统服务与防火墙
firewall-cmd --permanent --zone=public --add-port=8080/tcp   # 永久添加 8080 端口到白名单
firewall-cmd --reload                                        # 重载使永久规则生效
firewall-cmd --zone=public --query-port=8080/tcp             # 查询 8080 端口是否已开放
```

---

## 附：安全操作红线

以下操作在生产环境执行前必须确认，多数不可逆：

| 命令 | 风险 |
| --- | --- |
| `rm -rf /`、`rm -rf /*`、`rm -rf $VAR`（变量为空） | 删除系统或整个目录，数据不可恢复 |
| `dd if=/dev/zero of=/dev/sda` | 覆写整块磁盘 |
| `mkfs` / `fdisk` 对错误设备执行 | 格式化导致数据全丢 |
| `chmod -R 777 /` | 破坏全系统权限，服务会因权限过宽拒绝启动 |
| `> /etc/passwd`、`> /etc/fstab` | 清空关键配置，导致无法登录或无法启动 |
| `iptables -F` / `ufw enable`（未放行 22） | 把自己锁在服务器外面 |
| `crontab -r` | 无确认直接删除全部定时任务 |
| `kill -9` 数据库进程 | 可能导致数据文件损坏、需要恢复 |
| `git push --force` 到共享分支 | 覆盖他人提交，团队历史丢失 |
| `docker system prune -a` | 删除所有停止的容器和未使用镜像 |
| `mv` 覆盖同名重要文件 | 无回收站，原文件直接消失 |
| `userdel -r` | 连同家目录一起删除 |

**通用防护习惯**

1. 破坏性命令前先用 `ls`、`echo`、`pwd` 确认目标范围。
2. 重要文件和配置修改前先 `cp file file.bak.$(date +%Y%m%d)`，或用 `sed -i.bak`。
3. 生产服务器操作前确认有备份、有回滚方案。
4. 用 `rm -i`、`cp -i`、`mv -i` 或在 `~/.bashrc` 中 `alias rm='rm -i'` 增加一道确认。
5. 脚本中删除文件用变量时，先判空：`[[ -n "$DIR" && -d "$DIR" ]] || exit 1`。
6. 密钥、Token、密码不进代码仓库、不进聊天工具、不写死在脚本里，用环境变量或密钥管理服务。
