# Linux

在windows种如果要用类似Linux中的shell指令，需要安装cygwin

基础目录结构：

- 根目录：这是所有文件和目录的起始点
- bin：存放二进制文件，即系统命令【自己的指令，写好后，放在这个目录就能生效】
- boot：存放启动Linux系统时，需要的文件【自启文件】
- dev：设备文件目录，包含了系统上所有设备的信息
- etc：系统配置文件
- home：用户的主目录，每个用户都有一个以用户名命名的目录，用于存放个人文件
- lib：存放系统库文件。这些库文件时系统运行程序时需要调用的
- mnt：临时挂载文件系统的目录，也就是外部硬盘
- opt：附加应用程序的安装目录。第三方软件一般安装在这里
- proc：虚拟文件系统，包含系统运行时的信息。它是一个虚拟的文件系统，存储了系统运行时的信息，如进程，内存使用情况等
- root：系统管理员的主目录
- sbin：存放系统管理员使用的二进制文件。这些命令通常用于系统管理任务
- tmp：临时文件目录。系统和用户程序运行时产生的临时文件通常存放在这里
- usr：用户程序和文件的目录。包含了用户使用的应用程序、库文件、头文件等【bin，lib，local，share】
- var：变量文件目录。用于存放经常变化的文件。如日志文件、邮件队列等
- media：挂载的可移动存储设备目录
- srv：服务数据目录。用于存放一些服务的数据文件
- sys：与proc类似的虚拟文件系统，用于获取和设置内核对象的属性

## 连接操作

~~~shell
ssh -p22 username@host
~~~

其中，22为对应的端口号，需要注意的是，需要Linux开启了ssh服务，并且防火墙设置了对应的端口号的开放，同时sshd.conf中也需要做对应设置

此外，验证方式也有多种，除了平常的密码验证之外，还有公私钥的设置

当遇到不会的指令的时候，记得活用man和--help



## 文件相关

### 查看文件：ls

列出目录内容（list directory contents）

~~~shell
ls [option] [FILE,默认是当前目录]
~~~

参数介绍：

~~~shell
ls -a	# 列出当前目录的全部内容，包含隐藏文件
ls --all /etc	# 列出/etc下的所有文件，包含隐藏目录
ls -A	# 别名--almost-all，显示出了当前目录和上级目录外的全部文件，包含隐藏的
ls -l --author	# 配合-l使用，在长列表中显示作者
ls -b	# 别名--escape，对不可见字符用C风格转移
ls -l --block-size=SIZE	# 配合-l，显示文件大小时，根据SIZE作为缩放单位，M代表MB，G代表GB
ls -B	# 别名--ignore-backups，忽略以~结尾的备份文件
ls -ltc	# 按照ctime排序，长列表，即按照状态改变时间排序
ls -C	# 按多列显示，列方向排列
ls --color=auto	# auto表示只有终端时彩色，never则是不彩色，always表示始终彩色
ls -d /etc	# 别名--directory，只列出目录本身，而不是目录内容
ls -D	# 别名--direct，输出适合Emacsdired模式解析的格式
ls -f	# 不排序，自动启用-a和-U，禁用-l的某些统计和--color
ls -F	# 别名--classify，在文件名后添加标记【目录/，可执行*，符号链接@，套接字等】
ls --file-type	# 和-F类似，但不会在可执行文件后添加*，只标记目录等类型
ls --format=single-column	# 指定输出格式，signle-column代表单列
ls -g	# 和-l类似，但不显示拥有者，只显示group
ls -G	# 别名--no-group，不显示group名称
ls --group-directories-first	# 把目录排在前面，文件排在后面。可以配合--sort指定排序方向
ls -lh	# 别名--human-readable，把大小显示成人类易读方式
ls --si	# 和-h类似，但是使用的是1000为基数
ls -H	# 别名--dereference-command-line，对命令行参数中的符号连接，显示其指向的文件信息
ls --dereference-command-line-symlink-to-dir	# 只对命令行参数中，指向目录的符号链接进行解引用
ls --hide="*.tmp"	# 隐藏与后缀为.tmp的文件，如果用了-a，这个效果会被覆盖
ls --hyperlink[=WHEN]	# 让输出的文件名带超链接
ls --indicator-style=WORD	# 设置文件名后缀标记方式，例如none不加标记，slash类似于-p，file-type，classify
ls -i	# 别名--inode，显示每个文件的inode号
ls -I	# 别名--ignorePATTERN，忽略于PATTERN匹配的名称
ls -k	# 别名--kibibytes，配合-s和目录合计时，用1024字节为一个block
ls -L	# 别名--dereference，遇到符号链接时，显示目标文件信息，而不是链接本身信息
ls -m	# 用逗号分隔显示，尽量一行塞满
ls -n	# 别名--numeric-uid-gid，类似-l，但显示用户和组的数字ID
ls -N	# 别名--literal，文件名原样输出，不做任何转义或者引用
ls -o	# 类似-l，但不显示组信息
ls -p	# 别名--indicator-style=slash，目录后加/
ls -q	# 别名--hide-control-chars，不可见字符用？替代
ls --show-control-chars	# 显示不可见字符本体
ls -Q	# 别名--quote-name，用双引号把文件名括起来
ls --quoting-style=WORD	# 控制文件名的引用风格，literal，locale，shell，shell-always等
ls -r	# 别名--reverse，排序结果反转
ls -R	# 别名--recurive，递归列出子目录的内容
ls -s	# 别名--size，在每个文件前面显示占用块大小
ls -S	# 按文件大小排序，大的在前面
ls --sort=WORD	# 用WORD指定排序方向，替代默认按名字排序【none/-U:不排序，size/-S：按大小，time/-t:按时间，version/-v:按版本，extension/-X：按文件扩展名排序】
ls --time=WORD	# 改变默认使用的时间类型【atime/access/use：访问时间，ctime/status：状态改变，birth/creation：创建】

