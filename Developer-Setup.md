You can use the ["full" Docker composition](https://github.com/HumanExposure/factotum/wiki/Factotum-Docker) to get setup easily. Otherwise, read on to learn how to set up this environment on your bare-metal environment. You should configure your editor whether using Docker or not.

## Configure editor

Install the [EditorConfig](https://editorconfig.org/) plugin to your preferred text editor.

## Configure variables

The settings for this Flask application can be set by either including a `.env` file in the root of the repository or by setting environment variables. Environment variables take precedence; if a variable is set both in a `.env` file and in the environment, the environment variable will be used.

### `.env`

A `.env` file is a collection of simple key-value pairs. It is just a text representation of environment variables. Create a copy of `env.template` and name it `.env`. Edit the variables so that, for example, the Flask app can communicate with your MySQL instance.

### Environment variables

You also have the option to use environment variables via `export` on Unix like systems or `set` on Windows systems. This is useful if you have many applications sharing the same configurations or want to avoid storing the plaintext of secrets such as SQL passwords.

## System requirements

Ensure you have Python 3, NPM, and Node.js installed.

## Set up the virtual environment

At the root of your local repository, run...
```bash
python3 -m venv .venv 
```

In order to activate this virtual environment, run...
```bash
source ./.venv/bin/activate
```

To exit the virtual environment when you are done working on this project, run...
```bash
deactivate
```

## Install Python requirements

At the root of your local repository, run...
```bash
pip install -r requirements/dev.txt
```

## Install Node.js modules

We use some Node.js packages to lint the HTML/CSS/JS files we make.

Go into the "requirements" folder...
```bash
cd requirements
```

and then run...
```bash
npm i
```

## Using `manage.py`

### Run the server

At the root of your local repository, run...
```bash
python manage.py runserver
```

### Run the tests

At the root of your local repository, run...
```bash
python manage.py test
```

### Run the linter

You may have noticed that tests include linting checks. If linting errors occur, the tests will fail. In addition to just linters, opinionated stylistic code formatters are included. They will rewrite your code to conform to our style guidelines. This must be done or tests will fail.

At the root of your local repository, run...
```bash
python manage.py lint
```

### Manual

More advanced options are available for some of these commands.

At the root of your local repository, run...
```bash
python manage.py -h
python manage.py test -h
python manage.py lint -h
```