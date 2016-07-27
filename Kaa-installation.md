# Kaa installation

Below I've listed steps for installing Kaa on Ubuntu 14.04 with MariaDB and Cassandra. Other installation guides can be found at [Installation guide](http://docs.kaaproject.org/display/KAA/Installation+guide) on Kaa's documentation. The guide below is also basically the same guide as the official installation guide on Kaa's documentation, so you may follow that instead.

#### 1. Common utils

Installing Kaa requires wget, ca-certificates and curl. It's highly likely that these are already installed on your system. but please make sure that this is the case.

```
sudo apt-get install wget ca-certificates curl
```

#### 2. Oracle JDK 8

Kaa requires Java to work correctly. These command add needed apt repository, updates package list and then installs Oracle JDK using the package added with the first command.

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

#### 3. MariaDB

MariaDB is used to store Kaa's own data, such as user information and different schemas.

Install python-software-properties. These are needed during MariaDB installation.
```
sudo apt-get install python-software-properties
```

Add key files for MariaDB repository.
```
sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xcbcb082a1bb943db
```

Add MariaDB repository, update package list and install MariaDB with Galera cluster. Galera cluster makes it possible to create a synchronous multi-master MariaDB cluster.
```
sudo add-apt-repository 'deb http://mirror.jmu.edu/pub/mariadb/repo/5.5/ubuntu trusty main'
sudo apt-get update
sudo apt-get install mariadb-galera-server galera
```

Install rsync. It's highly likely that this is already installed on your system.
```
sudo apt-get install rsync
```

Check that MariaDB service is running. Port 3306 is the default port for MariaDB.
```
sudo netstat -ntlp | grep 3306
```

After confirming that MariaDB service is running, log in to mysql-server and create a user and a database for Kaa.