~~~



常用参数：

- a：显示所有文件，包含隐藏文件
- l：显示详细信息
- h：和 l 连用，以易读的格式显示文件大小
- R：递归列出所有子目录的内容
- t：按修改时间排序，最新的在最前面
- r：反向排序
- S：按文件大小排序
- p：在每个文件后面添加斜杠表示目录，添加星号表示可执行文件

## 目录和文件操作

- 切换路径：cd
- 显示当前目录：pwd
- 创建新文件夹：mkdir【递归创建的时候，要用-p，-v显示详细过程】
- 删除目录：rmdir【和mkdir一样的 】
- 创建空文件：touch
- 删除文件：rm【递归删除要用-r，强制删除用-f，交互式-i】
- 拷贝文件：cp source destination
  - 递归拷贝，要用-r或者-R；
  - -i 交互式；
  - -v 详细模式；
  - -p 保留原文件的属性；
  - -f 强制复制；
  - -u 仅党源文件比目标文件新，或者不存在时才复制
- 移动/重命名：mv source destination【和cp参数相同】
- 建立软链接：ln -s source destination【不带-s是硬链接】
- 查看文件：cat file_name【-b 显示行号，不包括空行；-n 显示所有行号，包括空行】
- 分屏显示文件内容：more file_name
  - 空格键，向下滚动一页
  - b，向上滚动一页
  - enter：向下滚动一行
  - q：退出
- 分屏显示文件内容：less file_name
  - 其他几个参数和more相同
  - g，跳转到文件开头
  - G，跳转到文件末尾
- 显示文件开头前N行：head -n 10 file_name【代表显示前10行，默认就是前10行】
- 显示文件结尾前N行：tail -n 10 file_name【其中，加上-f，则代表持续监控文件新内容】
- 搜索文件内容，查找匹配特定模式的行：grep 匹配模式 文件名
  - -i，忽略大小写
  - -v，显示匹配配的行

### 查找文件：find 目录 -name 文件名

基于目录树的文件查找与过滤工具：find [路径] [测试条件] [动作]

其中-type表示指定的文件类型：f 普通文件，d 目录，l 链接符，s socket，p 管道，b/c 块/字符设备

~~~shell
find . -type f -name "*.txt"	# 查找当前目录下文件名的后缀为.txt的文件
find . -type f -a -name "*.txt"	# -a代表与，-o代表或
find . \( -type f -o -type d)
# 定位
find . -maxdepth 1 -type f	# 表示最多递归n层，mindepth则是最少递归层数
find . -iname "*.jpg"	# 在当前目录下查找后缀名为.jpg的文件，忽略大小写
find . -path "*/src/*"	# 按照这个路径匹配
find . - regex '.*\.[ch]'	# 使用正则表达式
find . -size +10M	# 表示筛选出大于10MB的文件
find . -size -10M	# 表示筛选出小于10MB的文件
find . -atime n		# 上次访问天数
find . -mtime n		# 上次修改天数
find . -ctime n		# 权限变更时间
find . -mmin +60	# 超过60分钟
find . -perm 644	# 权限筛选
find . -user root	# 用户筛选，-group则是组筛选
find . -not expression	# 筛选掉这个
find . -print	# 输出文件路径
find . -delete	# 删除匹配的文件
find . -exec CMD {} \;	# 对每个文件执行命令	其中{}代表这个文件
find . -exec CMD {} +;	# 以多个文件为批处理执行
find . -ok CMD {} \;	# 交互确认
find . -path "./build" -prune -o -name "*.cpp" -print	# 排除build目录查找.cpp文件
find . -name "*.TXT" -exec bash -c 'for f; do mv "$f" "${f%.TXT}.txt"; done' _ {} +	# 批量重命名
~~~



