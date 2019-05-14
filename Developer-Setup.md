## Configure editor

Install the [EditorConfig](https://editorconfig.org/) plugin to your preferred text editor.

## Configure variables

The settings for this Flask application can be set by either including a `.env` file in the root of the repository or by setting environment variables. Environment variables take precedence; if a variable is set both in a `.env` file and in the environment, the environment variable will be used.

### `.env`

A `.env` file is a collection of simple key-value pairs. It is just a text representation of environment variables. Create a copy of `env.template` and name it `.env`. Edit the variables so that, for example, the Flask app can communicate with your MySQL instance.

### Environment variables

You also have the option to use environment variables via `export` on Unix like systems or `set` on Windows systems. This is useful if you have many applications sharing the same configurations or want to avoid storing the plaintext of secrets such as SQL passwords.

## Installation

You can install this via Docker or on bare metal.

### Docker

Ensure you have Docker installed.

#### Build the image

At the root of your local repository, run
```bash
docker build -t factotum_ws:dev . --target=dev
```

* `docker build`: instantiate the Docker image building process
* `-t factotum_ws:dev`: set the image tag so that we can easily refer to the built image in the future
* `.`: since we are in the root of the repo, this tells Docker to look in the current directory for the Dockerfile, an instruction set to build the image
* `--target=dev`: the image type as specified in the Dockerfile. You can also specify `prod` and in the future `test`.

You'll need to rerun this anytime the requirements change.

#### Run the image

At the root of your local repository, run
```bash
docker run --rm --net=host -p 5000:5000 -v"$(pwd)":/app factotum_ws:dev
```

* `docker build`: instantiate the Docker image running process
* `--rm`: remove the newly created Docker container after running it. There's no need to keep it around since it is stateless.
* `--net=host`: bind the Docker image network interface to the hosts interface. This removes the need to forward ports and allows you to access the server as if it were run as bare metal.
* `-p 5000:5000`: forward port 5000 on the host to port 5000 on the Docker container. This is not typically needed, but if `--net=host` silently fails this is a good fallback. 
* `-v"$(pwd)":/app`: mount the repo so that the Docker container can access the files. Use an absolute path to the local repository instead of `"$(pwd)"` if you plan on running this command in a different directory.
* `factotum_ws:dev`: the image to run

This is quite verbose and as a developer you'll be calling it a lot. It might be a good idea to set it as an alias and mount an absolute path.

### Bare metal

Ensure you have Python 3, NPM, and Node.js installed.

#### Set up the virtual environment

At the root of your local repository, run
```bash
python3 -m venv .venv 
```

In order to activate this virtual environment, run
```bash
source ./.venv/bin/activate
```

To exit the virtual environment when you are done working on this project, run
```bash
deactivate
```

#### Instal Python requirements

At the root of your local repository, run
```bash
pip install -r requirements/dev.txt
```

#### Instal Node.js

We use some Node.js packages to lint the HTML/CSS/JS files we make.

Go into the requirements folder
```bash
cd requirements
```

and then run
```bash
npm i
```

## Using `manage.py`

### Run the server

At the root of your local repository, run...

#### Docker

```bash
docker run --rm --net=host -p 5000:5000 -v"$(pwd)":/app factotum_ws:dev runserver
```

#### Bare metal

```bash
python manage.py runserver
```

### Run the tests

At the root of your local repository, run...

#### Docker

```bash
docker run --rm --net=host -p 5000:5000 -v"$(pwd)":/app factotum_ws:dev test
```

#### Bare metal

```bash
python manage.py test
```

### Run the linter

You may have noticed that tests include linting checks. If linting errors occur, the tests will fail. In addition to just linters, opinionated stylistic code formatters are included. They will rewrite your code to conform to our style guidelines. This must be done or tests will fail.

At the root of your local repository, run...

#### Docker

```bash
docker run --rm --net=host -p 5000:5000 -v"$(pwd)":/app factotum_ws:dev lint
```

#### Bare metal

```bash
python manage.py lint
```

### Manual

More advanced options are available for some of these commands.

At the root of your local repository, run...

#### Docker

```bash
docker run --rm --net=host -p 5000:5000 -v"$(pwd)":/app factotum_ws:dev -h
docker run --rm --net=host -p 5000:5000 -v"$(pwd)":/app factotum_ws:dev test -h
docker run --rm --net=host -p 5000:5000 -v"$(pwd)":/app factotum_ws:dev lint -h
```

#### Bare metal

```
python manage.py -h
python manage.py test -h
python manage.py lint -h
```