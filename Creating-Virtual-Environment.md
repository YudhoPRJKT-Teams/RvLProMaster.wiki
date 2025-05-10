### First You Need Creating Virtual Environment

### Steps 1
#### Install Package
```bash
sudo apt update
sudo apt upgrade -y
sudo apt install python3-pip python3-venv -y
```

### Steps 2
#### Creating Virtual Environment
```bash
python3 -m venv .venv
source .venv/bin/activate
```
### Steps 3
#### Upgrade pip
```bash
pip install --upgrade pip
```
### Steps 4
#### Install Module
```bash
pip install -r requirements.txt
```
