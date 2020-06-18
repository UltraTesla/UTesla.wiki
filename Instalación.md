**Descarga:**
```bash
git clone --recursive https://github.com/UltraTesla/UTesla.git
cd UTesla
```

**Arch Linux**:
```bash
sudo pacman -S mariadb
```

**Debian**:
```bash
sudo apt-get install mariadb-server libmariadb-dev python3-dev
```

**Red Hat Enterprise Linux 8.2**
```bash
sudo yum install python3-devel gcc mariadb mariadb-server mariadb-devel
```

**General**:
```bash
sudo systemctl start mariadb.server
python3 -m pip install -r requirements.txt
./UTesla
```