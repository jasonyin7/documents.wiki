#---pull阿里云加速---

1.编辑docker.service文件，添加如下内容：  
vim /usr/lib/systemd/system/docker.service  
EnvironmentFile=-/etc/sysconfig/docker  
ExecStart=/usr/bin/dockerd $OPTIONS  

2.编辑docker文件添加如下内容：  
vim /etc/sysconfig/docker    
OPTIONS='--registry-mirror=https://mdrcba0o.mirror.aliyuncs.com'  

3.重启docker服务  
systemctl restart docker  
systemctl daemon-reload  

4.参考链接：http://blog.csdn.net/bwlab/article/details/50542261  