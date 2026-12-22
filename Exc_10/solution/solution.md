For this exercise I changed two files, docker-compose.yml and Dockerfile.

In the compose file I added two services, postgres and ordersystem. Both are in the same network, so the app can reach the database by its service name (DB_HOST is postgres). I published port 3000 for the app and 5555 for the database. The data is stored in a named volume, so it is still there after the containers are removed.

I also added a healthcheck to postgres, and the ordersystem waits until it is healthy. Otherwise the app starts too early and exits. I added -h localhost to the check, because on the first start postgres runs a temporary server that could already count as ready.

The Dockerfile has two stages. The first one builds the Go app with the given script and the second one only contains the finished binary, so the image stays small.

Run docker compose up --build in the skeleton folder, because the build needs the source code from there.
