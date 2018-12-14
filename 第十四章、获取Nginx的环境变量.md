通过Lua API可以获取Nginx的环境变量，用来提升某些业务处理流程，比如有些定时任务只需要在一个worker进程上执行，不需要执行多次，因此可以获取环境变量中worker的ID，在指定的ID上执行任务即可；或者获取Nginx的worker进程是否正在shutdown，以决定是否对数据进行备份操作。

## 14.1　获取环境所在的模块
### ngx.config.subsystem
> 语法：subsystem = ngx.config.subsystem

> 配置环境：set_by_lua*，rewrite_by_lua*，access_by_lua*，content_by_lua*，header_filter_ by_lua*，body_filter_by_lua*，log_by_lua*，ngx.timer.*，init_by_lua*，init_worker_by_lua*

> 含义：获取当前请求的Nginx子环境（http或stream）。如果在http模块下，就返回字符串http；如果在stream模块下，则返回字符串stream。

## 14.2　确认调试模式
### ngx.config.debug

> 语法：debug = ngx.config.debug

> 配置环境：set_by_lua*，rewrite_by_lua*，access_by_lua*，content_by_lua*，header_filter_ by_lua*，body_filter_by_lua*，log_by_lua*，ngx.timer.*，init_by_lua*，init_worker_by_lua*

> 含义：判断请求是否在Debug模式下执行。例如，当需要在Debug模式下，打印某些数据或是执行某些代码时，可以通过这个判断，区分线下测试环境和线上环境。

## 14.3　获取prefix路径
### ngx.config.prefix
> 语法：prefix = ngx.config.prefix()

> 配置环境：set_by_lua*，rewrite_by_lua*，access_by_lua*，content_by_lua*，header_filter_ by_lua*，body_filter_by_lua*，log_by_lua*，ngx.timer.*，init_by_lua*，init_worker_by_lua*

> 含义：获取编译Nginx时--prefix=的路径，如果启动Nginx时使用了参数-p，就以参数-p的值为准。

## 14.4　获取Nginx的版本号
### ngx.config.nginx_version

> 语法：ver = ngx.config.nginx_version

> 配置环境：set_by_lua*，rewrite_by_lua*，access_by_lua*，content_by_lua*，header_filter_ by_lua*，body_filter_by_lua*，log_by_lua*，ngx.timer.*，init_by_lua*，init_worker_by_lua*

> 含义：获取Nginx的版本号，如本书使用的Nginx版本号是1.12.2。

## 14.5　获取configure信息
### ngx.config.nginx_configure

> 语法：str = ngx.config.nginx_configure()

> 配置环境：set_by_lua*，rewrite_by_lua*，access_by_lua*，content_by_lua*，header_filter_ by_lua*，body_filter_by_lua*，log_by_lua*，ngx.timer.*，init_by_lua*

> 含义：获取编译Nginx时./configure命令的信息，返回的是一个字符串。

## 14.6　获取Ngx_Lua的版本号
### ngx.config.ngx_lua_version

> 语法：ver = ngx.config.ngx_lua_version

> 配置环境：set_by_lua*，rewrite_by_lua*，access_by_lua*，content_by_lua*，header_filter_ by_lua*，body_filter_by_lua*，log_by_lua*，ngx.timer.*，init_by_lua*

> 含义：获取Ngx_Lua模块的版本号。可以用来检查Ngx_Lua的版本。例如，当开发某个功能需要使用指定的版本时，可以在代码中进行判断，如果不是指定的版本，可以输出警告信息。

## 14.7　判断worker进程是否退出
### ngx.worker.exiting

> 语法：exiting = ngx.worker.exiting()

> 配置环境：set_by_lua*，rewrite_by_lua*，access_by_lua*，content_by_lua*，header_filter_ by_lua*，body_filter_by_lua*，log_by_lua*，ngx.timer.*，init_by_lua*，init_worker_by_lua*

> 含义：判断Nginx的worker进程是否退出。

## 14.8　获取worker进程的ID

### ngx.worker.id

> 语法：count = ngx.worker.id()

> 配置环境：set_by_lua*，rewrite_by_lua*，access_by_lua*，content_by_lua*，header_filter_ by_lua*，body_filter_by_lua*，log_by_lua*，ngx.timer.*，init_by_lua*

> 含义：获取当前执行的worker进程的ID。worker进程的ID从0开始，依次递增，最大值是worker总数的值减1。

## 14.9　获取worker进程数量
### ngx.worker.count

> 语法：count = ngx.worker.count()

> 配置环境：set_by_lua*，rewrite_by_lua*，access_by_lua*，content_by_lua*，header_filter_ by_lua*，body_filter_by_lua*，log_by_lua*，ngx.timer.*，init_by_lua*，init_worker_by_lua*

> 含义：获取当前Nginx worker进程的数量，即Nginx配置中worker_processes的值。
