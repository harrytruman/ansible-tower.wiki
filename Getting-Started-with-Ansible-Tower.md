# Installing From Scratch

1. Download Tower
>   * Tower Downloads: https://releases.ansible.com/ansible-tower/setup-bundle/
>   * Latest: https://releases.ansible.com/ansible-tower/setup-bundle/ansible-tower-setup-bundle-latest.tar.gz

2. SSH and login to your new RHEL system. Register RHEL, attach a valid subscription, refresh the YUM cache, and then install Ansible and Git:

```
subscription-manager register --username={{ rhn_username }} --password={{ rhn_password }} --name="rhel8"
subscription-manager attach
subscription-manager repos --enable ansible-2.9-for-rhel-8-x86_64-rpms
subscription-manager refresh

yum -v clean expire-cache metadata
yum clean all
yum repolist
yum install git ansible -y
```

3. Download the Tower offline bundled installer, edit the inventory file, and run:

```
https://releases.ansible.com/ansible-tower/setup-bundle/ansible-tower-setup-bundle-latest.tar.gz
cd ansible-tower-setup...
vi inventory
./setup.sh
```

OR

With Ansible installed, you're ready to automate everything! I use my repo to finish prepping RHEL 7/8 OS.
>   * https://github.com/harrytruman/ansible-tower

Download the repo, edit your inventory file, and run the playbook:
```
git clone git@github.com:harrytruman/ansible-tower.git
cd ansible-tower
ansible-playbook tower-setup.yml
```

When the role finishes running Tower will be configured with:
* And Organization, Team, and Users
* A Project, Inventory, and Credential
* A job to automatically perform fact collection

--------------

Or if you're *really* starting from scratch...

* Choose your flavor of virtualization. I use VirtualBox:
> https://www.virtualbox.org/wiki/Downloads
* Download a RHEL install DVD, and provision a VirtualBox RHEL8 VM configured with only base packages. NO GUI!
> RHEL8.4 (latest): https://access.redhat.com/downloads/content/479/ver=/rhel---8/8.4/x86_64/product-software