## 文本编辑

vim的配置文件，是.vimrc，可以在用户主目录下创建或者编辑，来调整配置

vim有三种模式：

- 普通模式：默认模式，也就是命令模式，用于导航和执行编辑命令
- 插入模式：编辑模式，用于插入和编辑文本
- 命令行模式：末行模式，用于输入命令，如保存文件，搜索文件等

命令模式按【a，i，o】进入编辑模式，按【：，/，？】进入末行模式，这两个模式按esc都是返回命令模式

插入模式

- i，在光标前插入文本；a，在光标后插入文本
- o，在当前行下方新开一行并插入文本；O，在当前行上方新开一行并插入文本
- A，在当前行行首插入文本；I，在当前行行尾插入文本

普通模式：

- 光标控制
  - h，向左；j，向下；k，向上；l，向右
  - G，移动到文件的最后一行；gg，移动到文件的第一行
  - 0，移动到行首；$，移动到行尾
- 复制黏贴
  - yy，复制当前行；nyy，复制当前开始的 n 行
  - yG，复制首行到当前行的内容；ygg，复制当前行到末行的内容
  - p，粘贴到光标所在行后；P，粘贴到光标所在行前
- 删除修改
  - dd，删除当前行；ndd，剪切删除当前行开始的 n 行
  - dG，剪切删除首行到当前行；dgg，剪切删除当前行到末行
  - x，剪切删除光标处的字符；X，剪切删除光标前的字符
- 撤销与恢复
  - u，撤销上一次操作，未退出文件前，可一直撤销到进入文件初始状态
  - ctrl+r，恢复前一次操作

命令行模式

- /word，向下搜索word；?word，向上搜索word
- :%s/old/new/g，在整个文件中，将old替换成new
- :s/old/new/g，在当前行中，将old替换成new
- w，保存；q，退出；x，保存并退出【等同于wq】；!，代表强制执行
- 语法高亮
  - syntax on：开启语法高亮【off，是关闭】
  - set number：打开行号显示【nonumber，是关闭】



## 打包压缩

压缩：gzip 文件名	【-k，保留原始文件，压缩后不删除；-d，解压】

其中，bzip2也是一个道理

打包，相当于将多个文件整理归档，和压缩不同：tar [选项] 包名 被打包的文件

- -c，创建一个新的打包文件
- -v，详细模式
- -f，指定打包文件的名称【这个是吃参数的，需要放在最后】
- -t，列出打包文件内容，不解压
- -x，从打包文件中提取文件
- -z，使用gzip压缩；-j，使用bzip2压缩

~~~shell
# 打包并压缩
tar -czvf archive.tar.gz directory
# 查看打包文件内容
tar -tzvf archive.tar.gz
# 解压
tar -xzvf archive.tar.gz -C 指定路径
~~~



## 权限控制

~~~shell
# 文字设定权限
chmod [角色][操作][权限] 文件
chmod u+x file	# 所有者添加执行权限
chmod o-r file	# 去掉其他用户读取权限
chmod +x file	# 给全部用户添加执行权限
chmod u=rw,g=r,o=r file	# 将文件重新设置权限
chmod a-x file	# 全部去掉执行权限
chmod o=- file	# 去掉其他用户的所有权限
# 数字设置权限
chmod 644 file	# 所有者为读写权限，其他用户只读
~~~



数字设置的话，主要是按位运算：4是读，2是写，1是执行

## 网络相关

查看网卡：ifconfig

为指定接口配置IP地址：ifconfig enth0 192.168.1.100 netmask 255.255.255.0 up

查看网络状态：ping -c 次数 -I 间隔多少s



ip是ifconfig的替代品：

~~~shell
# 显示所有接口信息
ip addr show
# 添加ip地址到接口
ip addr add 192.168.1.100/24 dev eth0
# 删除ip地址
ip addr del 192.168.1.100/24 dev eth0
# 激活/禁用网络接口
ip link set eth0 up
ip link set eth0 down
# 显示路由
ip route show
~~~



netstat用于显示网络连接，路由表，接口统计数等

~~~shell
# 显示所有活动的tcp和udp
netstat -tu
# 显示监听中的tcp和udp端口
netstat -tuln
# 显示进程信息
netstat -tulnp
# 显示路由表
netstat -rn
~~~



