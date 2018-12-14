第2章介绍了Nginx的内置变量，如果需要读取Nginx的内置变量可以使用ngx.var.VARIABLE。

语法：ngx.var.VAR_NAME

配置环境：set_by_lua*，rewrite_by_lua*，access_by_lua*，content_by_lua*，header_filter_ by_lua*，body_filter_by_lua*，og_by_lua*

含义：读写Nginx的变量值。例如HTTP请求头、Nginx set的变量、URL参数，甚至Nginx通过正则表达式捕获的$1、$2等值（获取方式是ngx.var[1]、ngx.var[2]，依此类推）。

示例如下：

`server { `

    `listen 80; `

    `server_name testnginx.com; `

    `location ~ ^/([a-z]+)/var.html { set $a '';`

    `set $b '';`

    `set $c ''; `

    `set $d ''; `

    `rewrite_by_lua_block { local ngx = require "ngx" `

    `--将1赋值给变量a `

    `ngx.var.a = '1' `

    `--获取HTTP请求头中user_agent的值并赋值给变量b `

    `ngx.var.b = ngx.var.http_user_agent `

    `--获取参数test的值赋值给变量c `

    `ngx.var.c = ngx.var.arg_test `

    `--获取location中正则表达式捕获的的值并赋值给变量d `

    `ngx.var.d = ngx.var[1] } `

    `echo $a; `

    `echo $b; `

    `echo $c;`

    `echo $d; `

   `}`

执行结果如下：

`# curl -i 'http://testnginx.com/nginx/var.html?test=12132&a=2&b=c&dd'`

`HTTP/1.1 200 OK`

`Server: nginx/1.12.2`

`Date: Thu, 07 Jun 2018 07:22:32 GMT`

`Content-Type: text/html`

`Transfer-Encoding: chunked`

`Connection: keep-alive`

`1`

`curl/7.19.7 (x86_64-redhat-linux-gnu) libcurl/7.19.7 NSS/3.19.1 Basic ECC zlib/1.2.3 libidn/1.18 libssh2/1.4.2 12132`

`nginx`

如果是未定义的Nginx变量，是无法直接在Lua中进行读取的。而且有些变量只能读取，无法进行修改，如$query_string、$arg_PARAMETER和$http_NAME。