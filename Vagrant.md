# Vagrant + CTFd

This is a guide on how to run CTFd using the provided `Vagrantfile`.

1. [Quick Start](#quick-start)
2. [Background and Dependencies](#background-and-dependencies)
3. [Workflows](#workflows)
4. [Troubleshooting](#troubleshooting)

## Quick Start

```
git clone https://github.com/CTFd/CTFd.git
vagrant up
```

Visit <http://localhost:8000> where CTFd will be running. See the [Getting started][gs] page for more information. If you recieve an error when visiting the site please see the [troubleshooting](#troubleshooting) section.

[gs]:https://github.com/CTFd/CTFd/wiki/Getting-Started


## Background and Dependencies

[Vagrant][] is a tool that "makes development environments easy" by simplifying and standardizing the creation and configuration of virtual machines. With Vagrant all the dependencies for CTFd will be automatically installed inside a virutal machine so you can develop on the platform without installing anything else on your system. For more information on how this project uses Vagrant please see the [behind the scenes](#behind-the-scenes) section.

In order to use Vagrant you need to install it and a virtualization platform such as VirtualBox.
- [Installation instructions for Vagrant][vi]
- [Installation instructions for VirtualBox][vb]

[Vagrant]:https://www.vagrantup.com/
[vi]:https://www.vagrantup.com/docs/installation/
[vb]:https://www.virtualbox.org/manual/ch02.html

## Workflows

### Default configuration
- default user : `vagrant`, default password: `vagrant`
- source code (from your host) machine is synchronized into the VM in the `/vagrant` directory.
- CTFd python depenencies are installed into a [virtualenv][vnev] managed by [virtualenvwrapper][vw] named `ctfd`.
- [Docker][] is installed so you can develop with [container][].
- On boot the VM starts a [tmux][] session named `ctfd` running CTFd with gunicorn as described [here][serve].
- Ports `4000` and `8000` are forwarded from the VM to the host machine.

[venv]:https://virtualenv.pypa.io/en/stable/
[vw]:https://virtualenvwrapper.readthedocs.io/en/latest/
[docker]:https://www.docker.com/
[container]:https://github.com/CTFd/CTFd/wiki/Deployment#docker
[serve]:https://github.com/CTFd/CTFd/wiki/Deployment#gunicorn

### SSH to the VM

`vagrant ssh`

### Run docker on VM

```
vagrant ssh
cd /vagrant
docker-compose up
```

When switching between the gunicorn server or development server and the docker method, make sure to clear your browser state, otherwise it may result in database errors and `500` error codes.

### Run tests
```
vagrant ssh
cd /vagrant
workon ctfd
nosetests
```

### 

## Troubleshooting

The site fails to load after `vagrant up`:

1. Try reloading the vm with `vagrant reload`. This will reboot the vm a attempt to restart the gunicorn server.
2. Try manually starting the CTFd service.
	```vagrant ssh
	cd /vagrant
	workon ctfd
	python serve.py
	```
There are errors durring `vagrant up` (this may happen due to an intermitent network error that results in a failure to download and install a dependency).
1. Try rebooting the VM and re-running the installation steps.
	- `vagrant reload --provision`
2. Try recreating the VM.
	```vagrant destroy
	vagrant up
	```
