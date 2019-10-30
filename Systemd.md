# 管理服务
* 重起守护进程: systemctl daemon-reload
* 命令：systemctl  command name.service
* 启动：systemctl start name.service
* 停止：systemctl stop name.service
* 重启：systemctl restart name.service
* 状态：systemctl status name.service
* 条件式重启: systemctl try-restart name.service  (已启动才重启，否则不做任何操作)
* 重载或重启服务: systemctl reload-or-try-restart name.service (先加载，然后再启动)
* 禁止自动和手动启动: systemctl mask name.service
* 取消禁止: systemctl unmask name.service (删除此前创建的链接)
* 服务查看: systemctl is-active name.service (查看某服务当前激活与否的状态, 如果启动会显示active，否则会显示unknown)
* 查看所有已经激活的服务: systemctl list-units –t | -type service
* 查看所有服务: systemctl list-units –t -a
* 设定某服务开机启动: systemctl enable name.service
* 设定某服务开机禁止启动: systemctl disable name.service
* 查看所有服务的开机自启状态: systemctl list-unit-files -t service
* 查看服务是否开机自启: systemctl is-enabled name.servcic
* 查看服务的依赖关系: systemctl list-dependencies
* 查看启动失败的服务: systemctl -failed -t service
* 查看服务单元的启用和禁用状态: systemctl list-unit-files –t=service
* 杀死进程: systemctl kill 进程名
* 服务状态: systemctl list-units -t service -a 显示状态
    * loaded：unit配置文件已处理
    * active（running）：一次或多次持续处理的运行
    * active（exited）：成功完成一次性的配置
    * active（waiting）:运行中，等待一个事件
    * inactive：不运行
    * enabled：开机启动
    * disabled：开机不启动
    * static：开机不启动，但可以被另一个启用的服务激活
* 查看依赖性: systemctl list-dependencies graphical.target
* 查看默认运行级别: systemctl get-default
* 级别切换: systemctl isolate muti-user.target  注意：只有当/lib/system/system/*.target文件中AllowIsolate=yes时才能奇幻（修改文件需执行systemctl daemon-reload生效）
* 设定默认运行级别: systemctl set-default muti-user.target (实则将multi-user.target链接至default.target)
ls –l /etc/system/system/default.target
* 进入紧急救援模式: systemctl rescue
* 切换至emergency模式: systemctl emergency
* 关机：systemctl halt systemctl poweroff
* 重启：systemctl reboot
* 挂起：systemctl suspend
* 休眠：systemctl hibernate
* 休眠并挂起：systemctl hybrid-sleep
* 分析systemd启动过程: systemd-analyze 
* 分析每个进程在引导时花费的时间: systemd-analyze blame
* 分析启动时的关键链: systemd-analyze critical-chain

# 配置文件
## unit文件格式
以#开头的行后面的内容会被认为是注释
相关布尔值，1、yes、on、ture都是开启，0、no、off、false都是关闭
时间单位默认是秒

## Unit文件组成
* [Unit]：定义与Unit类型无关的通用选项，用于提供unit的扫描信息，unit行为及依赖关系等
* [Service]：与特定类型相关的专用选项；此处为Service类型
* [Install]：定义由“systemctl enable及systemctl disable”命令在实现服务启用或禁用时用到的一些选项

## Unit段常用选项
* Description：描述信息
* After：定义unit的启动次序，表示当前unit应该晚于哪些unit启动，其功能与before相反
* Requires：依赖到的其他units，强依赖，被依赖的units无法激活时，当前unit即无法激活
* Wants：依赖到的其他units，弱依赖
* Conflicts：定义units间的冲突关系

## Service段常用选项
* Type：定义硬性ExecStart及相关参数的功能的unit进程启动类型
* simple：默认值；这个daemon主要有ExecStart接的指令串来启动，启动后常驻于内存中
* forking：由ExecStart启动的程序透过spawns延伸出其他子程序来作为此daemon的主要服务原生父程序在启动结束后就会终止
* onshot：用于执行一项任务，随后立即退出的服务，不会常驻于内存中
* notify：与simple相同，但约定服务会在就绪后想systemd发送一个信号，需要配合NotifyAccess来让Systemd接收消息
* idle：与simple类似，要执行这个daemon必须要所有的工作都顺利执行完毕后才会执行。这类的daemon通常是开机到最后才只能即可的服务
* EnvironmentFile：环境配置文件
* ExeStart：指明启动unit要运行命令或脚本的绝对路径
* ExeStartPre：ExecStart前运行
* ExeStartPost：ExecStart后运行
* ExecStop：指明停止unit要运行的命令或脚本
* Restart：当设定Restart=1时，则当次daemon服务意外终止后，会在此自动启动此服务

## Install段常用选项
* Alias：别名(可使用systemctl command Alial.service)
* RequiredBy:被那些units所依赖，强依赖
* WantedBy：被那些units所依赖，弱依赖
* Also：安装本服务的时候还要安装别的相关服务

