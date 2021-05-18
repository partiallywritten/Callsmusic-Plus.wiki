# Install On Other OS s

## Currently Guide is available for,

- **[CentOS](https://github.com/Itz-fork/Callsmusic-Plus/wiki/Install-On-Other-OS#host-in-centos)**


## Host In CentOS


- Install Python
```
sudo dnf install python3
```

- Install ffmpeg
```
sudo dnf install epel-release dnf-utils
```
```
sudo yum-config-manager --set-enabled PowerTools
```
```
sudo yum-config-manager --add-repo=https://negativo17.org/repos/epel-multimedia.repo
```
```
sudo dnf install ffmpeg
```

- Install git,
```
sudo yum install git
```

- Clone this repo,
```
git clone https://github.com/Itz-fork/Callsmusic-Plus
```

- Enter the file dir;
```
cd Callsmusic-Plus
```

- Install Other Requirements,
```
pip3 install -r requirements.txt
```

- Go to **config.py** and edit it this with **[your own values](https://github.com/Itz-fork/yeah-my-man/wiki/How-To-Deploy-This!)**

- Finally Let's run the bot, 
```
python3 main.py
```


**Note: All Informations are taken from google so if there is a mistake please open a issue :smile: **