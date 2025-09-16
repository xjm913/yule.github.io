> # Linux 环境下 Teamspeak 语音服务器搭建教程
>
> 本文适用于 Linux 环境，采用安装包方式搭建 Teamspeak 语音服务器（避开 Docker 部署的学习成本），适合拥有闲置云服务器且需自建语音服务的用户。
>
> 💡 **小 Tips：推荐使用teamspeak3版本，较.5版本界面更简洁**
>
> ## 一、核心前提：端口配置（必须操作）
>
> 搭建前需确保云服务器的**安全组规则**与**系统防火墙规则**已放通以下端口，否则服务无法正常使用。
>
> | 端口号 | 协议 | 用途              | 放行要求 |
> | ------ | ---- | ----------------- | -------- |
> | 9987   | UDP  | 核心语音服务      | 必须放行 |
> | 30033  | TCP  | 文件传输功能      | 建议放行 |
> | 10011  | TCP  | 服务器查询（raw） | 建议放行 |
> | 10022  | TCP  | 服务器查询（ssh） | 可选放行 |
> | 10080  | TCP  | 网络查询（ssh）   | 可选放行 |
> | 10443  | TCP  | 网络查询（ssh）   | 可选放行 |
> | 41144  | TCP  | TSDNS 服务        | 可选放行 |
>
> > 💡 **小 Tips：云服务器安全组规则添加步骤（以阿里云 / 腾讯云为例）**
>
> 1. 登录云服务商控制台（如阿里云控制台：https://console.aliyun.com/ ，腾讯云控制台：https://console.cloud.tencent.com/ ）；
>
> 1. 进入「云服务器」页面，找到目标服务器，点击进入「安全组」配置页；
>
> 1. 点击「添加安全组规则」，按以下格式填写：
>
> - - 规则方向：**入方向**（客户端向服务器发起连接，需开放入方向端口）；
>
> - - 授权策略：**允许**；
>
> - - 协议类型：对应端口的协议（如 9987 端口选「UDP」，30033 端口选「TCP」）；
>
> - - 端口范围：填写具体端口（如 9987/9987，单个端口无需填写范围）；
>
> - - 授权对象：若仅自己使用，填写个人公网 IP（可通过 https://www.ip138.com/ 查询）；若需多人使用，填写 [0.0.0.0/0](http://0.0.0.0/0)（允许所有 IP 访问，注意安全性）；
>
> 1. 保存规则后，等待 1-2 分钟生效（部分云服务商规则生效有延迟）。
>
> ⚠️ 注意：除了云安全组，还需检查服务器自身防火墙（如 CentOS 的 firewalld、Ubuntu 的 ufw），确保端口已放行，可参考步骤二的「小 Tips」配置系统防火墙。
>
> ## 二、详细部署步骤
>
> ### 1. 安装基础依赖工具
>
> 根据服务器使用的 Linux 发行版，选择对应命令安装所需工具（wget 用于下载文件，bzip2 用于解压安装包，screen 用于后台管理服务）。
>
> #### CentOS 环境
>
> ```
> # 1. 更新系统软件包（确保依赖兼容性，-y 自动确认所有提示）
> yum update -y
> 
> # 2. 依次安装依赖工具
> yum install -y wget
> yum install -y bzip2
> yum install -y screen
> ```
>
> #### Ubuntu 环境
>
> ```
> # 1. 更新系统软件包索引（获取最新软件源信息）
> apt update -y
> 
> # 2. 依次安装依赖工具
> apt install -y wget
> apt install -y bzip2
> apt install -y screen
> ```
>
> > 💡 **小 Tips：系统防火墙端口放行命令（补充操作）**
>
> 若服务器开启了系统防火墙（默认多数云服务器会开启），需额外执行命令放行端口，以常用防火墙为例：
>
> - CentOS（firewalld）：
>
> ```
> # 放行 9987 UDP 端口（永久生效）
> firewall-cmd --permanent --add-port=9987/udp
> # 放行 30033、10011 TCP 端口（永久生效）
> firewall-cmd --permanent --add-port=30033/tcp
> firewall-cmd --permanent --add-port=10011/tcp
> # 重新加载防火墙规则（使配置生效）
> firewall-cmd --reload
> ```
>
> - Ubuntu（ufw）：
>
> ```
> # 放行 9987 UDP 端口
> ufw allow 9987/udp
> # 放行 30033、10011 TCP 端口
> ufw allow 30033/tcp
> ufw allow 10011/tcp
> # 启用防火墙（若未启用）
> ufw enable
> ```
>
> ### 2. 下载并解压 Teamspeak 安装包
>
> 首先通过 cd 命令切换到你希望存放服务文件的目录（例如 /opt，该目录为 Linux 常用的第三方软件安装目录，权限清晰），再执行以下操作：
>
> ```
> # 1. 下载 Teamspeak 服务器安装包（3.13.7 稳定版，适配 amd64 架构，若为其他架构需替换链接）
> wget https://files.teamspeak-services.com/releases/server/3.13.7/teamspeak3-server_linux_amd64-3.13.7.tar.bz2
> 
> # 2. 解压安装包（-x 提取文件，-v 显示解压过程，-j 处理 bzip2 压缩格式，-f 指定压缩包路径）
> tar -xvjf teamspeak3-server_linux_amd64-3.13.7.tar.bz2
> 
> # 3. 进入解压后的服务目录（后续启动、配置服务均需在此目录执行）
> cd teamspeak3-server_linux_amd64
> ```
>
> > 💡 **小 Tips：下载失败的解决办法**
>
> 若执行 wget 命令时出现「连接超时」「无法解析域名」，可尝试：
>
> 1. 检查服务器网络是否正常（执行 ping [baidu.com](http://baidu.com) 测试，能通则网络正常）；
>
> 1. 替换下载链接为国内镜像（如通过 https://mirror.tuna.tsinghua.edu.cn/ 搜索 Teamspeak 镜像，或直接使用 curl 命令下载：curl -O https://files.teamspeak-services.com/releases/server/3.13.7/teamspeak3-server_linux_amd64-3.13.7.tar.bz2）；
>
> 1. 若服务器架构不是 amd64（如 arm 架构，常见于树莓派、部分轻量云服务器），需到 Teamspeak 官网（https://www.teamspeak.com/en/downloads/server/ ）下载对应架构的安装包，替换命令中的链接。
>
> ### 3. 初始化服务并启动
>
> #### （1）接受服务端许可协议
>
> Teamspeak 启动前需确认用户已阅读并接受许可协议，通过创建空文件的方式自动完成确认：
>
> ```
> touch .ts3server_license_accepted
> ```
>
> #### （2）创建后台会话（避免断开 SSH 后服务停止）
>
> 使用 screen 创建独立的终端会话，即使断开 SSH 连接，Teamspeak 服务也能在后台持续运行：
>
> ```
> # 创建名为 "teamspeak" 的会话（名称可自定义，后续管理服务需用到该名称）
> screen -S teamspeak
> ```
>
> > 💡 **小 Tips：screen 会话创建后如何操作？**
>
> 执行 screen -S teamspeak 后，会进入一个新的终端界面，后续的「启动服务」操作需在这个新界面中执行；若误关闭该界面，可通过 screen -r teamspeak 重新进入（需确保会话未被删除）。
>
> #### （3）启动 Teamspeak 服务
>
> ```
> # 执行服务启动脚本（脚本位于当前服务目录下，./ 表示当前目录）
> ./ts3server_startscript.sh start
> ```
>
> #### （4）保存管理员权限 Token
>
> 启动后终端会输出服务日志，**务必找到并复制 "token=" 后的字符串**（示例：token=7f8d9c2e-3a4b-5678-9012-3456789abcde），建议保存到本地记事本 —— 首次使用客户端连接服务器时，需输入该 Token 以获取管理员权限（仅需输入一次）。
>
> > ⚠️ **重要提示：避免使用 root 用户启动服务**
>
> 若当前为 root 用户，启动时会提示「WARNING: Running the server as root is not recommended」，虽不影响演示，但生产环境中存在安全风险，建议按以下步骤创建专用用户：
>
> ```
> # 1. 创建名为 teamspeak 的用户（无登录权限，仅用于运行服务）
> useradd -m -s /sbin/nologin teamspeak
> # 2. 赋予用户服务目录的权限（替换 /opt/teamspeak3-server_linux_amd64 为你的实际目录）
> chown -R teamspeak:teamspeak /opt/teamspeak3-server_linux_amd64
> # 3. 切换到 teamspeak 用户
> su - teamspeak -s /bin/bash
> # 4. 进入服务目录，重新执行启动命令（后续操作均用该用户）
> cd /opt/teamspeak3-server_linux_amd64
> ./ts3server_startscript.sh start
> ```
>
> ## 三、服务管理：screen 常用命令
>
> | 命令                     | 功能说明                                               |
> | ------------------------ | ------------------------------------------------------ |
> | CTRL + A + D             | 退出当前 screen 会话（服务后台继续运行，常用操作）     |
> | screen -r teamspeak      | 重新进入名为 "teamspeak" 的会话（需确保会话存在）      |
> | screen -ls               | 列出所有活跃的 screen 会话（查看会话名称、状态）       |
> | screen -S 新名称         | 创建新的 screen 会话（若需同时运行其他服务）           |
> | screen -X -S 会话名 quit | 强制关闭指定会话（仅当服务需停止且无法正常退出时使用） |
>
> > 💡 **小 Tips：忘记会话名称怎么办？**
>
> 执行 screen -ls 命令，终端会显示所有会话（示例：1234.teamspeak (Detached)），其中 teamspeak 即为会话名称，若显示 1234.pts-0.hostname（无自定义名称），可通过 screen -r 1234（1234 为会话 ID）重新进入。
>
> ## 四、客户端连接与故障排查
>
> ### 1. 客户端连接步骤
>
> 1. 下载 Teamspeak 客户端：前往官网（https://www.teamspeak.com/en/downloads/client/ ），根据本地系统（Windows/macOS/Linux）下载对应版本并安装；
>
> 1. 打开客户端，点击左上角「连接」→「连接到服务器」；
>
> 1. 在弹出窗口中填写：
>
> - - 服务器地址：输入你的云服务器公网 IP（无需填写端口，默认自动匹配 9987 UDP 端口）；
>
> - - 昵称：自定义客户端显示名称（如 "MyTS"）；
>
> 1. 点击「连接」，首次连接会弹出「权限 Token」窗口，粘贴步骤 3.4 保存的 Token，点击「确定」，即可获得管理员权限（后续连接无需重复输入）。
>
> > 💡 **小 Tips：客户端无法找到服务器？**
>
> 若在「服务器列表」中搜索不到自己的服务器，无需担心 —— 自建服务器默认不对外公开，直接通过「连接到服务器」手动输入 IP 即可，无需依赖列表搜索。
>
> ### 2. 常见问题排查
>
> 若无法连接服务器，按以下顺序排查（90% 问题可通过前两步解决）：
>
> 1. **端口放行检查**：
>
> - - 重新确认云安全组是否已添加 9987 UDP、30033 TCP 等必要端口（参考步骤一的 Tips）；
>
> - - 执行系统防火墙命令检查端口状态（CentOS：firewall-cmd --list-ports；Ubuntu：ufw status），确认端口在列表中。
>
> 1. **服务状态检查**：
>
> - - 进入 screen 会话（screen -r teamspeak），执行 ./[ts3server_startscript.sh](http://ts3server_startscript.sh) status，若显示「teamspeak3-server is running」则服务正常；若显示「stopped」，执行 ./[ts3server_startscript.sh](http://ts3server_startscript.sh) restart 重启服务。
>
> 1. **日志排查**：
>
> - - 服务目录下会生成日志文件（如 ts3server.log），执行 cat ts3server.log 查看日志，关键词排查：
>
> - - - 「bind error: Address already in use」：端口被占用，需更换端口或停止占用端口的进程（执行 netstat -tulpn | grep 9987 查看占用进程）；
>
> - - - 「Permission denied」：权限不足，需重新执行 chown -R teamspeak:teamspeak 服务目录 赋予权限。
>
> > 💡 **小 Tips：快速测试端口是否可通**
>
> 本地电脑可通过「Telnet」或「nc」命令测试端口连通性（以 9987 UDP 端口为例）：
>
> - Windows：打开命令提示符，执行 telnet 服务器IP 9987（若提示 “无法打开连接”，需先在「控制面板 - 程序 - 启用或关闭 Windows 功能」中勾选「Telnet 客户端」）；
>
> - macOS/Linux：执行 nc -u -z -w 2 服务器IP 9987，若终端无报错且快速返回，说明端口可通。