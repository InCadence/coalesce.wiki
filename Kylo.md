## Starting in Docker

1. /src/Coalesce.NiFi/kylo_docker
1. docker build -t kylo .
1. docker network create estest
1. winpty docker run -it -p 8400:8400 -p 8079:8079 --name kylo --net estest kylo bash
1. http://localhost:8079/nifi/
1. http://localhost:8400 (username: dladmin password: thinkbig)
