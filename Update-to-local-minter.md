This page explains how to upgrade from the old version (heg branch) to the newer (heg-temp)

1. Make sure you have a backup of your database
2. check the status of the current branch. Stash if necessary
2. checkout and pull heg-temp
3. ```bash
    sudo bash -c '
    apt update
    apt dist-upgrade -fy
    apt install -y \
        \
        build-essential \
        llvm \
        make \
        \
        python2-dev \
        python-openssl \
        python-setuptools \
        \
        bash \
        curl \
        wget \
        git \
        xz-utils \
        \
        libbz2-dev \
        libc6-dev \
        libdb-dev \
        libedit-dev \
        libffi-dev \
        libgdbm-dev \
        liblzma-dev \
        libmariadbclient-dev \
        libncurses5-dev \
        libncursesw5-dev \
        libreadline-dev \
        libsqlite3-dev \
        libssl-dev \
        libz-dev \
        tk-dev \
        zlib1g \
        zlib1g-dev \
        \
        sqlite3 \'

4. Install the new requirements `pip -r requirements.txt`
5. ```bash
    ./manage.py migrate
    ./manage.py migrate --database=search
    ./manage.py loaddata store-init
    ./manage.py loaddata search-init --database=search

6.  `./manage.py diag-reload`
7.  `./manage.py diag-create-missing-minters`
8. if needed, edit db to add manager and active value to shoulder!