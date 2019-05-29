# Install guide

## Pip

#### ArchLinux / Manjaro

```bash
$ sudo pacman -Syu python-pip
```

#### Gentoo

```bash
$ sudo eix --sync
$ sudo emerge --ask dev-python/pip
```

#### Debian >= 8 / Ubuntu >= 16

```bash
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install python3-pip
```

#### Fedora >= 22

```bash
$ dnf update
$ dnf upgrade
$ dnf install python3-pip
```

## Running the app

```bash
$ git clone https://github.com/bounteous/PackTrack-Api.git
$ cd PackTrack-Api
```

#### Create the virtual environment

```bash
$ python3 -m pip install --user virtualenv
$ python3 -m venv env
```

#### Activating the virtual environment

```bash
$ source env/bin/activate
```

#### Install dependencies

```bash
$ pip install -r requirements.txt
```

#### Build Docker container

```bash
$ docker-compose up --build
```

### Choose how you want to start the app (CLI or VScode)

#### CLI

```bash
$ python3 index.py
```

![alt text](https://imgur.com/MuNapAB.png)

#### VScode (debug)

![alt text](https://i.imgur.com/4gkwgDC.png)

# Links

- Personal blog: https://www.thelinuxsect.com
