Welcome to Kris' personal knowledge base (PKB). http://chixq.com
## DevOps
* Openstack
  - [Finding Your Way Around The OpenStack Ecosystem: 10 Names To Know][10openstack]
  - horizon, Openstack Cloud Management Web GUI
  - taskFlow, A library to complete workflows/tasks in HA manner
  - keystone, authentication, authorization and service discovery mechanisms via HTTP
* Cloudstack
* Scalr
  - Scalr Webhook Mechanism
* CI Tools
  - Travis CI
  - Jenkins
* Monitor
  - statsD
  - graphite
  - kafka + zookeeper
  - elastic search
      + [[exploringelasticsearch.com|http://exploringelasticsearch.com/]]
      + [[elasticsearch-gmail|https://github.com/oliver006/elasticsearch-gmail]]
  - openTBTD
* Heroku
  - [Heroku API Design Guide][rest-api]
* Docker
  - [[Google Kubernetes]]
  - [Microsoft Kubernetes Visualizer][ms-visualizer]
  - [Docker & Kubernetes on Apache Hadoop YARN][google-docker-kubernetes-hadoop]
  - [Kubernetes-Yarn][kubernetes-yarn]
  - [Multi-node Hadoop cluster on Docker][multi-node-hadoop-docker]
* Hadoop
  - How to setup multi-node hadoop cluster(2.2.0)
    + [Ubuntu][hadoop-ubuntu]
    + [CentOS][hadoop-centos]
  - [[OneFS vs HDFS|https://community.emc.com/docs/DOC-41241]]


## Architecture and Methodology
* [12-Factor][12-factor-eng]
* [12-Factor 中文翻译][12-factor-chn]
* [Shared nothing architecture][shared_nothing]


## Python
* [argparse][py-arg]
* A video cut lib [link][py-cut]
* iPython
* vagrant
* [Automatic XSD validation][py-xml]
* [Python GUI framework -- kivy][py-kivy]
* Turn you python CLI into GUI [link][py-cli2gui]
* [[Docopt|http://docopt.org/]]
    
    抛弃optparse和argparse吧，使用docstrings来构建优雅的，可读性强的，并且复杂（如果你需要的话）的命令行界面。IMO2013年创建的最好的库。
* [[Requests|http://www.python-requests.org/en/latest/]]

    或称为人类使用的HTTP，是一个处理HTTP请求更为pythonic 的方法，比urllib2更更更好用。口碑可见，他在PyPI上下载已经超过5,000,000次。
* [[lxml|http://lxml.de/]] 
    
    libxml2和libxslt的合体。如果你要处理XML或HTML，lxml是最好的选择。
* [[Bottle|http://bottlepy.org/docs/dev/]]

    一个快速，简单，轻量级的WSGI微型web框架。几秒内就能构建小型站点和APIs。所有的框架只有一个py文件，你甚至可以放进任意目录。
* [[sh|http://amoffat.github.io/sh/]]

    一个成熟的Python子进程界面工具，允许你像运行函数一样运行任何程序。超级好用。
* [[Structlog|http://www.structlog.org/en/0.4.0/]]

    一个先进的日志记录处理器。他集成了多个现存的日志记录工具，包含了Python标准库。你可以创建普通记录器，按你所想增加内容，使你的日志拥有持久性和可读性。
* [[Watchdog|http://pythonhosted.org/watchdog/]]

    一个跨平台的Python库和shell工具，可以监视文件系统事件。超级好用，并且容易上手。
* ~~Delorean~~

    ~~可以是你用非常方便的方法来处理数据和时间。设置时区，截取到秒，分，小时，或者甚至使用特殊方法从一个数据迭代到另一个。浏览下文档，里面有很多示例~~
* [[arrow|https://github.com/crsmithdev/arrow]] 
   Modern python time lib


## Web-Framework
* Django
    - [Set up content, understand Django urls, templates and apps][startup-django]

## Linux
* CoreOS
  - [CoreOS etcd][core-etcd]
  - [Getting Started with etcd][gettingstart-etcd]
  - [CoreOS flannel][core-flannel]
* Vim
  - [Learn Vim Progressively][learnvim]
  - Vim vundle plugin management
* tmux
* oh-my-zsh
* dotfile B/R
* ssh & sshrc
* Useful tools
* CmdLine tips
* [[Basic Server Ops]]

## Networking
* "Http 权威指南"
* SSL
  - [[SSL and CA]]
  - [How does SSL/TLS work?][how_ssl_works]
  - [How does a ROOT CA verify a signature][how_ca_verify]

## Nginx
* Load balance on Https
* Oauth
* [[Reverse Proxy (反代)| Nginx Reverse Proxy (with example)]]

## Design
* "Drawing from the Right Side of Your Brain." A book not only teaching you how to draw but teaching you how to think and treat the world.
* [Google polymer][polymer]
* [Bootstrap 3 Material Design][material_design]
* [Stripe， better payment interface][stripe]
* [[Foundation | http://foundation.zurb.com/index.html]]

## Misc (not cataloged)
* Unicode/UTF-8
  - [Unicode in iOS development][unicode-ios]
  - [ASCII，Unicode和UTF-8 by Ruanyifeng][ascii-unicode-utf8]
  - [UTF-8 History][utf8-history]
* [Write the Docs][writethedocs]

***
I am a junior researcher @ Samsung, my work covers mainly on DevOps, Intelligence Computing Platform, Continuous Integration and some relevant technology.

Using github-wiki as PKB is inspired by [Designing a Personal Knowledgebase][pkb]

[pkb]: http://www.acuriousmix.com/2014/09/03/designing-a-personal-knowledgebase/
[rest-api]: https://github.com/interagent/http-api-design
[10openstack]: http://www.scalr.com/blog/finding-your-way-around-the-openstack-ecosystem-10-names-to-know
[learnvim]: http://yannesposito.com/Scratch/en/blog/Learn-Vim-Progressively/
[py-arg]: https://docs.python.org/3/library/argparse.html
[py-xml]: http://lxml.de/validation.html#validation-at-parse-time
[py-cut]: https://github.com/antiboredom/videogrep
[py-cli2gui]: https://github.com/chriskiehl/Gooey
[py-kivy]: http://kivy.org/#home
[how_ssl_works]: http://security.stackexchange.com/questions/20803/how-does-ssl-tls-work
[how_ca_verify]: http://stackoverflow.com/questions/589622/ssl-question-how-does-a-root-ca-verify-a-signature
[material_design]: https://github.com/FezVrasta/bootstrap-material-design
[stripe]: https://stripe.com/
[polymer]: https://www.polymer-project.org/

[unicode-ios]: http://objccn.io/issue-9-1/
[ascii-unicode-utf8]: http://www.ruanyifeng.com/blog/2007/10/ascii_unicode_and_utf-8.html
[utf8-history]: https://www.cl.cam.ac.uk/~mgk25/ucs/utf-8-history.txt

[startup-django]: http://www.webforefront.com/django/setupdjangocontent.html

[12-factor-eng]:http://12factor.net
[12-factor-chn]:http://chixq.com/articles/12-factor-app
[shared_nothing]:https://en.wikipedia.org/wiki/Shared_nothing_architecture

[google-docker-kubernetes-hadoop]:https://docs.google.com/document/d/1R3QJxmrhZXaf9H5xnIdLvQnJvusps8HM-G6sZkFN4nQ/pub
[kubernetes-yarn]:http://hortonworks.com/blog/docker-kubernetes-apache-hadoop-yarn/
[core-etcd]:https://github.com/coreos/etcd
[gettingstart-etcd]:https://coreos.com/docs/distributed-configuration/getting-started-with-etcd/
[multi-node-hadoop-docker]:http://blog.sequenceiq.com/blog/2014/06/19/multinode-hadoop-cluster-on-docker/
[ms-visualizer]:https://github.com/Azure/azure-kubernetes-visualizer
[hadoop-ubuntu]:http://codesfusion.blogspot.sg/2013/10/setup-hadoop-2x-220-on-ubuntu.html?m=1
[hadoop-centos]:http://raseshmori.wordpress.com/2012/10/14/install-hadoop-nextgen-yarn-multi-node-cluster/
[core-flannel]:https://github.com/coreos/flannel#flannel
[writethedocs]:http://docs.writethedocs.org/