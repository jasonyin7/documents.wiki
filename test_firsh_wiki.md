
# **----pull阿里云加速**
1.
# vim /usr/lib/systemd/system/docker.service
EnvironmentFile=-/etc/sysconfig/docker
ExecStart=/usr/bin/dockerd $OPTIONS

2.
# vim /etc/sysconfig/docker  
OPTIONS='--registry-mirror=https://mdrcba0o.mirror.aliyuncs.com'

3.
# systemctl restart docker
# systemctl daemon-reload


参考链接：http://blog.csdn.net/bwlab/article/details/50542261# ## 