Welcome to the jupyter-docker-compose wiki!


`curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key --keyring /etc/apt/trusted.gpg.d/nvidia-docker.gpg add -`


https://www.tensorflow.org/tensorboard/r2/tensorboard_in_notebooks



https://askubuntu.com/questions/73160/how-do-i-find-the-amount-of-free-space-on-my-hard-drive


https://www.tensorflow.org/api_docs/python/tf/test/gpu_device_name


Baobab is also called `Disk Usage Analyzer` on Ubuntu.

Here's a sample screenshot of `baobab`:

![baobab](https://i.stack.imgur.com/CO4c3.png)

Below is a sample screenshot of `filelight`:

[![filelight](https://i.stack.imgur.com/DRRuE.png)](https://i.stack.imgur.com/DRRuE.png)

For a command line option, I prefer to use `ncdu`:

![ncdu](https://i.imgur.com/9lXaqOL.png)

You can drill into sub-folders to get total relative disk usage on the sub-folders. It's turtles all the way down. More nifty than `du -sh` on remote machines.