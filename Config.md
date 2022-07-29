配置文件默认是与`mmkv-sever`放在同一个目录。<br>
当然你也可以指定配置文件的位置：
```shell
$ ./mmkv-server --config/-c location
```

# Format
配置文件的格式是`Field: Value`行构成的

# Field
* `LogMethod`
  *  request: 写入`MMBP`请求，支持读取`MMBP`请求恢复DB
  *  other: 不执行Log和Recover
* `ExpirationCheckCycle`：主动检测过期键的周期（默认：60秒）
* `RequestLogLocation`：request log存放的位置（默认：/tmp/.mmkv-request.log）