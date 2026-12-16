# Why Ubuntu24.04 as the base image?
- While it's not excatly the lightest, it was choosen for better convienience and compatibility:
 1. Full bash included, unlike alpine:latest which includes only a stripped-down shell.
 2. It matches the enivronment Im currently using which ensures that anything that works in my terminal will work inside the container too. 


# Building, tagging and running the container
 ## Ubuntu24.04:
1. docker build -t my-hello-app
2. docker run --rm my-hello-app
3. docker ps -a
4. docker images && docker ps
5. docker logs 7ebd >> README.md

```
My name is DUUUUUULA
Today is 11/30/2026
A container is an excutable software package that has everything needed to run an application
```

5. docker images (**Size is 117MB**)

 ## alpine:latest:
1. docker build -f Dockerfile.alpine -t my-hello-app:alpine
2. docker images (**Size is 13MB**)


## Bonus
- A:
1. Use NAME = ${1:-Friend}  **(Using a positional parameter $1 to set NAME to the first argument or fall back to "Friend" as the default case)**
2. Sub CMD with ENTRYPOINT **(to lock hello.sh as the main excutable while anything else typed into the terminal is considered an argument)**
3. Rebuild the image to apply changes and enjoy


```
docker build -f Dockerfile.alpine -t my-hello-app .
docker run --rm my-hello-app Alaa
```

- B: 
1. .dockerignore tells docker which files and folders to exclude before building an image => Hence smaller,faster and secure images

2. Build context size using **((DOCKER_BUILDKIT=0 docker build -f Dockerfile.alpine -t my-hello-app:alpine .))**
*DOCKER_BUILDKIT=0 to disable buildkit to print the exact line without incremental compression(Which is sending only the changes and compressing them before transmission)*
- Before exluding README:

```
Sending build context to Docker daemon  7.168kB
```

- After excluding README

```
Sending build context to Docker daemon   5.12kB
```