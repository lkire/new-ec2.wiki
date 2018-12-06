No matter how many times I set up a new EC2 instance I remember how much I forgot about last time.
Thus the growing collection.

- emacs
```
sudo apt-get update
sudo apt-get install emacs
```
- git
```
sudo apt-get install git
```

- [Increase the filesystem size.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-modify-volume.html?icmpid=docs_ec2_console)

- anaconda
```
wget https://repo.anaconda.com/archive/Anaconda3-5.3.0-Linux-x86_64.sh
bash Anaconda3-5.3.0-Linux-x86_64.sh 
export PATH="/home/ubuntu/anaconda3/bin:$PATH"
```
- add swap
```
sudo /bin/dd if=/dev/zero of=/var/swap.1 bs=1M count=2048
sudo /sbin/mkswap /var/swap.1
sudo chmod 600 /var/swap.1
sudo /sbin/swapon /var/swap.1
```
- pip
```
pip install --upgrade pip
```

- visualization data packages
```
sudo apt update
sudo apt install libgl1-mesa-glx

conda install msgpack-python sqlAlchemy tensorflow=1.11.0 keras theano scikit-learn numpy scipy matplotlib pandas holoviews geoviews bokeh datashader param
```

- jupyter

Add the following to the beginning of `~/.jupyter/jupyter_notebook_config.py`
```
c = get_config()

# Kernel config                                                                                                
c.IPKernelApp.pylab = 'inline'  # plotting always on in jupyter notebook                                          

# Notebook config                                                                                              
c.NotebookApp.certfile = u'/home/ubuntu/certs/mycert.pem' #location of your certificate file                   
c.NotebookApp.ip = '0.0.0.0'
c.NotebookApp.open_browser = False  #notebook does not open browser by default                                 
c.NotebookApp.password = u'sha1:73f34661f767:d61cfc728aaccb846e71a8bf0fb258852ca07288'	
c.NotebookApp.port = 8888
```
- docker
```
sudo apt-get install docker
```
- sublime
```
on-server# sudo curl -o /usr/local/bin/rmate https://raw.githubusercontent.com/aurora/rmate/master/rmate
on-server# sudo chmod +x /usr/local/bin/rmate
on-server# sudo mv /usr/local/bin/rmate /usr/local/bin/rsubl
```
