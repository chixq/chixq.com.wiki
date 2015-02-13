* Redmine
 - [Simple Redmine deployment][redmine]
 - [Webrick slow on HTTPs][webrick-slow]

* JIRA

现在官方都有bin包，直接执行按Tutorial下一步就可以了。这里提供一些出错或者异常情况的Tips：

1. JIRA很吃内存，往往内存不够启动失败，在服务器允许的情况下，建议增大JVM内存
` set JAVA_OPTS=-server -Xms512m -Xmx1024m `
   或者在`$JIRA_HOME/bin/setenv.sh` 中修改。

2. JIRA上的插件如果过多，启动时会很慢，太慢的话会导致plugins加载不上，所以可以适当延长JIRA启动时plugin的等待时间，避免出现错误。在`$JIRA_HOME/bin/setenv.sh` 中设置 ` JVM_SUPPORT_RECOMMENDED_ARGS="-Datlassian.plugins.enable.wait=300" `






[redmine]: http://www.k336.org/2013/12/simple-redmine-deployment.html
[webrick-slow]: https://github.com/raesene/dradisframework/commit/705d067eb9eef9ac98de29439757a0b1102c15cc