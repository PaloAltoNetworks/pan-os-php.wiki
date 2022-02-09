## container running with ubuntu 20.04 (classical usage)
`docker pull swaschkut/pan-os-php:latest`

classical usage of PAN-OS-PHP. Bash access, run UTIL scripts on CLI

cd [go to the Folder you like to share with the Container]
- MacOS:
`docker run -v ${PWD}:/share -it swaschkut/pan-os-php:latest`

- Windows:
`docker run -v %CD%:/share -it swaschkut/pan-os-php:latest`

## container with php-cli
`docker pull swaschkut/pan-os-php-cli:latest`

- Usage:
`docker run -it swaschkut/pan-os-php-cli:latest php /tools/pan-os-php/utils/pan-os-php.php version`

## container with php-apache
`docker pull swaschkut/pan-os-php-api:latest`

- Usage:
`docker run -d -p 8082:80 swaschkut/pan-os-php-api:latest`

(now you can open an Webbrowser: http://localhost:8082/utils/develop/ui)
