# task 1 
history 
    1  docker --version
    2  docker pull nginx
    3  docker run -d --name cont1 nginx
    4  docker ps -a
    5  docker stop 51c9a5a5d321
    6  docker rm 51c9a5a5d321
    7  history

    # task 2 
    history 
    8  mkdir docker-test
    9  cd docker-test/
   10  nano index.html
   11  nano dockerfile
   12  cd ..
   13  mv docker-test student-website
   14  ls
   15  cd student-website/
   16  ls
   17  docker build -t student-website:v1 .
   18  docker image
   19  docker images
   20  docker run -d -p 8080:80 --name student-container studentwebsite:v1
   21  docker run -d -p 8080:80 --name student-container student-website:v1
   22  docker ps
   23  cat dockerfile

   # task 3 
   history
    25  docker network create student-network
   26  docker network ls
   27  docker volume create student-data
   28  docker volume ls
   29  docker run -d  --name container1 --network student-network ubuntu:latest
   30  docker run -d --name container2 --network student-network ubuntu:latest
   31  docker ps
   32  docker ps -a
   33  docker run -d --name container2 --network student-network ubuntu:latest
   34  docker ps
   35  history
   36  docker network inspect student-network
   37  docker network connect student-network container1
   38* docker network inspect student-network
   39  docker network connect student-network container2
   40  history
   41  docker ps
   42  docker ps -a

   # task 4 
   history 

    3  docker --version
    4  sudo su
    5  mkdir three-tier-app
    6  cd three-tier-app /
    7  cd three-tier-app/
    8  exit
    9  mkdir backend
   10  cd backend/
   11  nano app.js
   12  nano package.json
   13  nano dockerfile
   14  cd ..
   15  mkdir nginx
   16  cd nginx/
   17  nano default.conf
   18  cd ..
   19  nano docker-compose.yml
   20  ls
   21  docker compose -f docker-compose.yml up -d
   22  docker compose up -d
   23  docker compose --version
   24  history
   ~Dockerfile inside backend 
   FROM: node:18
   WORKDIR: /app
   COPY: package.json .
   RUN: npm install
   COPY: . .
   EXPOSE: 3000
   CMD:["node","app.js"]

 # task 5 

 45 mkdir multistage-demo
46 cd multistage-demo
47 nano app.js
48 nano package.json
49 nano Dockerfile.single
50 docker build -t single-app -f Dockerfile.single .
51 docker images
52 nano Dockerfile
53 docker build -t multistage-app .
54 docker images
