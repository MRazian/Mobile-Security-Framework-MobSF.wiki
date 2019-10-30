Welcome to the Mobile-Security-Framework-MobSF wiki!

To properly work dynamic analysis, MobSF needs Python3.6+. We checked with python 3.7 and it works correctly. Therefore your need to install the following prerequisites: 

### Install Python3.7
`sudo add-apt-repository ppa:deadsnakes/ppa`

`sudo apt update`

`sudo apt install python3.7`

`sudo apt install python3.7-venv python3.7-pip python3.7-dev build-essential \`

`libffi-dev libssl-dev libxml2-dev libxslt1-dev libjpeg8-dev zlib1g-dev`

if you don't install the python3.7-dev package, you'll face with problem in installing module named 'psutil'

## Important Tip
The MobSF version 2.0 works **only** with Genymotion. It means that all of previous tutorials are no longer usable whether they would used virtual machine or MobSF ova file.