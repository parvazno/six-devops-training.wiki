# Welcome to the six-devops-training 
## Create and use an NFS Docker volume

1. `docker volume create --driver local --opt type=nfs --opt o=addr=192.168.1.11,rw --opt device=:/volume1/datas shakibi`
> shakibi

2. `docker volume ls`

> DRIVER    VOLUME NAME

> local     shakibi
3. `docker volume inspect shakibi`


[
    {
        "CreatedAt": "2024-05-15T18:02:47Z",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/shakibi/_data",
        "Name": "shakibi",
        "Options": {
            "device": ":/volume1/datas",
            "o": "addr=192.168.1.11,rw",
            "type": "nfs"
        },
        "Scope": "local"
    }
]


***
## Install Portainer

1. `docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ee:latest`


2. `docker ps`

3. `https://192.168.1.11:9443`