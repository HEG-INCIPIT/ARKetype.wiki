# Installation
**Tested on Ubuntu / Debian only**

**This was tested for the version as of June 23th,2021**

## CLI Packages
1. Install PHP, Apache, Mysql, PHPMyAdmin and make sure everything works.
   > You may need to install and enable rewrite, proxy and proxy_http if they aren't there from the beginning! (a2enmod name)

1. Install the following package via apt
   > build-essential llvm make python2-dev python-openssl python-setuptools bash curl wget git xz-utils libbz2-dev libc6-dev libdb-dev libedit-dev libffi-dev libgdbm-dev liblzma-dev libmariadbclient-dev libncurses5-dev libncursesw5-dev libreadline-dev libsqlite3-dev libssl-dev libz-dev tk-dev zlib1g zlib1g-dev

1. Install PyEnv by running the following:
   > curl https://pyenv.run | bash
   > 
   If requested, add the lines to your .bashrc file

1. Use the following command next to install the proper python version
   > bash -c 'pyver=2.7.17;venv=ezid_${pyver};export CONFIGURE_OPTS=--enable-shared;export CFLAGS=-O2;pyenv install ${pyver};pyenv virtualenv ${pyver} ${venv};pyenv global ${venv};pip install --upgrade pip'

## Folder and cloning
   1. Wherever you want, use `mkdir -p ezid/{logs,backup,download/public}` to setup the default folders required by the app

   1. Inside the **logs** folder, create an empty transaction.log file

   1. Inside the **ezid** folder, clone the repo with this 
      > `git clone -b heg git@github.com:HEG-INCIPIT/Incipit.git incipit` 

      (use the https if you want)

   1. Inside the **incipit** folder, clone the info pages with 
      > `git clone -b heg git@github.com:HEG-INCIPIT/ezid-info-pages.git templates/info`

## Setting Up