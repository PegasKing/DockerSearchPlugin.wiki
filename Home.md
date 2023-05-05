1. Get the local Image:latest RepoDigests
`docker image inspect --format '{{.RepoDigests}}' goharbor/redis-photon:latest`
The results are similar to the following 
> [goharbor/redis-photon@sha256:81d7786657968784c7507fdbf5b4a4cacbb3d7c35b078c61b4dbcfc8f2ff3ea2]
2. Find the real Tag
open websit [https](https://hub.docker.com/)
search image name , e.g 'goharbor/redis-photon'
![](https://github.com/PegasKing/DockerSearchPlugin/blob/main/help/result.png)

