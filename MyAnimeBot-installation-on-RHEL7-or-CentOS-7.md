## Prerequisites 

First of all, connect to your server as **root** and please make sure that your system is up to date:

```shell
yum update -y
```

Reboot your system if needed.

We can now install the required packages the installation process and for **MyAnimeBot**:

```shell
curl -LsS "https://downloads.mariadb.com/MariaDB/mariadb_repo_setup" | bash
yum groupinstall -y 'Development Tools'
yum install -y git MariaDB-client MariaDB-shared MariaDB-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel gdbm-devel xz-devel systemtap-sdt-devel expat-devel mesa-libGL-devel gmp-devel libX11-devel libappstream-glib libffi-devel python-rpm-macros tcl-devel tk-devel
```

We will also create the service account **mab**:

```shell
adduser mab
```

## Installation & Configuration of MariaDB v10.5

### Installation

This step is optional if you already have a working **MariaDB** instance on another server (version *10.5.x* or upper needed).

To install the **MariaDB** instance, you just need the following package:

```shell
yum install -y MariaDB-server
systemctl enable mariadb
```

We will not start the **MariaDB** instance now.

### Configuration

For **MyAnimeBot**, we will add the following configurations to the **MariaDB** server:

| Configuration | Mandatory | Use |
| ----------- | ----------- | ----------- |
| **event_scheduler**=ON | Yes | Needed for the automatic generation of some tables used by **MyAnimeBot**. |
| **userstat**=ON | No | Used for the monitoring of the database. (*Optional*) |
| **performance_schema**=ON | No | Same usage as **userstat**. (*Optional*) |

If the database server is running on Centos/RHEL 7, then use the following command to add this configuration:

```shell
sed -i '/\[mysqld\]/ a event_scheduler=ON\nuserstat=ON\nperformance_schema=ON' /etc/my.cnf.d/server.cnf
```

If not, please add manually the configuration in your **MariaDB** configuration file, under the category **[mysqld]**.

You can now start the **MariaDB** instance:

```shell
systemctl restart mariadb
```

### Preparation for MyAnimeBot

The last step on the **MariaDB** instance is to create the user and the database used by the application. The following commands will generate the variables for the creation of those elements (please modify the values to your needs):

```shell
export DB_NAME=myanimebot
export DB_USER=myanimebot
export DB_PASSWORD=
```

>🛑 *Please give a value for the variable **DB_PASSWORD** with a securised password that the application will use.*

Then execute this command to create everything that is needed for **MyAnimeBot**:

```shell
mariadb -e "CREATE DATABASE IF NOT EXISTS $DB_NAME; CREATE USER IF NOT EXISTS '$DB_USER'@'%' IDENTIFIED BY '$DB_PASSWORD'; GRANT ALL PRIVILEGES ON $DB_NAME.* TO '$DB_USER'@'%';"
mariadb -e "CREATE USER IF NOT EXISTS '$DB_USER'@'localhost' IDENTIFIED BY '$DB_PASSWORD'; GRANT ALL PRIVILEGES ON $DB_NAME.* TO '$DB_USER'@'localhost'; FLUSH PRIVILEGES;"
```

## Compilation of Python v3.7

For **MyAnimeBot**, we will need the version *3.7.x* of **Python**, this version is not available on the official Red Hat repositories, so we have to compile the needed version from its source.

This is not really a complicated step, but it will take some time.

>ℹ️ *This will not impact the other installations of Python on your server.*

The first step is to download the source from the official website:

```shell
curl https://www.python.org/ftp/python/3.7.9/Python-3.7.9.tar.xz -o /tmp/Python-3.7.9.tar.xz
tar -xvf /tmp/Python-3.7.9.tar.xz -C /opt
cd /opt/Python-3.7.9
```

>ℹ️ *Take note that the latest version of Python during the redaction of this documentation was the version *3.7.9*. Please adapt the procedure if a newer minor version for **Python 3.7** is available.*

We can now compile **Python 3.7** from its source:

