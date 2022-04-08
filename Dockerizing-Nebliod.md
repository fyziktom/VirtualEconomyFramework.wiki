
### How to dockerize Nebliod

1. Spin up a ubuntu Virtual Machine on Azure.

2. Based on the operating system of your local machine, download putty from : https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

3. Open putty application.

4. Enter public IP of your Virtual machine and click connect

5. Enter your username and password in the command shell that pops up.

6. After successful connection, run the following command to install docker.

  `sudo apt install docker.io`

7. To install nebliod image, run the following command

` sudo docker run -i -t --rm --name nebliod -v $HOME/neblio-data:/root/.neblio -p 6325:6325 neblioteam/nebliod`

8. Once the installation is successful, rpcuser and rpcpassword will be output on the screen. Please store them securely for later use.
