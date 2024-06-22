# Web Application and Database Redundancy

## DB01-3 Setup

### User/Hostname Setup

#### DB01
```
sudo adduser ethan
sudo usermod -aG sudo ethan
sudo hostnamectl set-hostname "db01-ethan"
```

#### DB02
```
sudo adduser ethan
sudo usermod -aG sudo ethan
sudo hostnamectl set-hostname "db02-ethan"
```

#### DB03
```
sudo adduser ethan
sudo usermod -aG sudo ethan
sudo hostnamectl set-hostname "db03-ethan"
```

### Network Setup
```
sudo nano /etc/netplan/00-installer-config.yaml
```
#### DB01
```
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens160:
      addresses:
        - 10.0.5.201/24
      routes:
        - to: default
          via: 10.0.5.1
      nameservers:
          addresses: [10.0.5.1]
  version: 2

```

#### DB02
```
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens160:
      addresses:
        - 10.0.5.202/24
      routes:
        - to: default
          via: 10.0.5.1
      nameservers:
          addresses: [10.0.5.1]
  version: 2

```

#### DB03
```
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens160:
      addresses:
        - 10.0.5.203/24
      routes:
        - to: default
          via: 10.0.5.1
      nameservers:
          addresses: [10.0.5.1]
  version: 2

```

### Setting Up MariaDB
#### DB01

Install MiriaDB:
```
sudo apt update -y
sudo apt install mariadb-server -y
```

Delete the contents of 50-server.cnf and replace it with this:
```
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

```                       
[mysqld]
binlog_format=row
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

[galera]
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so
wsrep_cluster_name='ethan db cluster'
wsrep_cluster_address='gcomm://10.0.5.201,10.0.5.202,10.0.5.203'
wsrep_node_address='10.0.5.201' # Change according to the node
wsrep_node_name='db01' # Change according to the node
wsrep_sst_method=rsync
binlog_format=row
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2

```

After that start your new cluster on db01
```
sudo galera_new_cluster
```

Double check that its running
```
sudo systemctl status mariadb.service
```

Check your cluster current cluster size with
```
sudo mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```

If correct it should look like this (It will start at 1 and once all are connected it will be at 3):
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/9931f7a6-c0fb-420a-965e-e4ed50b215dd)

#### DB02 + 03

Only a few things change

Install MiriaDB:
```
sudo apt update -y
sudo apt install mariadb-server -y
```

Delete the contents of 50-server.cnf and replace it with this:
```
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

DB02

```                       
[mysqld]
binlog_format=row
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

[galera]
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so
wsrep_cluster_name='ethan db cluster'
wsrep_cluster_address='gcomm://10.0.5.201,10.0.5.202,10.0.5.203'
wsrep_node_address='10.0.5.202' # Change according to the node
wsrep_node_name='db02' # Change according to the node
wsrep_sst_method=rsync
binlog_format=row
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2

```

DB03

```                       
[mysqld]
binlog_format=row
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

[galera]
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so
wsrep_cluster_name='ethan db cluster'
wsrep_cluster_address='gcomm://10.0.5.201,10.0.5.202,10.0.5.203'
wsrep_node_address='10.0.5.203' # Change according to the node
wsrep_node_name='db03' # Change according to the node
wsrep_sst_method=rsync
binlog_format=row
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2

```

After that start MariaDB on your nodes so they join the cluster
```
sudo systemctl start mariadb.service
```

Double check that its running
```
sudo systemctl status mariadb.service
```

Check your cluster current cluster size with
```
sudo mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```
### Trouble Shooting MariaDB

If you run `ls -l /etc/mysql/debian-start` and there is no file OR if you get this error try the following
```
Job for mariadb.service failed because the control process exited with error code.
See "systemctl status mariadb.service" and "journalctl -xeu mariadb.service" for details.
```

(Before you check for the file see if `safe_to_bootstrap: 1` is 1 if its 0 change it to 1 and try again)
```
sudo nano /var/lib/mysql/grastate.dat
```

Create the Script File:
```
sudo touch /etc/mysql/debian-start
```

Make it Executable:
```
sudo chmod +x /etc/mysql/debian-start
```

