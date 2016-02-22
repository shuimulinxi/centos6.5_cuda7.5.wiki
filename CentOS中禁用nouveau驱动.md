CentOS中禁用nouveau驱动

sudo yum install kernel-devel-$(uname -r) kernel-headers-$(uname -r)

1. 在配置文件中禁用nouveau
	vi /etc/modprobe.d/blacklist.conf 添加：blacklist nouveau
    CentOS 7:
     vim /usr/lib/modprobe.d/dist-blacklist.conf
    或
     vim /lib/modprobe.d/dist-blacklist.conf
     并且在加上blacklist nouveau之后还要加上一行options nouveau modeset=0

2. 备份原来的 initramfs nouveau image镜像
	mv /boot/initramfs-$(uname -r).img /boot/initramfs-$(uname -r)-nouveau.img  

3. 创建新的 initramfs image镜像
	dracut /boot/initramfs-$(uname -r).img $(uname -r)  
4. 以root权限用vi编辑 /etc/inittab 文件，把启动模式改为 init  3 （ 安装完成后需要改回 init  5 ）
所有安装已经完成，重新启动机器

重启

http://blog.csdn.net/Jiang_wm/article/details/39102463
http://changmingzhi.blog.163.com/blog/static/29678048201427104132393/
https://ouxinyu.github.io/Blogs/20140723001.html