其中，l 仅显示监听状态的连接；n 直接使用IP地址，而不是尝试确定符号主机、端口或用户名；

p 显示进程标识符和程序名称，a 显示所有选项，默认不显示listen相关的

c 没间隔一个固定时间，执行该netstat



## 性能统计

cpu信息：/proc/cpuinfo

内存类型：/proc/memifo

内存分析：ps -e -o uid,pid --sort -%mem

~~~shell
# 针对ps的，实际上是几次呢很难过的快照
-ef # unix风格
aux	# bsd风格
--pid pidlist	# gnu风格
ps au -m	# 可以查看进程中的线程
ps -ef	# 打印进程，以及对应的用户归属和子进程
~~~

查看字数：wc【-c，统计字节数；-l，统计行数；-w，统计单词数；-L，打印最长行的长度，不包括换行符】

排序：sort

以某个值进行基数：uniq -c 文件

另外，kill是用于结束进程的，fg是将指定的进程切到前台显示，bg则是切到后台，ctrl+z是挂起

运行的脚本后面加上&代表着转成后台运行

top用来“发现问题”，ps+grep/awk/sed用来“解释问题”

用top的典型场景【按P是CPU模式，按M是MEM模式】和ps的典型场景：

| top      | top      | ps       | ps       |
| -------- | -------- | -------- | -------- |
| 场景     | 原因     | 场景     | 原因     |
| CPU飙升  | 实时排序 | 批量分析 | 静态输出 |
| 内存暴涨 | 动态变化 | 脚本统计 | 可管道   |
| 进程卡死 | 状态可见 | 自动化   | 可复现   |
| 线程问题 | H模式    | 历史对比 | 可保存   |
| 临时排查 | 快速定位 | 精确过滤 | 参数丰富 |



## 进程

进程状态：

- D，处于无法中断的睡眠状态，通常是正在执行阻塞的I/O操作
- R，正在运行或已经就绪等待运行，在队列中等待CPU时间片
- S，等待某个时间完成，例如等待I/O操作或信号量
- T，被作业控制信号停止了，通常是由用户或调试器发出的停止信号
- t，进程被调试器在追踪期间停止了
- W，目前不用了，原来是表示正在进行页面交换操作
- X，表示进程终止
- Z，表示已经终止，但是父进程没有回收资源，导致变成了僵尸进程

~~~shell
# 强制杀进程
kill -9 pid
# 列出当前终端会话正在运行或者停止的进程
jobs
# 用于将一个停止的进程转移到前台余小宁
fg
# 用于将一个已被暂停的进程转到后台继续运行
bg
~~~



### ps

用于查看当前系统进程的“瞬时快照”（snapshot），不是实时刷新；

unix风格：

~~~shell
ps -ef
ps -e -o pid,cmd
~~~

BSD风格，交互常用：

~~~shell
ps aux
ps axjf
~~~

常用的参数

~~~shell
# 查看所有进程
ps -e
ps -ef	# f代表full format全信息
ps aux
# 只看某个PID
ps -p 1234
ps 1234
# 按进程名查
ps -C nginx	# 这里的C代表匹配可执行文件名
# 按用户查，u代表有效用户ID【EUID】，U代表真实用户ID【RUID】
ps -u root
ps -U root
# 按终端查
ps -t pts/0
ps T
# 查运行中的进程
ps r
# 输出格式控制
ps -ef uid,pid,ppid,c,stime,tty,time,cmd
ps -eo pid,user=USER_NAME,%cpu,%mem,cmd
# uid用户，pid进程号，ppid父进程号，c是CPU，stime启动时间，tty终端，time是cpu时间，cmd命令
ps -eo pid,cmd --no-headers	# 不显示表头
# 排序
ps -eo pid,%cpu,cmd --sort=-%cpu	# -代表降序，+代表升序
ps -eo pid,uid,ppid --sort=uid,-ppid
# 查线程
ps -eLF	# LWP/TID线程ID，NLWP线程数
~~~





### top

用来实时、动态查看系统进程状态

整体结构主要分为，系统总体，列名，进程列表

其中h或者？代表帮助，q代表退出

常用命令参数

