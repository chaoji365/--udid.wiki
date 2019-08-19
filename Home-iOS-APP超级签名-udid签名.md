
iOS超级签名简单概括就是把udid安装方式实现了自动化。
 

类似于下面这个真机调试教程的过程，实现了自动化！

[http://www.applicationloader.net/blog/zh/152.html](http://www.applicationloader.net/blog/zh/152.html)
 

苹果开发者个人账号及公司账号都可以用来制作iOS超级签名！
![](http://www.applicationloader.net/blog/wp-content/uploads/2019/07/QQ%E5%9B%BE%E7%89%8720190724134713.png)


下面详细介绍具体原理！分三个步骤！

 

1、苹果手机扫码打开iOS超级签名分发链接，安装一个描述文件以便获取udid！

2、超级签名系统自动获取本手机的udid，并制作相应udid的证书文件，系统后台快速重签ipa原包！

3、再次打开iOS超级签名分发链接安装，即可安装系统重签好的iOS应用！

 

udid安装方式的优点及缺点！

 

优点

相比企业证书，这种方式更加的稳定，只要自己不在后台删除证书，基本可以稳稳定定用一年（证书最多一年有效期）！

 

缺点

 

最多就加100个iPhone手机udid安装，且中途不能删除udid进行替换！开发者账号年费688人民币成本安装100个苹果手机！

自动化重签名工具分享

[http://s.kxapp.com/](http://s.kxapp.com/)


 