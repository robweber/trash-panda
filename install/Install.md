# Install

Instructions to install the system with all required libraries and binary files. This installation will run both the service and database on the same machine. Installation of the Redis database can be done on a different device if desired.

### Initial OS setup and Python library install

These commands install the system packages and create the Python virtual environment. If installing the [trash-panda-scripts](https://github.com/robweber/trash-panda-scripts) repository please note you'll also need to install any dependencies needed for those scripts to work separately.

```
cd ~

# redis-stack-server needs additional repo
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
sudo chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list
sudo apt-get update

# install default packages we'll need
sudo apt-get install apt-transport-https gnupg git nagios-nrpe-plugin nagios-plugins nagios-plugins-basic nagios-plugins-standard python3 python3-lxml python3-pip pipx wget

# clone repo
git clone https://github.com/robweber/trash-panda.git

# optionally clone the scripts repo (needed for examples to run)
git clone https://github.com/robweber/trash-panda-scripts.git

# go into the project dir and set directory as a variable
cd trash-panda
PROJECT_DIR=$(pwd)

# Install the locked dependencies into the .venv used by the service
PIPENV_VENV_IN_PROJECT=1 pipx run pipenv sync
.venv/bin/python3 trash-panda.py -h
```

Run the sync command again after pulling changes to `Pipfile.lock`. If you
already have a project `.venv`, Pipenv reuses it. The service and watchdog
can still use `.venv/bin/python3` directly. No system-wide pip install is needed.

### Development dependencies

To include Flake8, run the following from the project root.

```sh
PIPENV_VENV_IN_PROJECT=1 pipx run pipenv sync --dev
.venv/bin/flake8 modules trash-panda.py watchdog.py
```

When changing a direct dependency, update `Pipfile`, run `pipx run pipenv lock`
and commit the updated `Pipfile.lock` alongside it. Keep the corresponding
`install/requirements*.txt` list in sync for existing pip users. The `asyncio`
module comes with Python and does not need a separate Pipenv package.

### Running the program

A configuration file is needed. This will copy the example config to the default directory for editing and copy some example custom documentation files to the docs directory. Edit the config file according to the instructions in the README document and run the `trash-panda.py` file.

```

mkdir conf
cp install/monitor_example.yaml conf/monitor.yaml
cp install/secrets_example.yaml conf/secrets.yaml
mv docs/wiki.example docs/wiki.md
mv docs/web-server.example docs/web-server.md

# set permissions on secrets file
chown root:root conf/secrets.yaml
chmod 4000 conf/secrets.yaml

```

Run the program from the command line.

```

```

### Installing as a Service

Install as a service by modifying the paths in the `install/trash-panda.service` file.

```
sudo cp install/trash-panda.service /etc/systemd/system/trash-panda.service
sudo chown root:root /etc/systemd/system/trash-panda.service
sudo systemctl enable trash-panda

# start the service
sudo systemctl start trash-panda

# stop the Service
sudo systemctl stop trash-panda
```