~~~shell
# 批处理模式
top -b -n 1	# b是不交互，只刷新1次
top -b -n 1 | grep python
# 刷新间隔
top -d 2	# 每2s刷新一次
# 只看某些PID
top -p 1234,5678
# 按用户过滤
top -u root
top -U root
# 线程模式
top -H
# summary区域解释
top - 15:32:01 up 10 days,  3 users,  load average: 1.23, 0.98, 0.76
# [up，系统运行时间；load average，1/5/15分钟负载]
# Tasks: 312 total, 1 running, 311 sleeping, 0 stopped, 0 zombie
# %Cpu(s): 12.3 us【内核态】, 3.1 sy【内核态】, 0.0 ni, 84.1 id【空闲】, 0.3 wa【IO等待】
# us高，应用吃CPU；sy高，内核/系统调用；wa高，IO瓶颈
# MiB Mem : 16000 total, 12000 used, 4000 free
# MiB Swap: 8000 total, 0 used
# avail！=free，swap用多了，系统也扛不住
# 计算实时的结果
top -b -p 1321 -d 1 -n 20 | grep --line-buffered -i pack | awk 'BEGIN{print "cpu,mem"}{cpu+=$9;mem+=$10;print $9,$10}END{print "";print cpu/NR,mem/NR}'
~~~



### free

查看内存使用情况，该指令可以提供关系系统中可用内存，已使用内存，缓存和交换空间等信息

常用参数：

- b，以byte显示内存使用情况
- k，以kb显示内存使用情况
- m，以mb
- g，以gb
- h，根据内存大小自动选择合适的单位显示
- s，间隔数秒，持续观察内存使用情况
- c，显示次数，配合 s 使用



# 三剑客

grep，awk，sed

grep 负责“要不要”，awk 负责“算什么”，sed 负责“变成什么样”

## grep

grep的用法很广，能针对文本，也能定位筛选文件

正则字符：【? 0/1次，* 0/多次，+ 1/多次，{n}刚好n次，{n,m}最少n次，最多m次】

- “.”匹配任意单个字符
- “^”匹配首行
- “$”匹配行尾
- “\\<”匹配单词开始
- “\\>”匹配单词结束
- [abc] 匹配a/b/c，[\^abc]不匹配a/b/c，[a-z]匹配小写字母，[[:digit::]]数字
- --line-buffered，解决某些实时输出的，让他输出一行就打印一行

