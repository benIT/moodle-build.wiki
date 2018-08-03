
## generate ssh keys for jenkins user on the jenkins server:

`vagrant@jenkins:~$ sudo su jenkins`

`cd /var/lib/jenkins/.ssh`

`ssh-keygen -C "jenkins" -f ~jenkins/.ssh/id_rsa -P ""`

`jenkins@jenkins:~/.ssh$ ls`

`id_rsa	id_rsa.pub  known_hosts`


## add public key to your github account

## add private key to your jenkins account