```
mysql -u root -p
CREATE USER 'sqladmin'@'localhost' IDENTIFIED BY 'admin';
GRANT ALL PRIVILEGES ON *.* TO 'sqladmin'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
CREATE DATABASE kaa;
```
If you want to configure MariaDB in cluster mode, please read the [MariaDB cluster installation](http://docs.kaaproject.org/display/KAA/MariaDB+cluster+installation) on Kaa's documentation.

#### 4. Zookeeper

Zookeeper is used for coordination of server components. It basically tells the different components how to communicate with each other.

Install Zookeeper and check that it's running. Port 2181 is the default port for Zookeeper.
```
sudo apt-get install zookeeperd
netstat -ntlp | grep 2181
```

#### 5. Cassandra

Cassandra is used for storing data from any application that you end up developing with Kaa. Storing data from application isn't needed, but it's highly recommended.

Add the DataStax Community repository, install Cassandra and check that the service is running.
```
echo "deb http://www.apache.org/dist/cassandra/debian 35x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
curl -L http://debian.datastax.com/debian/repo_key | sudo apt-key add -
sudo apt-get update
sudo apt-get install cassandra=3.5
sudo service cassandra status
```

If Cassandra is not running, you get this error message: ** could not access pidfile for Cassandra**. First, we check that a certain line in Cassandra's init file has a correct value.
```
sudo nano +60 /etc/init.d/cassandra
```

Edit the line to **CMD_PATT="cassandra"**. If the line is already like that, you don't need to make any changes. Save the file and exit nano. Next we need to restart the whole system and check Cassandra status again.
```
sudo reboot
sudo service cassandra status
```

The output should now read **Cassandra is running**. If you get the same error message again, you can try to remove Cassandra's default dataset and start the service again. We will try to stop Cassandra before deleting the set, just in case.
```
sudo service cassandra stop
sudo rm -rf /var/lib/cassandra/data/system/*
sudo service cassandra start
sudo service cassandra status
```
If that didn't work either you can try to fix the dataset permissions manually.
```
sudo chmod 750 /var/run/cassandra
```

If you still have problems, I recommend you to check [Cassandra troubleshooting](https://docs.datastax.com/en/landing_page/doc/landing_page/troubleshooting/cassandra/cassandraTrblTOC.html) on DataStax documentation for more help.

Install Java Natice Access, which is used for production isntallations and can improve Cassandra's memory usage.
```
sudo apt-get install libjna-java
```

Now you should be able to log in to Cassandra cql shell.
```
cqlsh
```

#### 6. Kaa server components

Next we will install Kaa server components. You can do this either with a pre-built package or build your own package from the [source](https://github.com/kaaproject/kaa) code. Below we will use the pre-built package.

Download the latest Debian package from [Kaa download page](http://www.kaaproject.org/download-kaa/). You can also use wget to get the package using terminal, please check the latest package from [Kaa releases](https://github.com/kaaproject/kaa/releases) on GitHub if you prefer this method. Unpack the package after downloading and install the Kaa node service.
```
wget https://github.com/kaaproject/kaa/releases/download/v0.9.0/kaa-deb-0.9.0.tar.gz
tar -xvf kaa-deb-*.tar.gz
cd kaa-deb-*
sudo dpkg -i kaa-node.deb
```
#### 7. SQL configuration

Check that MariaDB login credentials are correct.
```
cat /etc/kaa-node/conf/admin-dao.properties | grep jdbc_username
jdbc_username=sqladmin
cat /etc/kaa-node/conf/admin-dao.properties | grep jdbc_password
jdbc_password=admin
cat /etc/kaa-node/conf/sql-dao.properties | grep jdbc_username
jdbc_username=sqladmin
cat /etc/kaa-node/conf/sql-dao.properties | grep jdbc_password
jdbc_password=admin
```

If there's a mismatch, edit the values in these files.
```
sudo nano /etc/kaa-node/conf/admin-dao.properties
sudo nano /etc/kaa-node/conf/sql-dao.properties
```

#### 8. NoSQL configuration

Check that a NoSQL database name matches your choice.
```
cat /etc/kaa-node/conf/nosql-dao.properties | grep nosql_db_provider_name
nosql_db_provider_name=mongodb
```

In case you are going to use Cassandra, execute the following commands.
```
sudo cqlsh -f /etc/kaa-node/conf/cassandra.cql
sudo nano /etc/kaa-node/conf/nosql-dao.properties
nosql_db_provider_name=cassandra
```

#### 9. Network interface configuration

This step will configure a public interface for Operations and Bootstrap servers. It is important to specify the hostname or an IP address that is visible for devices in your network. This will allow various devices to communicate with the server components.
```
sudo nano /etc/kaa-node/conf/kaa-node.properties
transport_public_interface=localhost=YOUR_PUBLIC_INTERFACE
```

#### 10. Firewall configuration

Open TCP ports for Admin UI (8080), Bootstrap server (9888, 9889), Operations server (9997, 9999).
```
sudo iptables -I INPUT -p tcp -m tcp --dport 22 -j ACCEPT
sudo iptables -I INPUT -p tcp -m tcp --dport 8080 -j ACCEPT
sudo iptables -I INPUT -p tcp -m tcp --dport 9888 -j ACCEPT
sudo iptables -I INPUT -p tcp -m tcp --dport 9889 -j ACCEPT
sudo iptables -I INPUT -p tcp -m tcp --dport 9997 -j ACCEPT
sudo iptables -I INPUT -p tcp -m tcp --dport 9999 -j ACCEPT
sudo apt-get install iptables-persistent
sudo service iptables-persistent start
sudo service iptables-persistent save
```

#### 11. Startup steps

```
sudo service kaa-node start
```
You should now be able to access Kaa admin UI on your browser at [http://your-ip:8080/kaaAdmin](http://your-ip:8080/kaaAdmin).

Next I suggest you to read on guide on [using Kaa](https://github.com/IoTitude/IOTCity/wiki/Using-Kaa). I go through different things you should know about users, applications and components in Kaa.