`curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key --keyring /etc/apt/trusted.gpg.d/nvidia-docker.gpg add -`


`sudo apt update && sudo apt -y upgrade`

#### Install Docker Compose

We’re going to install Docker Compose using PIP instead of the pre-compiled binary on GitHub because it runs a [little bit faster](/IslamAlam/JUMPING-JIVE-Geodetic-Observatory-Wettzell/blob/master/blog/docker-tip-74-curl-vs-pip-for-installing-docker-compose) (both are still Python apps).

    # Install Python and PIP.
    sudo apt-get install -y python python-pip

    # Install Docker Compose into your user's home directory.
    pip install --user docker-compose

#### [](#verify-everything-works)Verify Everything Works

    # You should get a bunch of output about your Docker daemon.
    # If you get a permission denied error, close + open your terminal and try again.
    docker info

    # You should get back your Docker Compose version.
    docker-compose --version

git clone https://github.com/IslamAlam/jupyter-docker-compose.git

mkdir -p /home/ubuntu/data/jupyter/notebooks
mkdir -p /home/ubuntu/data/jupyter/datasets
mkdir -p /home/ubuntu/data/jupyter/python_modules

sudo chown -R 1000 /home/ubuntu/data/

cd jupyter-docker-compose/
cd certs/
bash gen_key.sh

cd ..

chmod +x build.sh


