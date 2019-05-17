## Install order

ruby on rails _into windows file system_

mscode
* in compiler after you setup project space, save the project settings as file
* add extensions for ruby, rails ... this is just the hook, not installer though

virtualbox 

vagrant for virtualbox

cygwin
* curl
 * rvm to handle ruby versions
* bash
* git
* pip
* python
* ansible

_return to ms code_

_verify installed_
* ruby -v, rails -v, bundler -v (gem install bundler it)
* install issue found ...
 * `gem install libv8 -v '{insert version}' -- --with-system-v8` fixes v8 install issues on win7
bundle install 
 * it also seems to require having python installed - which is in `C:\Cygwin64\bin` for me due to cygwin as dl tool
 * gem install sqlite3 too
 * comment out ruby racer

---
 aids & shortcuts

Win7
> Set PATH=%PATH%;(your new path);

pip2 # forget pip
Included C:\curl;C:\Cygwin\bin


need ansible to be in path now for the deploy

Bash needs to be wrapped for env/path so do ' "$PATH" ' without 's

Steps:

gem list bcrypt | cut -d" " -f1 | xargs gem uninstall -aIx

---

Remove:  

/src/test_remove/*

---

Test 

Ansible - touch doesn't works in home (under base setup tasks, command)
Next fake - rake or bash script to install ansible?