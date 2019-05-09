Clone the factotum_ws repo to your development environment and change directory into the `/path/to/factotum_ws`. Ensure that you have docker installed, you can test by running `docker run hello-world`.

1. copy the env.template file and name it `.env`, adjust the lines below to match with what will work in your MySQL DB:

     `FLASK_SQL_USER="factotum_user"`

     `FLASK_SQL_PASSWORD="sqlsecretkey"`

     `FLASK_SQL_DATABSE="factotum_db"`
 

1. From command line issue the following commands which will build the docker container

    `docker build -t factotum_ws:dev . --target=dev`


2. You should now see `factotum_ws:dev` in the list of images in docker

    `docker images`

3. You can then run the server with the following command:
    `docker run --net=host -v /path/to/factotum_ws:/app factotum_ws:dev`

4. To lint the files in the container, you can run (check `lint - h` for args): 

    `docker run --net=host -v /path/to/factotum_ws:/app factotum_ws:dev lint`

5. To run the tests:

    `docker run --net=host -v /path/to/factotum_ws:/app factotum_ws:dev test`