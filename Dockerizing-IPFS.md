
### How to dockerize IPFS

1. Spin up a ubuntu Virtual Machine on Azure.

2. Based on the operating system of your local machine, download putty from : https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

3. Open putty application.

4. Enter public IP of your Virtual machine and click connect

5. Enter your username and password in the command shell that pops up.

6. After successful connection, run the following command to install docker if it is not already installed.

  `sudo apt install docker.io`

7. To pull IPFS image, run the following command

   ` sudo docker pull ipfs/go-ipfs`

8. Set the ipfs_staging and ipfs_data paths like so:

   ` export ipfs_staging='/home/ipfs/staging`

   ` export ipfs_data='/home/ipfs/data`

9. To spin up a docker container, use the following command:

   ` sudo docker run -d --name ipfs_host -v $ipfs_staging:/export -v $ipfs_data:/data/ipfs -p 4001:4001 -p 127.0.0.1:8080:8080 -p 127.0.0.1:5001:5001 ipfs/go-ipfs:latest`