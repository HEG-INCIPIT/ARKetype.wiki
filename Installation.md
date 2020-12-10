# Installation process for Incipit
**Tested on Linux only**
## Preparation
1. Install PHP, Apache, Mysql, PHPMyAdmin and make sure everything works.
   1. You may need to install and enable rewrite, proxy and proxy_http if they aren't there from the beginning! (`a2enmod name`)
3. Install the following package via apt(or other package manager)    ```
    build-essential llvm make python2-dev python-openssl python-setuptools bash curl wget git xz-utils libbz2-dev libc6-dev libdb-dev libedit-dev libffi-dev libgdbm-dev liblzma-dev libmariadbclient-dev libncurses5-dev libncursesw5-dev libreadline-dev libsqlite3-dev libssl-dev libz-dev tk-dev zlib1g zlib1g-dev

1. Install PyEnv by running the following:
    ```bash
    curl https://pyenv.run | bash
    ```
   If requested, add the lines to your bashrc file
1. Use the following command next
```bash 
bash -c '
    pyver=2.7.17
    venv=ezid_${pyver}
    export CONFIGURE_OPTS=--enable-shared
    export CFLAGS=-O2
    pyenv install ${pyver}
    pyenv virtualenv ${pyver} ${venv}
    pyenv global ${venv}
    pip install --upgrade pip
'
```


## Folder and cloning
1. Wherever you want, use this `mkdir -p ezid/{logs,backup,download/public}` to setup the default folders
1. in the folder folder, create an empty transaction.log file
1. Inside the ezid folder, clone the repo with this `git clone -b heg git@github.com:HEG-INCIPIT/Incipit.git incipit` (use the https if you want)
1. Inside the new **incipit** folder, clone the info pages with `git clone -b heg git@github.com:HEG-INCIPIT/ezid-info-pages.git templates/info`

## Setting up
1. Copy the following to the bashrc of the user running the software: 
    ```bash
    # EZID PARAMS
    PYTHONPATH="{PATH/TO/CLONED/REPO}:{PATH/TO/CLONED/REPO/code"; export PYTHONPATH
    export DJANGO_SETTINGS_MODULE='settings.hegenv'
    ```
1. In the settings folder, create the credentials file missing
1. Create the user and database on phpmyadmin with the credentials from the created file
1. Install the python requirements by using `pip install -r requirements.txt` inside the ezid cloned folder
1. Now, use this `pip install mysqlclient` to install mysql for python (need to be done after the command or it won't work!)
1. You need to close and reopen your terminal or ssh session
1. When relogged, return to the incipit folder and use `django-admin migrate` to create the database
   1. If needed, use `django-admin migrate --database=search` as well
1. Import a backup
1. Create a vhost for incipit
1. copy, paste, rename and edit the incipit.service.dist form the linux folder into the systemd folder of your system (usually at /etc/systemd/system) 
  1. Use `systemctl enable incipit` to make incipit run even after a reboot or use `systemctl start incipit` to manually restart it
1. Edit the backup.sh.dist file to correspond with the env and crontab it.

If everything is good, you should be able to start the service !