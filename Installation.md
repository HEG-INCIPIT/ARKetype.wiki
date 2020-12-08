# Installation process for Incipit
**Tested on Linux only**

1. Install PHP, Apache, Mysql, PHPMyAdmin and make sure everything works.
   1. You may need to install like rewrite and proxy other mods if they are there from the beginning!
2. Clone the repo on a location
3. Use the following command
    ```
    build-essential llvm make python2-dev python-openssl python-setuptools bash curl wget git xz-utils libbz2-dev libc6-dev libdb-dev libedit-dev libffi-dev libgdbm-dev liblzma-dev libmariadbclient-dev libncurses5-dev libncursesw5-dev libreadline-dev libsqlite3-dev libssl-dev libz-dev tk-dev zlib1g zlib1g-dev

1. Install PyEnv by running the following:
```bash
curl https://pyenv.run | bash
```
If requested, add the lines to your bashrc file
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