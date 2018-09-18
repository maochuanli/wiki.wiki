https://groups.google.com/forum/#!topic/Ansible-project/ub5rXv3Jg2c

https://docs.ansible.com/ansible/latest/user_guide/windows_winrm.html#authentication-options
```
# Run on WSL Debian
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt-get install python-dev libkrb5-dev krb5-user python-pip git libffi-dev libssl-dev -y
sudo apt-get install ansible
sudo pip install pywinrm[kerberos]
git clone  http://nzqatestrepo.kiwiplan.co.nz/gitlab/kiwicloud/kiwi.cloud.web.git
cd kiwi.cloud.web/cloud.data.home/ansible.workspace/testcomplete/
kinit sqa@KIWIPLAN.CO.NZ
ansible-playbook -i tc.inventory UpdateTC.yml  --extra-var "tcgroup=tc8" -e '@tc.vars.json' -v

# Via Apt (Ubuntu)
sudo apt-get install python-dev libkrb5-dev krb5-user
pip install pywinrm[kerberos]

apt-add-repository ppa:ansible/ansible
apt-get install ansible
apt-get install python-dev libkrb5-dev krb5-user
apt-get install python-pip git libffi-dev libssl-dev -y
pip install ansible pywinrm
pip install ansible pywinrm
apt-get install python-dev libkrb5-dev krb5-user
pip install cryptography
pip install kerberos
pip install ntlm-auth
pip install pykerberos
pip install "pywinrm>=0.2.2"
pip install "pywinrm>=0.2.2"--upgrade
pip install pywinrm[credssp]
pip install pywinrm[kerberos]
pip install requests
pip install requests-kerberos
pip install requests_kerberos --upgrade
pip install requests_ntlm
pip install requests_ntlm --upgrade

```
### Notice for Ubuntu/Debian OS
```
# this may help with some errors
pip uninstall pyOpenSSL
```
## For centos7 
```
sudo yum -y install python-devel krb5-devel krb5-libs krb5-workstation git gcc ansible
git clone  http://nzqatestrepo.kiwiplan.co.nz/gitlab/kiwicloud/kiwi.cloud.web.git
sudo pip install pywinrm[kerberos]
cd kiwi.cloud.web/cloud.data.home/ansible.workspace/testcomplete/

#tc.vars.json is the variable file contains all global variables
#tcgroup is an extra variable has higher priority than the ones in tc.vars.json file
ansible-playbook -i tc.inventory UpdateTC.yml  --extra-var "tcgroup=tc8" -e '@tc.vars.json' -v
```