~~~shell
# 针对内容匹配
grep pattern file	# 针对行
grep -o pattern file	# 针对内容
grep -A -B -C pattern file	# 上下文[A是匹配行后面num行，B是前面，C是前后各num行]
# 针对文件
grep pattern -r file	# 递归查找文件，只显示符合正则的
grep -H 111 /tmp/1		# 展示匹配的文件名
grep -l 111 /tmp/1		# 只展示匹配到的
# 范围
grep -i	file	# 忽略大小写
ps -ef | grep ssh | grep -v grep	# 不显示匹配的，带上-v就是了
grep 111 -r /tmp/demo/ --include "11*"	# 范围和目录范围的约束
# -E使用扩展正则，-F禁止正则，-P使用Perl正则，-G默认
grep -E 'foo|bar' file.txt
grep -P '\d{3}-\d{4}' file.txt
# -i忽略大小写，-v反向匹配，-w按整个单词匹配，-x整行匹配
grep -i "error" log.txt
grep -v "PASS" log.txt	# 找出不含PASS的行
grep -w "cat"	file	# 匹配完整单词cat
grep -x "hello" file	# 整行等于hello的行
# -n打印行号，-H始终显示文件名，-h不显示文件名，-c只输出计数，-o只打印匹配部分，-q静默模式，--color=auto高亮匹配部分
grep -n "main" *.c
grep -c "TODO" src/*	# 只输出TODO出现的次数
grep -o '[0-9]\+' file	# 只显示匹配部分，而不是整行
# -A N显示匹配后的N行，-B N显示匹配前的N行，-C N显示前后N行
grep -C 2 "fatal" log.txt
# -r 递归搜索，-R完全递归，--include=*.cpp只搜索符合模式的文件，--exclude=*.log排除文件，--exclude-dir=dir排除目录
grep -r "main" .	# 文件检索，递归版
grep -R --include="*.cpp" "import" .
grep -r --exclude-dir="build" "TODO" .
# -e "pattern"使用某个模式，-f patterns.txt从文件读取多个模式
grep -f keyword_list.txt source.c
# -a当作文本处理二进制文件，-I忽略二进制文件，-Z在输出文件名后用NULL结尾

~~~

## awk

awk 'pattern{action}'	对数据的处理

指定行数：NR==1	这种表示第一行；字段与字段数\$1，\$2，\$NF这种表示第一列，第二列和最后一列，而\$0则是整行

字段分隔的符号：FS,OFS,RS,ORS其中带O的表述输出时候的控制

FNR代表当前文件内的行号，NF是字段数量，FILENAME是文件名，FS是分隔符，RS是行分隔符

变量定义，需要带上-F '<1>'，例如：BEGIN{FN="_"}表示以\_作为分隔符的

正则表达式：'\$1~/pattern//pattern/'

比较：\$2>2; \$1=="b"

案例：

~~~shell
# BEGIN在处理文件中的每一行之前执行的动作；END在处理文件中的所有行之后执行的动作；中间部分，就是每一行的操作
awk 'BEGIN {print "开始处理"} {操作} END {print "处理结束"}' file

awk '/Running/'	# 整行匹配
awk '$2~/xxx/'	# 第二列中匹配xxx的
awk	'NR==2'		# 取第二行
awk 'NR>1'		# 去掉第一行
awk '/AA/,/BB/'	# 选择从AA行到BB行的
# 行为表达式
awk '{print $0}' file	# 打印整行
awk '{print NR, $0}' file	# NR当前记录的行号
awk '{print $1, $2, NF}' file	# $1,$2这种是第一第二字段；$NF则是最后一个字段，NF是字段数
awk 'BEGIN {FS=","}{print $1, $2}' file				# FS是输入字段的分隔符
awk 'BEGIN {FS=","; OFS=":"} {print $1, $2}' file	# OFS是输出数据的字段分隔符
awk 'BEGIN {RS=""; FS="\n"} {print $1, $2}' file	# RS是输入记录的分隔符【针对行的】
awk 'BEGIN {ORS=";"} {print $1, $2}' file			# ORS输出字段的行分隔符

# -F设置分隔符，--field-separator fs
awk -F ':' '{print $1,$3}' /etc/passwd	# 这里是以：为分隔符
awk '{print $(NF-1)}' file				# 输出倒数第二个字段

# 表达式
awk '/Error/' 文件	# 匹配Error的行
awk '$2~/xxx/' 文件	# 匹配xxx的行
awk '$2>2' 文件		# 匹配字段值大于某个数值的行
awk '$1=="b"' 文件	# 匹配字段值等于某个值的行
awk 'NR>1' 文件		# 从第二行开始处理
awk '/aa/,/bb/' 文件	# 选择从匹配aa的行开始，到匹配bb的行结束、
awk '/1/,NR==2' 文件	# /1/表示从匹配1的行开始，到第二行结束
awk '{$1="abc"; print $0}' 文件	# 修改第一个字段的值，并打印整行

# -v var=value提前设置变量
awk -v name=Zhang 'BEGIN{print name}'
# -f program.awk
awk -f my.awk data.txt
# -e 'program'行内写代码
awk -e 'BEGIN{print "HELLO"}'
# --debug调试模式
awk --debug -f script.awk data.txt
# --profile生成性能剖析
awk --profile -f script.awk input

# 常用函数
split($0, arr, ":"),gsub(/error/,"ok",$0),
if(match($0, /id=([0-9]+)/)){print substr($0, RSTART, RLENGTH)}
# 求平均值
awk 'BEGIN {total=0; FS=","} {total+=$2} END {print total/NR}'
# 计数
awk '{count[$1]++}END{for(k in count) print k,count[k]}'

# 定位分隔符，然后满足401或者500的
awk 'BEGIN{FS=" "}{if($9==401 || $9==500) print $0}END{}'
awk '$9~/(400|500)/'
# top10的IP
awk '{print $1}' | sort | uniq -c | sort -nr | head -3
awk '{
    if (match($0, /([0-9]{3}) ([A-Za-z]+)/, arr)) {
        print "数字: " arr[1];
        print "单词: " arr[2];
    }
}'
~~~

## sed

定位和修改：sed [addr]x[options]

- -e，指定要执行的sed表达式
- -n，抑制默认输出，仅打印指定内容
- -i，直接修改源文件
- -E，启用扩展正则表达式
- --debug，启用调试模式

其他符号：p代表打印，s代表查找替换，d代表删除，a代表追加，c代表改变，i代表插入内容到匹配行之前，

e代表执行，分组匹配则使用：sed 's#([0-9])|([a-z])#\1\2#'

~~~shell
echo 0 1 2 3 4 | sed -E 's#([1-3])([1-3])([1-3])#\3 \2 \1#'
# 输出就变成了 0 3 2 1 4
sed -n '1p' file   		# 只打印第1行
sed -n '30,35p' file	# 打印30行到35行
sed '/pattern/p' file	# 打印包含pattern的行
sed '/pattern1/,/pattern2/p'	# 打印从匹配pattern1到匹配pattern2之间的所有行
sed -n '2p' file		# -n抑制默认输出，打印第二行
sed 's/REGEXP/REPLACEMENT/[FLAGS]' file	# 用REPLACEMENT替换匹配REGEXP内容
sed '1,2d' file			# 删除第一行和第二行
sed '2a\new' file	# 第二行后追加new
sed '2c\new' file	# 将第二行的内容改为new
sed '2i\new' file	# 在第二行前插入new
sed '2e ls' file	# 在第二行执行ls命令
sed -i.bak 's/foo/bar/' file  # 备份为 file.bak
sed -E 's/[0-9]+/NUM/' file

sed 's#\([0-9]\)_\([a-z]\)_#\1 \2#' file	# 将匹配的数字和字母用空格分隔

sed 's/foo/bar/' file      # 替换第一个
sed 's/foo/bar/g' file     # 替换全部
sed 's/[0-9]\+/#/g' file   # 正则替换

sed '3d' file              # 删除第 3 行
sed '/error/d' file        # 删除包含 error 的行
sed '1,10d' file           # 删除 1~10 行
sed '$d' file	# 删除最后一行

sed -n '3p' file
sed -n '/foo/p' file
sed '/pattern/a new text'	# 追加
sed '/pattern/i inserted text'	# 插入在前面
sed '3c NEW_TEXT' file	# 整段替换
sed '/start/{n;d;}' file	# 跳过某些行
sed 'y/abc/ABC/' file    # a->A, b->B, c->C
sed '10q' file    # 打印到第10行并退出
sed '/pattern/w output.txt'	# 写入到文件output.txt中
sed '/pattern/r extra.txt'

# 例子：
sed -n '/400/p;/500/p' file	# 打印包含400或500的行
sed -n '/500/{N;p;}' file	# 匹配500错误行，读取下一行并打印
sed -n 's/.*IP: \([0-9.]*\).*/\1/p' log文件 | sort | uniq -c | sort -nr | head -n 1
sed -n 's/.*URL: \(.*\).*/\1/p' log文件 | sort | uniq -c | sort -nr | head -n 1 | xargs -I {} sed -i 's#{}#新地址#g' log文件

