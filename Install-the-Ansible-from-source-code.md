https://www.sysadmin-community.com/install-ansible-on-debian-9-stretch-or-ubuntu-18-04-from-source/

```
root@ansible:~# apt update
root@ansible:~# apt install make git make python-setuptools gcc python-dev libffi-dev libssl-dev 
root@ansible:~# pip install packaging

root@ansible# git clone git://github.com/ansible/ansible.git && cd ansible
root@ansible# git checkout stable-2.6
root@ansible# source ./hacking/env-setup
root@ansible# make && make install
   
root@ansible# ansible version
ansible 2.6.1.post0

```