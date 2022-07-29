`mmkv`目前只支持一种Log方式：在执行命令前先写入`MMBP` request。<br>
日志本身是异步写入的，因此不需要担心因等待IO准备而导致IO线程阻塞。

# Config
在config文件中有一项：
```
# 不设置或为其他值则为None，即不持久化和恢复
LogMethod: request

# 设置request log的存放为止
RequestLogLocation: /tmp/.mmkv-request.log

```

# Parser
由于request log是二进制编码的，因此我预先准备了`rlogdump`来解析该文件并显示：
```shell
./build.sh rlogdump
# ./release_build.sh rlogdump
```
`rlogdump`除此之外也有一些选项对log文件做其他处理。