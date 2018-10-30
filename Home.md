No matter how many times I set up a new EC2 instance it is inevitably a waste of time riddled with rediscovery.
Thus the collection of crap for now.

- emacs
```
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
- java
