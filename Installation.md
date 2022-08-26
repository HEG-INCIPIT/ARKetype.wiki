# Installation
**Tested on Ubuntu / Debian only**

**This was tested for the version as of June 23th,2021 ([#879e5f1](https://github.com/HEG-INCIPIT/ARKetype/commit/879e5f1e827dca1f36c6926169eb98c782337fa4))**

## CLI Packages
1. Install PHP, Apache, Mysql, PHPMyAdmin and make sure everything works.
   Make sure the rewrite, proxy and proxy_http modules are enabled

   If it isn't the case, enable them with the following commands

   ```bash
      sudo a2enmod rewrite
      sudo a2enmod proxy
   ```
1. Install the following dependencies
   > sudo apt install build-essential llvm make python2-dev python-openssl python-setuptools bash curl wget git xz-utils libbz2-dev libc6-dev libdb-dev libedit-dev libffi-dev libgdbm-dev liblzma-dev libmysqlclient-dev libmariadbclient-dev libncurses5-dev libncursesw5-dev libreadline-dev libsqlite3-dev libssl-dev libz-dev tk-dev zlib1g zlib1g-dev

   Some packages might get deprecated at any given time, make sure to search for an alternative in this case.
1. Install PyEnv by running the following:
   > curl https://pyenv.run | bash

   If requested, add the output lines to your .bashrc or .profile file
1. Use the following command next to install the proper python version
   > bash -c 'pyver=2.7.17;venv=ezid_\$\{pyver\};export CONFIGURE_OPTS=--enable-shared;export CFLAGS=-O2;pyenv install \$\{pyver\};pyenv virtualenv \${\pyver\} \$\{venv\};pyenv global \$\{venv\};pip install --upgrade pip'

## Folder and cloning
   1. Wherever you want, use `mkdir -p ezid/{logs,backup,download/public}` to setup the default folders required by the app

   1. Inside the **logs** folder, create an empty transaction.log file
   1. Inside the **ezid** folder, clone the repo with this
      > git clone -b heg git@github.com:HEG-INCIPIT/ARKetype.git incipit

      (use the https if you want)
   1. Inside the **incipit** folder, clone the info pages with
      > git clone -b heg git@github.com:HEG-INCIPIT/ezid-info-pages.git templates/info

## Setting Up
1. Copy the following lines to your .bashrc or .profile file
    ```bash
    # EZID PARAMS
    PYTHONPATH="{PATH/TO/CLONED/REPO}:{PATH/TO/CLONED/REPO/impl"; export PYTHONPATH
    export DJANGO_SETTINGS_MODULE='settings.hegenv'
    ```

    If you create a new setting file, change the name of the `DJANGO_SETTINGS_MODULE` value with this: `settings.<new name>`
1. Inside the **settings** folder, create the missing credentials file and fill it with the correct values
1. Create the user and database on phpmyadmin with the values you entered in the credential file
1. Install the python requirements
   > pip install -r requirements.txt

   If it fails, comment the mysql, mysqlclient and MySQL-python packages from the file and install it manually with
   > pip install mysqlclient

   Rerun the previous command afterward
1. You need to close and reopen your terminal or ssh session
1. When relogged, return to the **incipit** folder and use the following commands to install the databases and add to it some dummy contents
   ```bash
   ./manage.py migrate
   ./manage.py migrate --database=search
   ./manage.py loaddata store-init
   ./manage.py loaddata search-init --database=search
   ```
1. Run `django-admin shoulder-merge-master` to add the shoulders from the master file to the system database
1. Run `django-admin diag-create-missing-minters` to create the minters for all shoulders
   If needed, activate all shoulders one by one with `django-admin shoulder-activate <shoulder name>`
1. Run `django-admin runserver` to make sure the website is up.
1. copy, paste, rename and edit the incipit.service.dist form the linux folder into the systemd folder of your system (usually at /etc/systemd/system)
  1. Use `systemctl enable incipit` to make incipit run at startup or use `systemctl start incipit` to manually start it
1. Edit the backup.sh.dist file to correspond with the env and crontab the file.
1. If necessary, import a backup of the mysql and the minters databases
1. Create a vhost for incipit

If everything is good, you should be able to start the service !
