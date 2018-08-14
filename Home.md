Welcome to the blog-node wiki!

使用前请先阅读 [readMe](https://github.com/weihomechen/blog-node/blob/master/README.md)

## 上传（图片等）报错

请使用正确的配置信息：

```js
// config.default.js
exports.oss = {
  // use the correct config、accessKeyId、accessKeySecret
  client: {
    accessKeyId: your accessKeyId,
    accessKeySecret: your accessKeySecret,
    bucket: your bucket,
    endpoint: your endpoint,
    timeout: '60s',
    secure: true,
  },
};
```

## 关于mysql支持emoji表情

如果执行完sql文件发现插入emoji表情报错，需要设置字符集为utf8mb4

1、 先停止MySQLServer服务

2、修改 `my.cnf` 或者 `mysql.ini`：

```
[client]
default-character-set = utf8mb4

[mysql]
default-character-set = utf8mb4

[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
init_connect='SET NAMES utf8mb4'
```

3、然后重启 `service mysql restart`

4、进入mysql，查看相关字符集：`SHOW VARIABLES WHERE Variable_name LIKE 'character\_set\_%' OR Variable_name LIKE 'collation%';`

