open ports: `3000, 3001 ,3029, 3030, 3031, 3032, 3389, 8642`
- https://learn.microsoft.com/en-us/azure/virtual-machines/linux/use-remote-desktop?tabs=azure-cli
```
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get -y install xfce4
sudo apt install xfce4-session
sudo apt-get -y install xrdp
sudo systemctl enable xrdp
sudo adduser xrdp ssl-cert
echo xfce4-session >~/.xsession
sudo service xrdp restart
```
```
sudo passwd azureuser
```
#
- https://github.com/nvm-sh/nvm
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
exec "$SHELL" # Or just restart your terminal
nvm install 16 # 17.5.0
nvm use 16 # 17.5.0
```
#
search: `python version manager`
- https://realpython.com/intro-to-pyenv/
```
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev \
libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl
```
```
curl https://pyenv.run | bash
nano ~/.bashrc
nano ~/.profile
```
Add below to it
```
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```
save then carry on
```
exec "$SHELL" # Or just restart your terminal
pyenv install --list | grep " 3\.[678]"
pyenv install --list | grep "jython"
pyenv install --list
pyenv install -v 3.8.16 # pyenv install 3.8.16
ls ~/.pyenv/versions/ # pyenv uninstall 3.8.16
pyenv versions
pyenv global 3.8.16
# ??? sudo update-alternatives --install /usr/bin/pip pip /usr/bin/pip3 1
```
for remote desktop I had to reboot to get pip3 working, maybe don't need to alias the shims `alias pip=pip3` bad practice use update alternative instead more here: https://stackoverflow.com/questions/44455001/how-to-change-pip3-command-to-be-pip
#
https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository
```
sudo apt install docker-compose
```
```
Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.25/version": dial unix /var/run/docker.sock: connect: permission denied
```
`sudo chmod 666 /var/run/docker.sock`
- https://stackoverflow.com/questions/48957195/how-to-fix-docker-got-permission-denied-issue
#
minikube
```
sudo apt install -y curl wget apt-transport-https
wget https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo cp minikube-linux-amd64 /usr/local/bin/minikube
sudo chmod +x /usr/local/bin/minikube
```
#
virtualbox: https://www.techrepublic.com/article/install-virtualbox-ubuntu/
#
kubectl
```
sudo apt-get install -y ca-certificates curl
```
consider snap: https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/
-
but did: https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/
#
helm
- https://helm.sh/docs/intro/install/
#
docker version manager
- https://github.com/howtowhale/dvm
```
curl -sL https://howtowhale.github.io/dvm/downloads/latest/install.sh | sh
sudo nano ~/.bashrc
```
put in
```
source /home/azureuser/.dvm/dvm.sh
```
cont.
```
exec "$SHELL" # Or just restart your terminal
```
#
`wget https://github.com/XRFoundation/XREngine-Control-Center/releases/download/v0.0.9/XREngine-Control-Center-0.0.9.AppImage`