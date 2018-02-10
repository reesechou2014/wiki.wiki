* 给某个文件夹下某一类文件付权

```
chmod -R u+x */*.sh
```

* 设置java_home环境变量
```
1. 永久修改，对所有用户有效
    # vi /etc/profile
    //按键盘[Shift + g], 在profile文件最后添加下面的内容:
    export JAVA_HOME = /home/myuser/jdk1.7.0_03
    export PATH = $JAVA_HOME/bin:$PATH
    export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
    [注]：修改文件后如果想马上生效，还要运行 #source /etc/profile
```

* scp 目录

```
scp -r /home/ root@10.101.17.92:/home/

```

* 压缩命令
```
tar -czvf flume-shekou.tar.gz apache-flume-1.7.0-bin-test # 里面还会有个文件夹

```

* 查看磁盘大小
```
df -hl
du -sh *    
```

* jmap查看堆内存情况,导出dump文件
```
jmap -F -dump:format=b,file=/tmp/es_heap.hprof  4969
```