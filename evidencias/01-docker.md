### Saida do build
DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
            Install the buildx component to build images with BuildKit:
            https://docs.docker.com/go/buildx/

Sending build context to Docker daemon  24.58kB
Step 1/10 : FROM node:22-alpine AS build
22-alpine: Pulling from library/node
b010ad9adf5f: Pulling fs layer
da0a1c98e295: Pulling fs layer
25ad975b7712: Pulling fs layer
34f7e5454db8: Pulling fs layer
73101aabb4ed: Download complete
2ce1bdac2fb3: Download complete
b010ad9adf5f: Download complete
34f7e5454db8: Download complete
da0a1c98e295: Download complete
da0a1c98e295: Pull complete
25ad975b7712: Download complete
25ad975b7712: Pull complete
34f7e5454db8: Pull complete
b010ad9adf5f: Pull complete
Digest: sha256:83d923b3c7447fd998cbada9d918d67f64efc7375a104f4ce681f0e8cd496400
Status: Downloaded newer image for node:22-alpine
 ---> 83d923b3c744
Step 2/10 : WORKDIR /app
 ---> Running in ace4b86db77f
 ---> Removed intermediate container ace4b86db77f
 ---> 5d2991ef74ca
Step 3/10 : COPY package.json package-lock.json ./
 ---> 3dbe72febf97
Step 4/10 : RUN npm ci
 ---> Running in e0e9e5446fdd

up to date, audited 1 package in 704ms

found 0 vulnerabilities
 ---> Removed intermediate container e0e9e5446fdd
 ---> 22fe70d8ffea
Step 5/10 : COPY src/ ./src/
 ---> 45946928e4ba
Step 6/10 : COPY scripts/ ./scripts/
 ---> 43ba8558c265
Step 7/10 : RUN npm run build
 ---> Running in 1702d05aede5

> jornada-fullstack@1.0.0 build
> node scripts/build.mjs

Build concluído: dist/index.html
 ---> Removed intermediate container 1702d05aede5
 ---> e0fcad75249b
Step 8/10 : FROM nginx:1.27-alpine
1.27-alpine: Pulling from library/nginx
39c2ddfd6010: Pulling fs layer
d7e507024086: Pulling fs layer
f18232174bc9: Pulling fs layer
81bd8ed7ec67: Pulling fs layer
61ca4f733c80: Pulling fs layer
197eb75867ef: Pulling fs layer
b464cfdf2a63: Pulling fs layer
34a64644b756: Pulling fs layer
d7e507024086: Download complete
b464cfdf2a63: Download complete
81bd8ed7ec67: Download complete
197eb75867ef: Download complete
f18232174bc9: Download complete
f18232174bc9: Pull complete
34a64644b756: Download complete
2a84448aca9c: Download complete
61ca4f733c80: Download complete
b464cfdf2a63: Pull complete
61ca4f733c80: Pull complete
d7e507024086: Pull complete
81bd8ed7ec67: Pull complete
197eb75867ef: Pull complete
34a64644b756: Pull complete
9261b9aff737: Download complete
39c2ddfd6010: Download complete
39c2ddfd6010: Pull complete
Digest: sha256:65645c7bb6a0661892a8b03b89d0743208a18dd2f3f17a54ef4b76fb8e2f2a10
Status: Downloaded newer image for nginx:1.27-alpine
 ---> 65645c7bb6a0
Step 9/10 : COPY --from=build /app/dist/ /usr/share/nginx/html/
 ---> 4593309bc929
Step 10/10 : EXPOSE 80
 ---> Running in cf03f9ac3860
 ---> Removed intermediate container cf03f9ac3860
 ---> 29002ca08bcf
Successfully built 29002ca08bcf
Successfully tagged jornada-fullstack:v1

### Imagem
IMAGE                                                                                  ID             DISK USAGE   CONTENT SIZE   EXTRA
ghcr.io/virgiliojr94/localpdf.io:latest                                                e9909dfae3b6        1.1GB          290MB    U   
jornada-fullstack:v1                                                                   29002ca08bcf       73.6MB           21MB        
kindest/node@sha256:3966ac761ae0136263ffdb6cfd4db23ef8a83cba8a463690e98317add2c9ba72   3966ac761ae0       1.38GB          428MB    U   
mariadb:11.8                                                                           e1d5495f4456        458MB          108MB    U   
nginx:1.27-alpine                                                                      65645c7bb6a0       74.5MB         21.9MB        
node:22-alpine                                                                         83d923b3c744        240MB           62MB        
projeto-estoque-loja-app:latest                                                        ae579794208e        121MB         30.5MB    U   
ubuntu:24.04

### Container
CONTAINER ID   IMAGE                  COMMAND                  CREATED          STATUS         PORTS                       NAMES
4cd8c8d3fbe8   jornada-fullstack:v1   "/docker-entrypoint.…"   10 seconds ago   Up 9 seconds   127.0.0.1:18081->80/tcp     jornada-web
2a0c5662b337   kindest/node:v1.27.3   "/usr/local/bin/entr…"   2 days ago       Up 46 hours    127.0.0.1:46637->6443/tcp   girus-control-plane
73c4d53a9419   kindest/node:v1.27.3   "/usr/local/bin/entr…"   6 days ago       Up 46 hours    127.0.0.1:38853->6443/tcp   iteam-k8s-lab-control-plane

### HTTP 200
HTTP/1.1 200 OK
Server: nginx/1.27.5
Date: Wed, 16 Dec 2026 23:27:05 GMT
Content-Type: text/html
Content-Length: 2572
Last-Modified: Wed, 16 Dec 2026 23:24:03 GMT
Connection: keep-alive
ETag: "6b231d93-a0c"
Accept-Ranges: bytes
