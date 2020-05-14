## Process in making a ubuntu server

### Step 1- Create a Server in Linode
* [Create](https://user-images.githubusercontent.com/21015874/81915139-7c577a80-95d2-11ea-90b5-ea322d06e21f.png)
* [Pick Ubuntu 18.04](https://user-images.githubusercontent.com/21015874/81915258-a1e48400-95d2-11ea-9a73-d983d864c552.png)
* [IP Address](https://user-images.githubusercontent.com/21015874/81914082-1dddcc80-95d1-11ea-97ca-63ea94583cd7.png)
> **Dont forget to save the root password**
### Step 2- Open terminal (powershell)
* key in - ssh root@xx.xx.xx.xx  (x is your IP address) refer to step one to find IP address
* enter "yes"
* enter root password
* ssh-keygen -t rsa -b 4096 -a 100 -f irene_rsa
* add a passphrase ( make sure its not the same as any password you have)