~~~



# Linux环境配置

系统初始化文件/etc/profile

登录用户的初始化文件：~/.bash_profile

bash初始化文件：~/.bashrc



~~~bash
# .bash_profile

# 获取别名和函数
if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi

# 用户特定的环境和启动程序
PATH=$PATH:$HOME/.local/bin:$HOME/bin

export PATH

~~~



- 获取别名和函数：
  - 检查是否存在.bashrc文件，存在则执行
- 设置用户特定环境变量
  - 添加\$HOME/.local/bin和\$HOME/bin到PATH环境变量，以确保这些目录中的可执行文件可以直接在终端中运行
  - export PATH命令将修改后的PATH变量导出，使其在子进程中也可以用

zsh自启动文件：

- 系统级别：/etc/zprofile
- 登录用户特定初始化：~/.zprofile
- shell初始化：~/.zshrc

# Bash编程



~~~shell
# 创建脚本文件
toush bash_script.sh
# 编辑脚本文件
vim bash_script.sh
# 从终端或文件中读取输入
read <variable_name>
read -p "Enter your name: " user_name	# 选项在同一行上输入
read -s -p "Enter your password: " password	# 静默输入
read -a array	# 对数据进行多个输入
# 算术运算
result=$((7+2))
echo "7 + 2 = $result"
# 关系运算
# 赋值
a=5
b=$a
echo "b = $b"
# 等于
if [ $a == $b ]; then
  echo "$a 等于 $b"
else
  echo "$a 不等于 $b"
fi
# 不相等
if [ $a != $b ]; then
  echo "$a 不等于 $b"
else
  echo "$a 等于 $b"
fi
~~~



比较两个数字相等：-eq

比较两个数字不相等：-ne

左大于右：-gt；左小于右：-lt；左大于等于右：-ge；左小于等于右：-le



## 变量

~~~shell
name="abc"
echo $name
echo $BASH
# 只读变量
a="123"
readonly a
a="456"  #此操作将失败
echo $a
# 删除变量
variable_name="some_value"
unset variable_name
echo $variable_name  # 不会输出任何内容
# 字符串拼接
str1="Hello"
str2="World"
str3="${str1} ${str2}"
echo $str3
# 单引号，不会转义命令；双引号，允许解析变量
name="hogwarts"
echo "Hello, $name"   # 使用双引号可以解析变量
echo 'Hello, $name'   # 使用单引号不会解析变量
# 数组
declare -a arr1=("hello" "world")
declare -A arr2=(["key1"]="hello" ["key2"]="world")
echo ${arr1[1]}
echo ${arr2["key1"]}
# 去除所有元素
declare -a arr1=("hello" "world")
echo ${arr1[@]}
echo ${arr1[*]}
# 输出索引
declare -a arr=("hello" "world")
arr+=("hogwarts")
arr[5]="harry"
echo "arr indexes are ${!arr[@]}"
arr indexes are 0 1 2 5
# if语句
age=17
country="USA"
if [ $age -ge 18 ] || ["$country" == "USA"]; then
    echo "You are an adult."
