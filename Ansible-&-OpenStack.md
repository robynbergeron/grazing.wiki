# Ansible & OpenStack

[OpenStack](https://openstack.org) makes clouds. 
[Ansible](https://ansible.com) helps lots of people with deploying, managing, and consuming OpenStack clouds.

## Ansible in the OpenStack Project
A number of projects in the OpenStack "big tent" use Ansible for various purposes. 

### openstack-ansible
Project for deploying a OpenStack cloud with Ansible playbooks and roles.
* [openstack-ansible documentation](http://docs.openstack.org/developer/openstack-ansible/): Documentation, including installation information
* [openstack-ansible launchpad](https://launchpad.net/openstack-ansible): general project organizational information, including info about meetings, bug filing, future plans, etc.
* [openstack-ansible project source code](http://git.openstack.org/cgit/openstack/openstack-ansible)
* [openstack-ansible on GitHub](https://github.com/openstack/openstack-ansible): mirrors openstack git repo

### Kolla
Kolla provides production-ready containers and deployment tools (Ansible) for operating OpenStack clouds. (Basically: Ansible playbooks to deploy OpenStack via Docker containers.)
* [Kolla documentation](http://docs.openstack.org/developer/kolla/): Documentation, including installation information
* [Kolla launchpad](https://launchpad.net/kolla): general project organizational information, including info about meetings, bug filing, future plans, etc.
* [Kolla wiki](https://wiki.openstack.org/wiki/Kolla): other various information about Kolla (contributors, resources, etc.)
* [Kolla project source code](http://git.openstack.org/cgit/openstack/kolla)
* [Kolla on github](https://github.com/openstack/kolla): mirrors openstack git repo

### Openstack Infrastructure
The OpenStack infrastructure team uses Ansible heavily to operate the infrastructure used by the OpenStack community for managing and integrating code contributions.
* [Ansible playbooks used by the infrastructure team](https://github.com/openstack-infra/infra-ansible)
* Lots of other things I'm probably missing here. Lots.

### Shade
Shade is a simple client library for making stuff happen in OpenStack clouds. Used / written by the OpenStack infra team to make life easier -- and is also the engine that makes OpenStack modules in Ansible work awesomely.
* [Shade Documentation](http://docs.openstack.org/infra/shade/): documentation for shade, including installation and usage
* [Shade project source code](http://git.openstack.org/cgit/openstack-infra/shade)
* [Shade on github](https://github.com/openstack-infra/shade)
* [Shade on pypi](https://pypi.python.org/pypi/shade): because it's python. :snake:

## OpenStack in Ansible

### Modules
Ansible contains a number of modules for operating OpenStack clouds (based upon Shade), which are largely maintained by the OpenStack community infrastructure team.
* [Ansible OpenStack module documentation](http://docs.ansible.com/ansible/list_of_cloud_modules.html#openstack)
* OpenStack modules in [ansible-modules-core](https://github.com/ansible/ansible-modules-core/tree/devel/cloud/openstack). Note: modules with filenames preceded by an underscore are deprecated.
* OpenStack modules in [ansible-modules-extras](https://github.com/ansible/ansible-modules-extras/tree/devel/cloud/openstack). Note: modules with filenames preceded by an underscore are deprecated.

### Additional info
* 2015/10/26:[OpenStack modules in Ansible 2.0, blog post](http://blog.oddbit.com/2015/10/26/ansible-20-new-openstack-modules/)

## But wait, there's more



