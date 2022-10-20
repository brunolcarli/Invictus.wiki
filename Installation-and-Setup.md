This section explains the basics to download and install the service to run as you will, collect and store your own data, modify the service as you need and wish, anyway, here goes the setup process (its pretty simple).

> NOTE: This guide is based on Unix systems (Linux/MacOS)

## Dependencies

- Git
- Python3
- Python pip
- python virtualenv

## Download

Clone this project repository on a path of your choice.

```bash
$ git clone https://github.com/brunolcarli/Invictus.git
$ cd Invictus/
```

Make sure to create a new python virtualenv, feel free to use the method of your choice, in this example I'll be using *virtualenvwrapper*

```bash
$ mkvirtualenv invictus
$ workon invictus
```

Edit if necessary the [env_template file](https://github.com/brunolcarli/Invictus/blob/master/invictus/environment/dev_template) for your needs and export its environment references:

```bash
$ (invictus) source invictus/environment/dev_template
```

Install requirements from makefile shortcut:

```
$ (invictus) make install
```

Execute the database migrations to initialise database tables:

```bash
$ (invictus) make migrate
```

## Running the webserver

To execute the service webserver run the following Makefile shortcut command:

```bash
$ (invictus) make run
```

The service should be available at `localhost:9898`, you may check the API queries on the playground over `localhost:9898/graphql/`.

## Running the crawlers

The crawlers are daemon processes that run on a background loop. They request data from Ogame API and Ogame Forum from time to time, process the data and store it on the database. The daemons can be initialised by a django management command (there is a shortcut on Makefile).

To start the API crawler:

```bash
$ (invictus) make crawl_ogame
```

To start the forum crawler:

```bash
$ (invictus) make crawl_combat_reports
```


## Running all together

The following command will run the requirements installation, the database migrations and all three components (webserver and both crawlers) at once in separated threads:

```bash
$ (invictus) make pipe
```
