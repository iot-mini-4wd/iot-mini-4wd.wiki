# 外部接続時の注意点
MaBeee.appがlocalhost以外からのアクセスを禁止しているため、
nginx経由で外部からアクセスできるようにする必要がある

    brew install nginx

下記のように localtion/ の設定を書き換えて 8080 ポートアクセスを全て Mabeee.app の 11111 番ポートに飛ばすようにする。
この時、proxy_pass の右辺値を 0.0.0.0 にセットすると、アクセス元IPがそのまま Mabeee.app に飛んでしまい、
Mabeeeからはじかれてしまうため、 127.0.0.1 にセットする必要があることに注意。

    /usr/local/etc/nginx/nginx.conf

    http {
        ...
        server {
            listen 8080;
            ...
            location / {
                #root   html;
                #index  index.html index.htm;
                proxy_pass  http://127.0.0.1:11111;
            }
            ...
        }
        ...
    }

開始する場合は

    nginx

停止する場合は

    nginx -s stop

外部から、自マシンのIPアドレスにアクセスし、mabeeeの各restへの対応が見られるようであればOK
