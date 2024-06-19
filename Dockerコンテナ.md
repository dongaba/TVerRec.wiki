TVerRec は Docker で動作するコンテナイメージも[配布](https://hub.docker.com/r/dongaba/tverrec)しています。

配布中のコンテナイメージは Ubuntu24.04 をベースとしています。([Docker ファイル](https://github.com/dongaba/TVerRec/blob/master/resources/docker/Dockerfile))。

  docker-compose.yaml のサンプルは以下です。
  
    version: "3.8"
    
    services:
      tverrec:
        container_name: TVerRec-loop
        image: dongaba/tverrec:latest
        hostname: "tverrec"
        restart: unless-stopped
        tty: true
        stdin_open: true
  
        build:
          context: .
          dockerfile: ./Dockerfile
  
        environment:
          POWERSHELL_TELEMETRY_OPTOUT: 1
    
        tmpfs:
          - /mnt/Temp
  
        volumes:
          - temp:/mnt/Temp
          - work:/mnt/Work
          - save:/mnt/Save
          - container-data:/app/TVerRec/container-data
  
    volumes:
        temp:
        work:
        save:
        container-data:
    

