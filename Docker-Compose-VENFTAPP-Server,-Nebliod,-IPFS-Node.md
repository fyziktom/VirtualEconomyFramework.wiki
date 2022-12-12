1. Make sure you have [installed Docker compose](https://docker-docs.netlify.app/compose/install/) on your machine
2. Add services below 👇 to your `docker-compose.yml` file
3. Run `docker-compose up` to run the services or `docker-compose stop` to stop it

```yml
# docker-compose.yml

version: '3.3'
services:

# Continue 👇
```

## VENFT server

```yml
  venftserver:
    image: deerajdocker/veframework.docker.venftappserver
    container_name: venftappserver_host_latest    
    depends_on:
      - ipfs
      - nebliod
    ports:      
      - "8090:80"
```

## Nebliod / Neblio Blockchain

- [NeblioTeam/docker-nebliod](https://github.com/NeblioTeam/docker-nebliod)

```yml
  nebliod:
    image: neblioteam/nebliod
    container_name: neblio_host_latest
    volumes:
      - $HOME/neblio-data:/root/.neblio
    ports:
      - "6325:6325"
```

## IPFS

- [`ipfs/go-ipfs`](https://hub.docker.com/r/ipfs/go-ipfs/)
- `docker pull ipfs/go-ipfs`

```yml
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
```

      
