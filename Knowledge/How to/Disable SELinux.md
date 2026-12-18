SELinux is often enabled by default, to improve Linux security.
But it can be quite restrictive.

# Disable SELinux Temporarily

To disable **SELinux** temporarily, issue the command below as root:
`echo 0 > /selinux/enforce`

Alternatively, you can use the `setenforce` tool as follows:
`setenforce 0`

Else, use the **Permissive** option instead of **0** as below:
`setenforce Permissive`

These methods above will only work until the next **reboot**, therefore to disable SELinux permanently, move to the next section.

# Disable SELinux Permanently

To permanently disable SELinux, use your [favorite text editor](https://www.tecmint.com/linux-command-line-editors/) to open the file `/etc/sysconfig/selinux` as follows:

`vi /etc/sysconfig/selinux`

Then change the directive `SELinux=enforcing` to `SELinux=disabled` as shown in the below image.

Then, save and exit the file, for the changes to take effect, you need to **reboot** your system and then check the status of SELinux using **sestatus** command as shown:
`sestatus`

In conclusion, we moved through the simple steps you can follow to disable **SELinux** on **CentOS/RHEL** and **Fedora**. There is nothing much to cover under this topic but additionally, finding out more about SELinux can prove helpful especially for those interested in exploring security features in Linux.

([source](https://www.tecmint.com/disable-selinux-in-centos-rhel-fedora/))

***
