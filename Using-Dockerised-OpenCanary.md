## Limitations
Currently dockerised OpenCanary does not support `portscan`. This is because `portscan` requires `iptables`.

## Pre-requisites 
- [Docker](https://docs.docker.com/get-docker/) to be installed
- [Docker Compose](https://docs.docker.com/compose/install/) to be installed
- Clone the OpenCanary repo: `git clone https://github.com/thinkst/opencanary`

## Using our Docker OpenCanary image
1. Navigate into the cloned OpenCanary repo.
1. Edit the `data/.opencanary.conf` file to enable, disable or customize the services that will run. 
1. Edit the `ports` section of the `docker-compose.yml` file to enable/disable the desired ports based on the services 
1. (Optional) If you planning on running Samba, you will need to allow the Docker OpenCanary process to read the `"smb.auditfile"` value (found in your `opencanary.conf`). You can do this by uncommenting the line in the `volumes` section in the `docker-compose.yml`. Keep in mind that is the default `"smb.auditfile"` value.
1. Run Docker OpenCanary:
   ```bash
   docker compose up latest
   ```

## Building and running your own Docker OpenCanary image (with `docker compose`)
1. Navigate into the cloned OpenCanary repo.
1. Build a Docker image 
    - based on the most current code in the repository (**recommended**):
    ```bash
    docker compose build latest
    ```
    - based on what has been released in Pypi, run:
    ```bash
    docker compose build stable
    ```
1. Edit the `data/.opencanary.conf` file to enable, disable or customize the services that will run. 
1. Edit the `ports` section of the `docker-compose.yml` file to enable/disable the desired ports based on the services 
1. (Optional) If you planning on running Samba, you will need to allow the Docker OpenCanary process to read the `"smb.auditfile"` value (found in your `opencanary.conf`). You can do this by uncommenting the line in the `volumes` section in the `docker-compose.yml`. Keep in mind that is the default `"smb.auditfile"` value.
1. Run the newly created Docker image, run the following. Choose between `stable` or `latest` for the below command:
    ```bash
    docker compose up latest|stable
    ```

## Building and running your own Docker OpenCanary image (with `docker`)
1. Navigate into the cloned OpenCanary repo.
1. Build a Docker image 
    - based on the most current code in the repository (**recommended**):
    ```bash
    docker build -t opencanary -f Dockerfile.latest .
    ```
    - based on what has been released in Pypi, run:
    ```bash
    docker build -t opencanary -f Dockerfile.stable .
    ```
1. Edit the `data/.opencanary.conf` file to enable, disable or customize the services that will run. 
1. Run the newly created Docker image, run the following. Keep in mind you will need to expose the ports that your Docker OpenCanary will expect traffic on. Below we are exposing ports 80 and 21.
    ```bash
    docker run --rm --detach -p 21:21 -p 80:80 -v "${PWD}/data/.opencanary.conf":"/root/.opencanary.conf" --name opencanary opencanary
    ```
1. (Optional) If you planning on running Samba, you will need to allow the Docker OpenCanary process to read the `"smb.auditfile"` value (found in your `opencanary.conf`). You can do this by adding: `-v /path/to/auditfile:/path/to/auditfile`.


## Miscellaneous Docker OpenCanary commands
- View the logs using `docker`, run 
    ```bash
    docker logs opencanary
    ```
- View the logs using `docker compose`, run
    ```bash
    docker compose logs
    ```
- Stop the container using `docker`, run
    ```bash
    docker stop opencanary
    ```
- Stop the container using `docker compose`, run
    ```bash
    docker compose down
    ```

