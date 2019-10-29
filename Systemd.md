# 管理服务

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
