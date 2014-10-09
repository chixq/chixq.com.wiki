_**TL;DR** Fuck the ReadMe below horizon git repo, step by step in this article if you came into some troubles before_ :smile:

**Tai Chi:** Please git clone the openstack/horizon
1thing you have to do (no matter you try to launch horizon or not)
``` 
(sudo) tools/with_env.sh ./run_tests.sh -f 
```

Wait ~~a few~~ minutes for virtualenv's provisioning (everything should be prepared under .venv/)

if you came into error below:
```
UnicodeDecodeError: 'ascii' codec can't decode byte 0xe2 in position 36: ordinal not in range(128) 
```

Please apt-get install python-dev (Ubuntu) or yum install python-devel(Centos/Fedora)