## Intro

Docker development is very simple, just few commands you can run the squick applicaiton.



## Quick start

```
cd {squick_project}
docker build . -t i0gan/squick_src:1.1 -f ./docker/src
docker run -it --name squick i0gan/squick_src:1.1
```
