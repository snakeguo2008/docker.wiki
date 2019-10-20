Welcome to the docker wiki!

#docker使用过程中遇到的问题

##1、当业务机器上的所有docker服务都往stdin 和stderr写入日志时，往往会导致磁盘爆满（如有必要，应挂载足够大的磁盘空间）

解决方案:  

  step1:
```
     du -d1 -h /var/lib/docker/containers | sort -h #查看docker容器下 一级目录的磁盘空间
```

  step2:
```
     cat /dev/null > /var/lib/docker/containers/container_id/container_log_name #清理容器下的日志
```

  step3:
```
     docker run -it --log-opt max-size=10m --log-opt max-file=3 alpine ash #通过参数设置日志格式的大小
```