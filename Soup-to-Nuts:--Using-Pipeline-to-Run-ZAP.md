# Introduction
This page explains how to get Pipeline to run ZAP Proxy and report results.

# Setup
## Docker
We recommend using the standard docker installer for your platform.  They can be found here: [Docker Installer](https://docs.docker.com/engine/installation/)

Confirm with: 
`docker version`

Then, make sure your docker container is running.  On a Mac: 
`docker-machine start default`

Setup environment.  On a Mac:
`eval $(docker-machine env default)`

Confirm that docker itself is working.  On a Mac: 
`

## ZAP
We recommend using the ZAP docker image.  Pull that this way: 
`docker pull owasp/zap2docker-stable`

You can run ZAP from docker this way: 
`docker run -i owasp/zap2docker-stable zap-cli quick-scan --self-contained --start-options '-config api.disablekey=true' http://target`

    $ docker run -i owasp/zap2docker-stable zap-cli quick-scan --self-contained --start-options '-config api.disablekey=true' http://jemurai.com
    [INFO]            Starting ZAP daemon
    [INFO]            Running a quick scan for http://jemurai.com
    [INFO]            Issues found: 0
    [INFO]            Shutting down ZAP daemon


For more detail, see this page:  [ZAP Docker Documentation](https://github.com/zaproxy/zaproxy/wiki/Docker)

## Pipeline
To run Pipeline in Docker, pull it this way: 
`docker pull owasp/pipeline`

Then run it: 
`docker run —rm owasp/pipeline -h`

For more detail, see this page:  [Pipeline Docker Setup](https://github.com/OWASP/pipeline/wiki/Docker-Setup)

## Putting it Together
