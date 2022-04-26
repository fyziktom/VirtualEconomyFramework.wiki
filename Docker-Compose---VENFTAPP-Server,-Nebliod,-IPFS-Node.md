### **Install Docker Compose on Ubuntu**
***

**Step 1**: Log in to the Server & Update the Server OS Packages. Start by updating the default repository to ensure you download the latest Docker Compose:

`sudo apt update `

**Step2**: Upgrade the system to ensure all local packages and programs are up to date:

`sudo apt upgrade `


**Step3**: type curl

If the output displays “try 'curl --help' or 'curl --manual' for more information“, move on to the next step. This message means curl is installed

if the terminal says “command not found“, you need to install curl with:

`sudo apt install curl`


**Step 4**: Install  docker-compose on your server

`sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

The command instructs the system to save the file in the /usr/local/bin/ directory, under the name docker-compose.

**Step 5**: Apply executable permissions to the binary:

`sudo chmod +x /usr/local/bin/docker-compose`

**Step 6**: if the command 'docker-compose' fails after installation

`sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose`


### **Uninstall Docker Compose on Ubuntu**
***


**Step 1**: Delete the Binary

`sudo rm /usr/local/bin/docker-compose`

**Step 2**: Uninstall the Package

`sudo apt remove docker-compose`

**Step 3**: Remove Software Dependencies

Finally, remove the unwanted software dependencies by running:

`sudo apt autoremove`

### **Docker Compose file**
***

version: '3.3'

services:

   ipfs:

     image: ipfs/go-ipfs:latest

     container_name: ipfs_host_latest

    volumes:

      - ./home/ipfs/data:/data/ipfs

      - ./home/ipfs/staging:/export

    ports:

      - "4001:4001"

      - "127.0.0.1:8080:8080"

      - "127.0.0.1:8081:8081"

      - "127.0.0.1:5001:5001"

  nebliod:

    image: neblioteam/nebliod

    container_name: neblio_host_latest

    volumes:

      - $HOME/neblio-data:/root/.neblio

    ports:

      - "6325:6325"

  venftappserver:

    image: deerajdocker/veframework.docker.venftappserver

    container_name: venftappserver_host_latest    

    ports:      

      - "0.0.0.0:8090:8090"

### Execute Docker Compose on Ubuntu
***
To run the docker compose file, go to the folder where docker-compose.yml is available and execute the following command.

`sudo docker-compose up`

To stop the containers, go to the folder where docker-compose.yml is available and execute the following command.

`sudo docker-compose down`
      

### docker-compose.yml Screen shot
***
      
![docker-compose.yml](https://ipfs.infura.io/ipfs/QmPkKQ5WufLVUnCRdA8U3J41YSTpBj3Wp3d8yMNsGXXrup)

      
