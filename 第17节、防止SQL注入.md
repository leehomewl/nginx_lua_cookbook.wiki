Lua API还提供了ngx.quote_sql_str指令，它可以按照MySQL格式把字符串转义为SQL语句，如果Nginx需要和MySQL数据库打交道，该指令也可以用来防止SQL注入（Nginx和数据库的交互详见第9章）。

### ngx.quote_sql_str
> 语法：quoted_value = ngx.quote_sql_str(raw_value)

> 配置环境：set_by_lua*，rewrite_by_lua*，access_by_lua*，content_by_lua*，header_filter_ by_lua*，body_filter_by_lua*，log_by_lua*，ngx.timer.*，balancer_by_lua*，ssl_certificate_ by_lua*，ssl_session_fetch_by_lua*，ssl_session_store_by_lua*

17.6　判断是否为子请求
### ngx.is_subrequest

> 语法：value = ngx.is_subrequest

> 配置环境：set_by_lua*，rewrite_by_lua*，access_by_lua*，content_by_lua*，header_filter_ by_lua*，body_filter_by_lua*，log_by_lua*

> 含义：判断当前请求是否为Nginx的子请求，如果是，则结果为true；反之为false。

> 示例：

`server {`

    `listen       80;`

    `server_name  testnginx.com;`

    `default_type 'text/plain';`

    `location /main1 {`

         `echo_location /test;`

    `}`

    `location /main2 {`

       `content_by_lua_block {`

         `return ngx.exec('/test');`

       `}`

    `}`

    `location /main3 {`

       `content_by_lua_block {`

          `local res = ngx.location.capture("/test")`

          `ngx.say(res.body)`

       `}`

    `}`

    `location /test {`

      `content_by_lua_block {`

          `ngx.say('test');`

          `ngx.say('is_subrequest: ',ngx.is_subrequest);`

      `}`

    `}`

`}`

执行结果如下：

`[root@testnginx ~]# curl  'http://testnginx.com/main1'`

`test`

`is_subrequest: true`

`[root@testnginx ~]# curl  'http://testnginx.com/main2'`

`test`

`is_subrequest: false`

`[root@testnginx ~]# curl  'http://testnginx.com/main3'`

`test`

`is_subrequest: true`

从执行结果可以看出，ngx.exec命令执行的不是子请求，而是内部重定向；echo_location和ngx.location.capture命令执行的是子请求。
## 17.7　设置MIME类型

当Ngx_Lua作为响应体输出时，默认会使用Nginx的MIME类型，但这会导致响应体的数据类型（如json、html等）无法区分。
可以使用default_type来定义Lua输出响应体的数据类型，例如定义为json格式，可以进行如下配置：

default_type application/json;

> 语法：default_type mime-type;

> 默认值：default_type text/plain;

> 上下文：http，server，location

> 建议： Lua输出的所有响应数据都加上数据类型，也可以在Ngx_Lua输出时新增一个请求头Content-Type来表明请求类型。