Open the file in a text editor:
```
sudo nano /etc/mysql/debian-start
```

You can add basic shebang line to it:
```
#!/bin/bash
echo "Debian start script placeholder."
```

Restart MariaDB:
```
sudo systemctl restart mariadb.service
```

Double check the status:
```
sudo systemctl status mariadb.service
```

## Adding DB01 - 3 to HAProxy

All you need to do is on HA01 add this to `sudo nano /etc/haproxy/haproxy.cfg`
```
frontend DB
    bind *:3306
    mode tcp
    default_backend dbpool
backend dbpool
    balance roundrobin
    mode tcp
    server db01 10.0.5.201:3306 check
    server db02 10.0.5.202:3306 check
    server db03 10.0.5.203:3306 check
```
Then restart HAProxy
```
sudo systemctl restart haproxy
sudo systemctl status haproxy
```

### Load Balancing Data Bases on HA1&2

In `/etc/haproxy/haproxy.conf/` these changes were made

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/ca409def-7e12-40be-96f8-abfa60b861f1)

After, restart HAProxy
```
sudo systemctl restart haproxy
sudo systemctl status haproxy
```

## Database

After logging in to MariaDB on u1 `sudo mysql -u root -p` you will then create the database

```
CREATE DATABASE trees;
USE trees;
CREATE TABLE trees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    type VARCHAR(50) NOT NULL,
    consumables VARCHAR(100) NOT NULL,
    height INT NOT NULL,
    description TEXT
);
INSERT INTO trees (id, name, type, consumables, height, description) VALUES
(3, 'Sugar Maple', 'Deciduous', 'Sap for syrup', 82, 'Known for its vibrant fall colors and syrup production.'),
(6, 'White Pine', 'Conifer', 'Cones with seeds', 150, 'Tall evergreen, often used in landscaping and for timber.'),
(9, 'Red Oak', 'Deciduous', 'Acorns', 75, 'Valuable for its strong wood and aesthetic appearance.'),
(12, 'Black Cherry', 'Deciduous', 'Cherries', 50, 'Produces edible cherries and valuable dark-colored wood.');
```

## Changes to WEB01&2

In the /var/www/html/index.html file I changed to this:

```
<!DOCTYPE html>
<html>
<head>
    <title>Ethan's Trees In Vermont</title>
</head>
<body>
    <h1>Tree Information</h1>
    <form action="trees.php" method="post">
        Which tree do you want to know about? (Options: Sugar Maple, White$
        Tree name:
        <select name="name">
            <option value="Sugar Maple">Sugar Maple</option>
            <option value="White Pine">White Pine</option>
            <option value="Red Oak">Red Oak</option>
            <option value="Black Cherry">Black Cherry</option>
        </select><br>
        <input type="submit" value="Submit">
    </form>
</body>
</html>
```

Then I also made a php file called trees.php

```
<?php
// Database connection info
$servername = "10.0.5.201";
$username = "ethan-adm";
$password = "(Tigerlilly12)";
$dbname = "trees"; // Replace with your database name

// Get name from HTML form via POST method
$name = $_POST['name'];

// Connect to the database
$connect = new mysqli($servername, $username, $password, $dbname);
if ($connect->connect_error) {
    die("Connection failed: " . $connect->connect_error);
}

// SQL query to fetch details about a specific tree by its name using prepared statements
$query = $connect->prepare("SELECT * FROM trees WHERE name = ?");
$query->bind_param("s", $name);
$query->execute();
$output = $query->get_result();

// Check if there are any results and display them
if ($output->num_rows > 0) {
    while ($row = $output->fetch_assoc()) {
        echo "Name: " . htmlspecialchars($row["name"]) . "<br>";
        echo "Type: " . htmlspecialchars($row["type"]) . "<br>";
        echo "Consumables: " . htmlspecialchars($row["consumables"]) . "<br>";
        echo "Height: " . htmlspecialchars($row["height"]) . "<br>";
        echo "Description: " . htmlspecialchars($row["description"]) . "<br><br>";
    }
} else {
    echo "No results found";
}

$query->close();
$connect->close();
?>
```

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/1203bd07-b675-4404-8319-9b834ac84274)
