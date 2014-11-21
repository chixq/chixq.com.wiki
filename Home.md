Welcome to Kris' personal knowledge base (PKB).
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

## Misc (not cataloged)
* Unicode/UTF-8
  - [Unicode in iOS development][unicode-ios]
  - [ASCII，Unicode和UTF-8 by Ruanyifeng][ascii-unicode-utf8]
  - [UTF-8 History][utf8-history]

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