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
* 查看所有已经激活的服务: systemctl list-units –t|–type service
