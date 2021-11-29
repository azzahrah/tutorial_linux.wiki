[Sumber Artikel](https://titanwolf.org/Network/Articles/Article?AID=324ebdcb-138e-48ad-8c3d-6a6cb5b310a1)


Netty Tcp load balancing (on) ---- Nginx
Why load balancing
With the increase in the number of devices connected to a single server to support a finite number of TCP long connection, this time need to change the architecture program, in general, to scale, increase multiple server program. How long the TCP connection balancing routing to a different server, this time on the need to implement load balancing.

Two different scenarios and programs
Now I think of two scenarios are:

The client is relatively simple, all clients will be connected with a domain name and ip port. The client does not request to the list of available servers, according to the specific selection list and then go to a different server. For example, some of the DTU and other hardware equipment or because the pre-load balancing is not considered caused by leftover from the old project.
solution:
do on the destination server TCP load balancing, forwarded to different servers, but this program needs to address single point of failure load balancing server. For example, you can open TCP load balancing is achieved by Nginx.
The client itself is realized requests a list of available servers, and then to connect to different servers based on the list.

Option One: Nginx load balancing
1. Install Nginx
reference information: https://my.oschina.net/ouyush...
Reference information: http://www.jiagoumi.com/work/...
(0) installed dependent software

(1) Download: wget http://nginx.org/download/ngi...

(2) extracting: the execution instruction

tar -xzvf nginx-1.12.2.tar.gz -C 你的目录
(3) Configuration: with-stream parameters need to add nginx tcp load balancing needs

 ./configure --prefix=/opt/nginx-1.9.3 --with-http_stub_status_module --with-http_realip_module --with-http_ssl_module --with-pcre --with-http_realip_module --with-stream
(4)make

(5)make install
nginx will be installed into a specific folder/opt, if you are prompted to download the tarball beginning to change directories, compile and install a similar error


The source packages moved to other directories can be solved.

2. Modify nginx.conf add load balancing configuration
official Example:

worker_processes auto;

error_log/var/log/nginx/error.log info;

events {
    worker_connections  1024;
}

stream {
    upstream backend {
        hash $remote_addr consistent;

        server backend1.example.com:12345 weight=5;
        server 127.0.0.1:12345            max_fails=3 fail_timeout=30s;
        server unix:/tmp/backend3;
    }

    upstream dns {
       server 192.168.0.1:53535;
       server dns.example.com:53;
    }

    server {
        listen 12345;
        proxy_connect_timeout 1s;
        proxy_timeout 3s;
        proxy_pass backend;
    }

    server {
        listen 127.0.0.1:53 udp;
        proxy_responses 1;
        proxy_timeout 20s;
        proxy_pass dns;
    }

    server {
        listen [::1]:12345;
        proxy_pass unix:/tmp/stream.socket;
    }
}

```
Custom test configuration as follows:

#tcp load balance
stream{
        #更多更详细的参数，查看文档或网络
        upstream netty_test{
                server 192.168.0.26:6666 weight=1;
                server 192.168.0.26:6667 weight=1;
        }

        server{
                listen 6665;
                proxy_pass netty_test;
        }
}


http {
    include       mime.types;
    default_type  application/octet-stream;
    ...
```

The above configuration is only for the convenience of the test, so the configuration is relatively simple, the production environment, see the official detailed configuration examples.
Do not forget to open the relevant port will lead to the presence of a firewall can not connect.

3. Connect test
launch two netty server program, will be deployed in a production environment to different servers, tested here, netty start two programs on the same PC, ports 6666 and 6667, respectively. Use client connections 192.168.0.26:6665, when establishing the connection 4, the client is routed to an average of 6667 and two server 192.168.0.26:6666