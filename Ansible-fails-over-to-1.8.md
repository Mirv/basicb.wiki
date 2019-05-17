`mirvdesign@mirvdesign-PC MINGW64 /c/Sites/sessionizer/vagrant (ansibleSetup)`
`$ vagrant up`
`Bringing machine 'default' up with 'virtualbox' provider...`
`==> default: Checking if box 'ubuntu/trusty64' version '20190429.0.0' is up to date...`
`==> default: A newer version of the box 'ubuntu/trusty64' for provider 'virtualbox' is`
`==> default: available! You currently have version '20190429.0.0'. The latest is version`
`==> default: '20190429.0.1'. Run `vagrant box update` to update.`
`==> default: Clearing any previously set forwarded ports...`
`==> default: Clearing any previously set network interfaces...`
`==> default: Preparing network interfaces based on configuration...`
    `default: Adapter 1: nat`
    `default: Adapter 2: hostonly`
`==> default: Forwarding ports...`
    `default: 22 (guest) => 2222 (host) (adapter 1)`
`==> default: Running 'pre-boot' VM customizations...`
`==> default: Booting VM...`
`==> default: Waiting for machine to boot. This may take a few minutes...`
    `default: SSH address: 127.0.0.1:2222`
    `default: SSH username: vagrant`
    `default: SSH auth method: private key`
    `default: Warning: Connection aborted. Retrying...`
`==> default: Machine booted and ready!`
`==> default: Checking for guest additions in VM...`
    `default: The guest additions on this VM do not match the installed version of`
    `default: VirtualBox! In most cases this is fine, but in rare cases it can`
    `default: prevent things such as shared folders from working properly. If you see`
    `default: shared folder errors, please make sure the guest additions within the`
    `default: virtual machine match the version of VirtualBox you have installed on`
    `default: your host and reload your VM.`
    `default:`
    `default: Guest Additions Version: 4.3.40`
    `default: VirtualBox Version: 6.0`
`==> default: Configuring and enabling network interfaces...`
`==> default: Mounting shared folders...`
    `default: /vagrant => C:/Sites/sessionizer/vagrant`
    `default: /srv/sessionizer => C:/Sites/sessionizer/src`
`==> default: Machine already provisioned. Run `vagrant provision` or use the `--provision``
`==> default: flag to force provisioning. Provisioners marked to run always will still run.`

`mirvdesign@mirvdesign-PC MINGW64 /c/Sites/sessionizer/vagrant (ansibleSetup)`
`$ vagrant up --provision`
`Bringing machine 'default' up with 'virtualbox' provider...`
`==> default: Checking if box 'ubuntu/trusty64' version '20190429.0.0' is up to date...`
`==> default: Running provisioner: ansible...`
`Windows is not officially supported for the Ansible Control Machine.`
`Please check https://docs.ansible.com/intro_installation.html#control-machine-requirements`

`Vagrant gathered an unknown Ansible version:`


`and falls back on the compatibility mode '1.8'.`

`Alternatively, the compatibility mode can be specified in your Vagrantfile:`
`https://www.vagrantup.com/docs/provisioning/ansible_common.html#compatibility_mode`

    `default: Running ansible-playbook...`
`PYTHONUNBUFFERED=1 ANSIBLE_FORCE_COLOR=true ANSIBLE_HOST_KEY_CHECKING=false ANSIBLE_SSH_ARGS='-o UserKnownHostsFile=/dev/null -o IdentitiesOnly=yes -o ForwardAgent=yes -o ControlMaster=auto -o ControlPersist=60s' ansible-playbook --connection=ssh --timeout=30 --limit="default" --inventory-file=C:/Sites/sessionizer/vagrant/.vagrant/provisioners/ansible/inventory -vvvv ansible/development.yml`
`The Ansible software could not be found! Please verify`
`that Ansible is correctly installed on your host system.`

`If you haven't installed Ansible yet, please install Ansible`
`on your host system. Vagrant can't do this for you in a safe and`
`automated way.`
`Please check https://docs.ansible.com for more information.`