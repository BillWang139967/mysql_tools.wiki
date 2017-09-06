## 待做事项
### mysql 备份相关
* [ ] 每次备份数据库 OK 后将最后一次备份成功的备份目录输出到 mysql_backup_last.log
* [ ] 备份脚本添加参数
    * 不加参数执行会提示使用方法
    * -b 备份(backup)
    * -r 回滚(rollback) 根据 mysql_backup_last.log 日志回滚最新的一次备份
### mysql 主从自动切换
