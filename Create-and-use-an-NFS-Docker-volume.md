# Welcome to the six-devops-training -Part One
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