# Docker Assignment
\- Ananyaa S
----
# Table Of Contents
[Question 1](#question-1)<br>
[Question 2](#question-2)<br>
[Question 3](#question-3)<br>
[Question 4](#question-4)<br>
[Question 5](#question-5)<br>
[Question 6](#question-6)<br>
[Question 7](#question-7)<br>
[Question 8](#question-8)<br>
[Question 9](#question-9)<br>
[Question 10](#question-10)<br>
[Question 11](#question-11)

----

## Question 1
### 1. What is the relation between an image and a container in docker?
An **image** is a **static, immutable file** that contains all the components required to run an application. This includes the application code, system libraries, environment variables, configuration files, and runtime dependencies. Images are created during the build phase of the DevOps pipeline and serve as a **blueprint** for application execution.

Images are typically stored in **container registries** (such as Docker Hub, Amazon ECR, or GitHub Container Registry) and are version-controlled to ensure consistency across different environments (development, testing, staging, and production). Since images are read-only, any changes or state alterations must be captured by creating a new version of the image.

----------

A **container** is a **runtime instance** of an image. It represents a live, executable environment where the application runs. Containers are **ephemeral** and **isolated**, meaning they can be created, started, stopped, deleted, and replicated independently of the host system or other containers.

Containers provide a lightweight and consistent execution environment by abstracting away the underlying infrastructure. This enables DevOps teams to deploy applications across multiple environments with minimal configuration drift. Containers are often orchestrated using platforms like **Kubernetes**, which handle scaling, health management, networking, and scheduling.

-----------
### Difference between Image and Container
| Aspect | Image | Container |
| --- | --- | --- |
| Nature | Static, read-only file | Dynamic, executable instance of an image |
| Purpose | Blueprint for application environments | Actual running environment for applications |
| Lifecycle | Created once, versioned, stored in registries | Created from image, runs until stopped or destroyed |
| Mutability | Immutable | Mutable during execution |
| Use in DevOps | Built during CI, stored for deployment | Deployed during CD, used to run applications |

## Question 2
### List all the images and the containers in the system.

`docker images` or `docker image ls` lists out all the images that have been created.

> ![Output Image](images/image1.png)<br>
> **Listing all the images in the system using `docker image ls`**<br>
---

`docker ps` lists out all the containers that are currently running

> ![Output Image](images/image3.png)<br>
> **Listing all the running containers in the system using `docker ps`**<br>

`docker ps -a` lists out all the containers that have ever been created; also lists all the containers that are not currently running, and when they were stopped/exited

> ![Output Image](images/image4.png)<br>
> **Listing all the running containers in the system using `docker ps`**<br>


## Question 3
### 3. Pull the latest image of `nginx` and run it:
> * By naming the container `super-nginx`
> * By exposing the port on 7001 on the host.
> * In the detached mode
> * With the environment variable `NGINX_HOST` set to `vunet.local`


```docker run -d --name super-nginx -p 7001:80 -e NGINX_HOST=vunet.local nginx:latest```

1. `--name` This option lets us set the name of the container
2. `-p 7001:80` The -p option lets us set the port of the container 
3. `-d` This option means that the container runs in the detached mode, i.e., it runs in the background
4. `-e NGINX_HOST=vunet.local` The option `-e` lets us set the environment variable in that container

> ![Output Image](images/image2.png)<br>
> **Output of the command**<br>


## Question 4
### Get the list of all running containers and stop and remove the `nginx` container
1. Getting the list of all running containers:  `docker ps`

    > ![Output Image](images/image5.png)<br>
    > **Listing out all the running containers**<br>

2. Stopping the `nginx` container
    * `docker stop <containerID>` stops the current running instance of that container
    * We can see that the docker container has stopped execution

    `docker stop 7e931deaaa9c`

    > ![Output Image](images/image6.png)<br>
    > **Stopping the `nginx` container and confirming the same with `docker ps -a`**<br>



3. Removing the `nginx` container from the system
* `docker rm <containerID>` removes the created container from the system

    `docker rm 7e931deaaa9c`

    
    > ![Output Image](images/image7.png)<br>
    > **Output of `docker rm`**<br>

## Question 5
### Create a docker volume named `vunet` and run `nginx` again, but this time, attach the volume created to the `/etc/` in the container
1. Create a new docker volume
* `docker volume create <volumename>` creates a new volume in the system
* `docker volume ls` lists all the volumes present in the system

    
    > ![Output Image](images/image8.png)<br>
    > **Creating a new volume**<br>

2. Run the `nginx` image and create a container and mount it on the `/etc/` folder
* `docker run -d -v vunet:/etc/ nginx`
    * `-d` - Runs the container in a detached mode
    * `-v vunet:/etc/` - Runs the container in the volume `vunet` and mounts it on to the folder `/etc/`
* `docker ps` to check if the container is running
* `docker inspect <containerID>`
    * Checks if the container is running properly

        > ![Output Image](images/image9.png)<br>
        > **Running the image and mounting on the `/etc/` folder**<br>
    * Gives details of the volume on which the container is mounted on

        > ![Output Image](images/image12.png)<br>
        > **'Mounts' gives the IP Address of the container**
        

    * Fetches the IP address of the running container

        > ![Output Image](images/image11.png)<br>
        > **'Networks' gives the IP Address of the container**


* Verify if the container is running properly 
    * Using the IP address obtained from above, we can verify the proper running of the container on our browser

        > ![Output Image](images/image10.png)<br>
        > **Verifying the `nginx` container**<br>


## Question 6
### Stop and remove the `nginx` container and remove the volume `vunet`
1. Stop the `nginx` container: `docker stop <containerID>`

    > ![Output Image](images/image13.png)<br>
    > **Stopping the `nginx` container and verifying the same**<br>
2. Remove the `nginx` container: `docker rm <containerID>`
    > ![Output Image](images/image14.png)<br>
    > **Removing the `nginx` container and verifying the same**<br>
3. Remove the `vunet` volume: `docker volume rm <volume_name>`
    > ![Output Image](images/image15.png)<br>
    > **Removing the `vunet` volume and verifying the same**<br>


## Question 7
### Create a `Dockerfile` that :
> * Install `python3.10`
> * Copy the below python script into the image.
> ```python
> import http.server
> import socketserver
> from http import HTTPStatus
> class Handler(http.server.SimpleHTTPRequestHandler):
>   def do_GET(self):
>      self.send_response(HTTPStatus.OK)
>      self.end_headers()
>      self.wfile.write(b'Hello world')
> httpd = socketserver.TCPServer(('', 8000), Handler)
> print("Serving Http Requests on 8000...")
> httpd.serve_forever()
> ```
> * Run the python file as the entrypoint


1. Create the python script named `server.py`
    > ![Output Image](images/image16.png)<br>
    > **Created, changed permissions and viewed contents of `server.py`**<br>

2. Create the Dockerfile named `Dockerfile-server`
* In the Dockerfile, the entrypoint has been run as the 
    > ![Output Image](images/image17.png)<br>
    > **Created, changed permissions and viewed contents of `Dockerfile-server`**<br>
3. Build the Dockerfile as an image
    > ![Output Image](images/image18.png)<br>
    > **Build the Dockerfile as a Docker image `python-server`**<br>

    > ![Output Image](images/image19.png)<br>
    > **Verify that the image has been created**<br>



## Question 8
### Run a container using the image created

Run the image and create a container instance of the `python-server` image
* The `docker run` command creates a container instance from a Docker Image
    > ![Output Image](images/image20.png)<br>
    > **Runing the image and create a container instance of the `python-server` image**<br>

## Question 9
### Check if the container is running and has the python process running
1. To check if the container is running, we can use the `docker ps` command to list all the active containers
    > ![Output Image](images/image21.png)<br>
    > **Checking if the created container is running**<br>
2. To check if the python process is running, we can execute the python script using the `curl` command to view the output on the terminal screen
    > ![Output Image](images/image22.png)<br>
    > **Test if the python process is running using the `curl` command**<br>


## Question 10
### Why are docker networks used? Create a docker network named `vunet`
A Docker network is a virtual networking layer that allows Docker containers to communicate with each other, with the host system, and, if required, with external systems. It is managed entirely by Docker, providing isolated and secure networking environments for containerized applications.

Docker networks serve as the communication backbone for containerized environments. They enable interaction between containers, ensure secure separation of workloads, and allow flexible service discovery and architecture design.

**Uses of Docker Networks:**

1. **Container-to-Container Communication:** Enables containers within the same network to exchange data directly.
2. **Isolation and Security:** Creates isolated environments where containers are only accessible to others on the same network.
3. **Service Discovery:** Provides automatic DNS-based name resolution for containers in user-defined networks.
4. **Flexible Architecture:** Allows containers to connect to multiple networks for complex application designs.

#### Creating a docker network named `vunet`

* To create a new docker network, we use the command `docker network create <networkName>`
* To further verify if the network has been created properly, we use `docker network ls` 
    > ![Output Image](images/image23.png)<br>
    > **Creating a new network and verifying the same**<br>


## Question 11
### Again create a `nginx` cluster by attaching the created network, `vunet`, to it.
* `docker run -d --name nginx1 --network vunet nginx`
    * In the `docker run` command, the `--network` option allows us to run the container on a particular network
    * It allows us to create multiple containers on the same network, thereby creating a cluter
    > ![Output Image](images/image25.png)<br>
    > **Creating a new cluster**<br>

* Verify if the cluster is running on the network
    > ![Output Image](images/image24.png)<br>
    > **Verifying the containers running on the network**<br>
