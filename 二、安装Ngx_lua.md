请先安装LuaJIT 2.1.0-beta3（详见第6.2节）并需要编译ngx_devel_kit模块。 下面是在Nginx上的安装方式（OpenResty自带此模块，不必安装编译）：

`# wget 'http://nginx.org/download/nginx-1.12.2.tar.gz'`

`# git clone https://github.com/simplresty/ngx_devel_kit.git`

`# git clone https://github.com/openresty/lua-nginx-module.git`

`# tar -xzvf nginx-1.12.2.tar.gz`

`# cd nginx-1.12.2/`

`# ./configure --prefix=/usr/local/nginx_1.12.2 \ --add-module=../ngx_devel_kit \ --add-module=../lua-nginx-module --with-ld-opt="-Wl,-rpath,$LUAJIT_LIB"`

`# make && make install`

并不是每个Nginx版本都支持最新的Ngx_lua，目前已知支持最新Ngx_lua的Nginx版本如下：

`1.13.x (last tested: 1.13.6)`

`1.12.x`

`1.11.x (last tested: 1.11.2)`

`1.10.x`

`1.9.x (last tested: 1.9.15)`

`1.8.x`

`1.7.x (last tested: 1.7.10)`

`1.6.x`

如需获取最新版本的支持动态，请参考https://github.com/openresty/lua-nginx-module# nginx-compatibility。