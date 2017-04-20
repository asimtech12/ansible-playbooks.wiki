this is basic instructions for git project upload

echo "# ansible-playbooks" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/asimtech12/ansible-playbooks.git
git push -u origin master

-------------------------
incase you added wrong origin, you can remove it by below command
"git remote rm origin"
and add the correct origin again for example
"git remote add origin https://github.com/asimtech12/ansible-playbooks.git"
------------
then run below command it will ask your user name and password
"git push -u origin master"

---------------
Welcome to the ansible-playbooks wiki!
this project is a pet project where we have created few VMs using vagrant and we are checking the password less connection between all the VMs

------------------------
for setting password less connection between the VMs, follow below instructions
Asim@local-host$ ssh-keygen
<< just press enter in case it asks for more information >>
this will create a public and private key for the master, you can copy the public key for different nodes using below command

ssh-copy-id -i ~/.ssh/id_rsa.pub "remote-hostIP"

reference link
http://www.thegeekstuff.com/2008/11/3-steps-to-perform-ssh-login-without-password-using-ssh-keygen-ssh-copy-id
--------------------------