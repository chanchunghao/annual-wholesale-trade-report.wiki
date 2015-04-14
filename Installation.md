# Installation
Only tested on Ubuntu.
## Prerequisite
1. [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
2. [Vagrant](http://www.vagrantup.com/downloads.html)

## Install Vagrant plugins:
```
vagrant plugin install vagrant-vbguest
vagrant plugin install vagrant-librarian-chef-nochef
```
## Clone or download this repo
```
git clone https://github.com/chanchunghao/annual-wholesale-trade-report
```
or
```
wget https://github.com/chanchunghao/annual-wholesale-trade-report/archive/master.zip
```
## Start Vagrant box
```
vagrant up
```
and wait until the box booted successfully!
## Install require gems
```
bin/bundle install
rbenv rehash
```
## Setup database
```
rake db:create
rake db:migrate
```
## Start web server (Puma)
```
rails server -b 0.0.0.0
```