```shell
./configure --enable-optimizations
make
make altinstall
echo "export PATH=$PATH:/usr/local/bin" >> /etc/bashrc; source ~/.bashrc
python3.7 --version
```

>⚠️ *It should return "**Python 3.7.9**"*

If everything is OK, we can continue by installing **pip** on our new **Python** installation:

```shell
curl -LsS https://bootstrap.pypa.io/get-pip.py | python3.7
```

You can validate the installation with the following command:

```shell
python3.7 -m pip --version
```

It should return the current version of **pip**.

## Creation of the Discord Token

Connect to the **Discord Developers** interface with your **Discord** account:
- https://discordapp.com/developers/applications/me

Click on "*New Application*", then name it with the name you want and choose the team "*Personal"*, and finally click on "*Create*".

You can give it the picture you want.

The "*Copy*" button below "*Client ID*" will gives you the **ID** of your bot, keep it somewhere safe, we will need it later.

Please now go into the menu "*Bot*", and click on "*Add bot*" and then "*Yes, do it!*".

The "*Copy*" button will give you the token of your bot, keep this one somewhere safe as well we will use it soon as well.

You can now invite your bot on your **Discord** servers by using this URL:

```xml
https://discordapp.com/oauth2/authorize?scope=bot&permissions=523328&client_id=<YOUR_BOT_ID>
```
>⚠️ *Please replace **<YOUR_BOT_ID>** with the bot ID that you got sooner in this documentation (not the token).*

## Installation of MyAnimeBot

### Installation 

Download the **MyAnimeBot**'s files from **Github**:

```shell
git clone https://github.com/Penta/MyAnimeBot.git /opt/MyAnimeBot
chown mab: -R /opt/MyAnimeBot
```

We will now use the **mab** user to perform the nexts actions:

```shell
su - mab
cd /opt/MyAnimeBot
```

Then, we need to install the **pip** modules needed for **MyAnimeBot**:

```shell
python3.7 -m pip install -r requirements.txt
```

>ℹ️ *Optionally, you can also install the requirements for the development environment:*
>
> ```python3.7 -m pip install -r tests/requirements.txt```

To simplify the next actions, we will generate some variables that will be used later (please modify the values to your needs):

```shell
export DB_HOST=localhost
export DB_NAME=myanimebot
export DB_USER=myanimebot
export DB_PASSWORD=
export DISCORD_TOKEN=
```

>🛑 *Please give a value for the variable **DB_PASSWORD** with the password that you gave during the creation of the DB user in a previous step.
Also please give a value for the variable **DISCORD_TOKEN** with the Discord token that you kept safely in a previous step as well.*

The following command will generate the configuration file for **MyAnimeBot**:

```shell
envsubst < myanimebot.example.conf > myanimebot.conf
```

And this one will generate the architecture of the database for the application:

```shell
mariadb -h$DB_HOST -u$DB_USER -p$DB_PASSWORD --protocol=tcp $DB_NAME < extra/myanimebot-init.sql
```

### Tests

Now everything should be ready for **MyAnimeBot**, you can start it manually to check that everything is working as expected:

```shell
python3.7 myanimebot.py
```

>ℹ️ *The bot should start without any error.*

### MyAnimeBot as a daemon

If you want, **MyAnimeBot** can be configured to run in the background, to do that you have to copy the **systemd**'s service file to the correct directory as **root**:

```shell
exit
cp /opt/MyAnimeBot/extra/myanimebot.service /etc/systemd/system/myanimebot.service
systemctl daemon-reload
```

You can now stop and/or start the **MyAnimeBot** daemon like that:

```shell
systemctl stop myanimebot
systemctl start myanimebot
```

If you want to start **MyAnimeBot** at the boot of your machine:

```shell
systemctl enable myanimebot
```

Also, you can type the following command to create an *alias* command to display the logs in realtime with the user you want:

```shell
echo "alias myanimebot='tail -f -n 200 /opt/MyAnimeBot/myanimebot.log'" >> ~/.bashrc; source ~/.bashrc
```

To access the logs, you can now simply type the command:

```shell
myanimebot
```