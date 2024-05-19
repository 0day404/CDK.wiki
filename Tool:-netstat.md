```
cdk netstat
2024/05/18 16:21:23 [+] run netstat, using RunNestat()
ipType          connection      localAddr                       status                  remoteAddr                      pid
ipv4            tcp             127.0.0.1:1080                  LISTEN                  0.0.0.0:0                       6158
ipv4            tcp             127.0.0.1:37353                 LISTEN                  0.0.0.0:0                       10863
ipv4            tcp             127.0.0.1:46605                 LISTEN                  0.0.0.0:0                       963
ipv4            tcp             127.0.0.1:35477                 LISTEN                  0.0.0.0:0                       1057
ipv4            tcp             127.0.0.1:51730                 ESTABLISHED             127.0.0.1:1080                  0
ipv4            tcp             127.0.0.1:1080                  TIME_WAIT               127.0.0.1:51798                 0
ipv4            tcp             127.0.0.1:37353                 ESTABLISHED             127.0.0.1:52380                 10863
ipv4            tcp             127.0.0.1:52974                 ESTABLISHED             127.0.0.1:46605                 17113
ipv4            tcp             172.29.163.81:53568             ESTABLISHED             101.32.76.192:1443              6158
ipv4            tcp             127.0.0.1:51782                 ESTABLISHED             127.0.0.1:1080                  0
ipv4            tcp             127.0.0.1:1080                  ESTABLISHED             127.0.0.1:51786                 6158
ipv4            tcp             127.0.0.1:46605                 ESTABLISHED             127.0.0.1:52978                 963
ipv4            tcp             127.0.0.1:52384                 ESTABLISHED             127.0.0.1:37353                 17140
ipv4            tcp             127.0.0.1:46605                 ESTABLISHED             127.0.0.1:52974                 1057
ipv4            tcp             127.0.0.1:52380                 ESTABLISHED             127.0.0.1:37353                 17116
ipv4            tcp             127.0.0.1:1080                  ESTABLISHED             127.0.0.1:51782                 6158
ipv4            tcp             127.0.0.1:52978                 ESTABLISHED             127.0.0.1:46605                 17131
ipv4            tcp             127.0.0.1:37353                 ESTABLISHED             127.0.0.1:52384                 10957
ipv4            tcp             127.0.0.1:1080                  ESTABLISHED             127.0.0.1:51730                 6158
ipv4            tcp             127.0.0.1:50712                 ESTABLISHED             127.0.0.1:1080                  0
ipv4            tcp             127.0.0.1:1080                  ESTABLISHED             127.0.0.1:50712                 6158
ipv4            tcp             172.29.163.81:54586             ESTABLISHED             101.32.76.192:1443              6158
ipv4            tcp             172.29.163.81:54638             ESTABLISHED             101.32.76.192:1443              6158
ipv4            tcp             127.0.0.1:51786                 ESTABLISHED             127.0.0.1:1080                  0
ipv4            tcp             172.29.163.81:54642             ESTABLISHED             101.32.76.192:1443              6158
```

Thx to @homelanmder