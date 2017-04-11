# Project Setup

## Install Heroku Cli

Varies depending on OS.

## Virtual Env

```
virtualenv venv
source venv/bin/activate
```

## Install postgresql and libpq-dev

Varies depending on OS.

These are required because Heroku uses postgres.

## Install pip Deps

```
pip install -r requirements.txt
```

## Setting the APP_URL

In social/settings.py set the APP_URL field to be the url of the service you are running this app under.

## Run the app

```
heroku local web
```