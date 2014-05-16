# What is Vagrant?

It's a way to create and manage virtual machine configuration so you can very quickly spin up a development environment and get working. [Vagrant](http://www.vagrantup.com/) says: Create and configure lightweight, reproducible, and portable development environments.

# How to use it

Download and install both [VirtualBox](http://www.virtualbox.org/) and [Vagrant](http://www.vagrantup.com/)

Create a directory:
```
$ mkdir vagrant
$ cd vagrant
```

Clone Anemometer:
```
$ git clone git@github.com:box/Anemometer.git anemometer
```

Symlink the files vagrant needs:
```
$ ln -s  anemometer/vagrant/Vagrantfile Vagrantfile
$ ln -s anemometer/vagrant/bootstrap.sh bootstrap.sh
```

Create the virtual machine:
```
$ vagrant up
```

Open anemometer in a browser!
````
http://localhost:8844/anemometer
```

# What's next?

Now you have a virtual machine with:
* Percona-mysql-56, Percona Toolkit and PHP installed. 
* The Anemometer collection script running on root cron every 5 minutes
* A webserver running on localhost:8844

You can open the code in `vagrant/anemometer/anemometer` on your _local_ server with which ever GUI IDE you choose and make changes.  Since the `vagrant/anemometer` directory is shared between the newly created virtual machine and your local server you can easily work on those files.
