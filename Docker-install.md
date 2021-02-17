# Install Docker
## Installing Docker on Ubuntu 
<pre>sudo apt update</pre>
<pre>
sudo apt install apt-transport-https ca-certificates \
curl gnupg-agent software-properties-common -y
</pre>

<pre>
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
| sudo apt-key add -
</pre>

<pre>
sudo add-apt-repository \
"deb [arch=amd64] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable"
</pre>

### Uninstall old versions
<pre>
sudo apt-get remove docker docker-engine docker.io containerd runc
</pre>

<pre>
sudo apt update
</pre>

<pre>
sudo apt install docker-ce docker-ce-cli containerd.io -y
</pre>

<pre>
sudo gpasswd -a gean docker
</pre>

<pre>
sudo docker version
</pre>

## Installing Docker on CentOS
<pre>
sudo yum install yum-utils device-mapper-persistent-data lvm2 -y
</pre>

<pre>
sudo yum-config-manager --add-repo \
https://download.docker.com/linux/centos/docker-ce.repo
</pre>

<pre>
sudo yum install docker-ce docker-ce-cli containerd.io -y
</pre>

### Uninstall old versions 
<pre>
sudo yum remove docker \
docker-client \
docker-client-latest \
docker-common \
docker-latest \
docker-latest-logrotate \
docker-logrotate \
motor de encaixe
</pre>

<pre>
sudo systemctl enable docker
sudo systemctl start docker
</pre>

<pre>
sudo gpasswd -a gean docker
</pre>

<pre>
sudo docker version
</pre>