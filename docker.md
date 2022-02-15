## container running with ubuntu 20.04 (classical usage)

classical usage of PAN-OS-PHP. Bash access, run UTIL scripts on CLI

cd [go to the Folder you like to share with the Container]
- MacOS:
`docker run -v ${PWD}:/share -it swaschkut/pan-os-php:latest`

- Windows:
`docker run -v %CD%:/share -it swaschkut/pan-os-php:latest`

## container with php-cli

- Usage:
`docker run -it swaschkut/pan-os-php-cli:latest pan-os-php version`

  - another example, where a local folder ${PWD} [current CLI directory], is shared with your container:

  `docker run -v ${PWD}:/share -it swaschkut/pan-os-php-cli:latest pan-os-php type=device in=/share/panorama-10.0-merger.xml`


## container with php-apache

- Usage:
`docker run -d -p 8082:80 swaschkut/pan-os-php-api:latest`

(now you can open an Webbrowser: http://localhost:8082/utils/develop/ui)


## How to deploy PAN-OS-PHP with Docker

```mermaid
graph TD
    A[Deploy PAN-OS-PHP] --> B
    B[Install Docker Desktop] --> C{Which OS you are running}
    C -->|MacOS| E1[all fine]
    C -->|Windows| E2[Check your Docker Desktop installation]
    E1 --> F1[docker run -v PLACEHOLDER:/share -it swaschkut/pan-os-php:latest]
    E2 --> F2[docker run -v %CD%:/share -it swaschkut/pan-os-php:latest]
    F1 --> G[Enjoy your day!]
    F2 --> G[Enjoy your day!]
```

###MacOS
PLACEHOLDER => ${PWD}
