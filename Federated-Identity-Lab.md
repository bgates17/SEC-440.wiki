# Getting OAuth Setup on Github:
* On GitHub go to Settings -> Developer Settings -> Create an OAuth Application with the following below
```
Application Name = Identity
Homepage URL = https://127.0.0.1:5000
Application Description = OAuth2 on Github by Benjamin Gates
Authorization Callback URL = https://127.0.0.1:5000
```
* Confirm the application and then create the client secret key

# OAuth2 Web Application:
## Download VSC on xUbuntu-LAN
```
sudo snap install code --classic
```
## Set up a Virtual Python Environment
```
sudo apt install python3-pip
sudo apt install python3-venv
cd /home/ben/
mkdir -p identity/S21/environments
cd identity/S21/environments/
python3 -m venv venv_identity
source venv_identity/bin/activate
cd venv_identity
```
* Create a file called `requirements.txt` and edit as follows
```
wheel==0.36.2
requests==2.21.0
Flask==1.0.2
oauthlib==3.0.1
pyOpenSSL==19.0.0
Flask-Login==0.4.1
```
* Then finish setting up by typing the following
```
pip3 install -r requirements.txt
mkdir src
cd src
```

Notes:
8c77b6ba25125e88263a9569c95439ef66c0b84d
https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example