elif [ $age -ge 13 ]; then
    echo "You are a teenager."
else
    echo "You are a child."
fi
# 循环
for fruit in "${arr[@]}"; do
    echo $fruit
done
for ((i = 1; i <= 5; i++)); do
    echo $i
done
for num in {5..0..1}; do
    echo $num
done
# while语句
count=1
while [ $count -le 5 ]; do
    echo $count
    ((count++))
done
~~~



定义函数：

传递的参数有：

- \$0：函数本身
- \$1, \$2...：参数传递的顺序
- \$#：保存传递给函数的位置参数或数量
- \$$：当前进程ID号
- \$*或者\$@：保存传递给参数的所有位置参数或参数
- \$?：显示最后一个命令的退出状态，0表示正常，其他表示错误退出

~~~bash
#!/bin/bash

# 判断输入的数字是否为正数
check_positive() {
    if [ $1 -gt 0 ]; then
        echo "$1 是正数"
    else
        echo "$1 不是正数"
    fi
}

# 调用函数并传递参数
check_positive 5
check_positive -3

~~~





# Git

git的官网git-scm.com/download



## git工作流程

git一共分为四个状态：

- untracked【未跟踪】：未登记，未记录，git还不知道这个文件要不要纳入版本管理
- staged【暂存区】：执行git add 文件，就转为该状态，表示文件已经记录下来了，后面可以一起提交到本地仓库中
- unmodified【未修改】
- modified【已修改】

git分为三个工作区：

- 工作区：对于项目的某个版本独立提取出来的内容
- 暂存区：保存了下一次将提交的文件列表信息，一般在git仓库目录中
- 仓库区：用来保存项目的元数据和对象数据库的地方

~~~git
工作区-》暂存区
添加，修改：git add 文件/目录
删除：git rm 文件
恢复内容：git checkout 文件

暂存区-》仓库区（本地）
保存一小段内容：git commit -m "备注"
回退到某个记录中：git reset 版本号

本地-》远端
同步本地仓库到服务器：git push
同步服务器到本地仓库：git pull

克隆远程仓库
git clone <url>

配置全局账号：
配置用户名：git config --global user.name "your name"
配置邮箱：git config --global user.email "your_email@youremail.com"
查看配置：git config --global --list
生成SSH KEY：ssh-keygen -t rsa -C "your_email@youremail.copm"

初始化本地git：git init
修改远端仓库命中：git remote add [远端仓库名] [对应的仓库]
允许本地和服务端不同，拉去服务端代码：git pull --allow-unrelated-histories origin master
将本地修改提交到服务端：git push --set-upstream origin master

提交更新
提交到本地仓库：git commit -m "comments"【这里是把暂存区的，提交到仓库】
已修改文件跳过使用暂存区域：git commit -a -m "comments"【这个是把修改区的，添加到暂存区并】
推送本地仓库到远程仓库：git push
查看当前文件状态：git status
比较当前文件和暂存区快照间的差异：git diff
查看已暂存的将要添加到下次提交里的内容：git diff --staged

撤销操作
撤销对文件的修改：git checkout <file>
取消暂存：git reset HEAD <file>

移除文件
删除文件：git rm -f <file>
移除暂存区：git rm --cached <file>
~~~



忽略文件：
忽略的规则在.gitignore文件中定义，一个包含所有忽略文件的格式和文件的文件
可以在一个不同的目录下创建多个忽略文件。如果目录中没有一个名为.gitignore的文件，那么就创建一个



## log分析和检索

~~~git
查看项目历史记录
git log

时间筛选
git log --since='2023-02-02 00:00:00'

作者筛选
git log --author='feier'

筛选描述
git log --grep='update'
~~~



## 分支管理策略

在构建分支的时候，需要注意：

- 将功能分支用于所有新功能和bug修复
- 使用拉取请求将功能分支合并到主分支
- 保持高质量的最新主分支

~~~git
创建新分支，但停留在当前分支
git branch 分支名
新建分支，并切换过去
git branch -b 分支名

列出所有本地分支
git branch
列出所有远程分支
git branch -r
列出所有本地与远程分支
git branch -a

切换到指定分支
git checkout 分支名
删除分支
git branch -d 分支名

~~~



## 合并与冲突

~~~git
合并指定分支到当前分支
git merge 其他分支 本分支
重新设置基准
git rebase 其他分支
~~~

























































































