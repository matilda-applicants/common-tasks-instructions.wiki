# Why?

When you push a commit to the `master` branch, our Continuous Integration system will receive a notification and it will run some tests against your commit. This is done within a Docker container, and that container runs from the image defined on your repository's `Dockerfile`. Thus, it's important to have there a `Dockerfile` that defines an image that can properly run your application.

# Do I need to know Docker to solve a task here?

No, at least for most common configurations. We'll publish here a few `Dockerfile`s here that you can use depending on the stack you are using. If you don't find one for your stack and have problems defining one that works for you, let's us know and we can help with that.

# Can I use a custom `Dockerfile`?

Absolutely. Just keep in mind to choose a lean images a base and consider good practices so the final image is not too heavy.

# Example `Dockerfile`s per platform

So, if your platform is here, you can just copy the code to a file named `Dockerfile` (casing is important) on the root of your repository (location also important).

If you have `docker` installed, you can test your image with the following commands:

```shell
# build the image
docker build -t some-tag:some-version .

# run a container from your image
docker run --rm -e PORT=3000 -p 3000:3000 -ti some-tag:some-version
```

The last command will run a container from your image, entirely removing the container (`--rm`) after it finishes, passing the `PORT` environment variable with value `3000` (`-e PORT=3000`; you can pass additional environment variables by adding additional `-e` arguments with other `NAME=VALUE` value), mapping your machine's port 3000 to the container port 3000 (`-p 3000:3000`, so you can see your container's exposed port when you request `http://localhost:3000` on your machine) and making the container able to listen to your keyboard (`-ti`) so you can, for example, `Ctrl+C` it to finish its execution (normally needed to close a running server in foreground, for example).

## Node.js

```Dockerfile
# Most up to date Node.js version (14) from alpine lightweight image.
# You can change it to 
# FROM node:lts-alpine # for Node.js 12
# FROM node:10-alpine3.10 # for Node.js 10
# or any other listed here https://hub.docker.com/_/node/
FROM node:current-alpine

# Directory inside the container where your app code will live.
# You probably won't need to change this
WORKDIR /usr/src/app

# This will export the PORT environment variable to your application.
# It has 12345 as a default value, but when running the container we might pass
# any other port. You shouldn't change this unless you really know what you are doing.
ENV PORT 12345

# Avoid changing this too; it will expose the port so
# other containers can connect to your app.
EXPOSE $PORT

# Copy just the needed files to install your dependencies.
# This is an optimization since these files change very little,
# so by copying just these files initially we'll be able to
# "cache" the layer that creates the node_modules, greatly increasing
# the speed of your build.
# If you are using `yarn` you might want to change this to
# COPY package.json yarn.lock ./
COPY package.json package-lock.json ./

# Now install dependencies. If you want to use yarn, change to
# RUN yarn
RUN npm install

# Copy all the rest of the code
COPY . .

# Finally, tell the container how to run your app. Imagine you "split"
# the command you usually use with spaces and write that array. This simple one
# will work if your app starts on the `index.js` file. Other possible ways
# you might want to run our app are:
# CMD [ "npm", "run", "start" ]
# CMD [ "yarn", "start" ]
CMD [ "node", "index.js" ]
```

## Ruby on Rails

This Dockerfile assumes you created a Rails API app (`rails new --api my-app`). For a full Rails app you might need to install Node.js related system packages and/or use a bigger Linux image (instead of Alpine Linux).

```Dockerfile
# This ruby version should match with the one
# declared in your Gemfile and Gemfile.lock files
FROM ruby:2.7.1-alpine

# Minimal needed packages to add to alpine image to make Rails work
RUN apk add --no-cache build-base sqlite sqlite-dev sqlite-libs tzdata

# Port configuration. Rails will automatically use PORT env var to choose the port
ENV PORT 12345
EXPOSE $PORT

WORKDIR /usr/src/app

# Just copying these two files to install dependencies. This layer with dependencies
# will get cached, so even when app code changes, we won't need to re-create this layer
COPY Gemfile Gemfile.lock ./

RUN bundle install

# Copy the rest of the app's code
COPY . .

# Start the main process.
CMD ["rails", "server", "-b", "0.0.0.0"]
```

## Python with Django

```Dockerfile
# Assuming Python 3
FROM python:3

# Directory inside the container where your app code will live.
# You probably won't need to change this
WORKDIR /usr/src/app

# This will export the PORT environment variable to your application.
# It has 12345 as a default value, but when running the container we might pass
# any other port. You shouldn't change this unless you really know what you are doing.
ENV PORT 12345

# This will export the SUGGESTION_NUMBER environment variable to your application.
# It has 10 as a default value, but when running the container we might pass
# any other value
ENV SUGGESTION_NUMBER 10

# Avoid buffering the output from Python so
# the container shows the output in real-time
ENV PYTHONUNBUFFERED=1

# Avoid changing this too; it will expose the port so
# other containers can connect to your app.
EXPOSE $PORT

# Copy just the needed files to install your dependencies
COPY requirements.txt ./

# Now install dependencies. It's good to do this before copying the rest of the code
# so we take advantage of caching a docker layer that has the dependencies installed
# independently on whether the rest of the code changes.
RUN pip install -r requirements.txt

# Copy all the rest of the code
COPY . .

# Finally, tell the container how to run your app
# Binding to 0.0.0.0 is important so this container can receive requests from the
# network and not only from localhost (the tests will run in another container).
# Alternatively, you can configure ALLOWED_HOSTS using the HOST env variable we will
# also include when running the container
CMD python manage.py runserver 0.0.0.0:$PORT
```

## Go

```Dockerfile
# Or another version, or latest
FROM golang:1.19-alpine

# Directory inside the container where your app will live.
# You probably won't need to change this
WORKDIR /app

# This will export the PORT environment variable to your application.
# It has 12345 as a default value, but when running the container we might pass
# any other port. You shouldn't need to change this
ENV PORT 12345

# This will export the SUGGESTION_NUMBER environment variable to your application.
# It has 10 as a default value, but when running the container we might pass
# any other value
ENV SUGGESTION_NUMBER 10

# TODO: you might need to add other env variables depending on the libraries you are using
# For example, you might need to add the HOST variable to let your app answer to hosts other than localhost

# Avoid changing this; it will expose the port so
# other containers can connect to your app.
EXPOSE $PORT

# Initially copy just the files needed to get the dependencies.
# This will take advantage of caching a docker layer that has the dependencies
# installed, independently of whether the rest of the code changes.
COPY go.mod ./
COPY go.sum ./
RUN go mod download

# Now we copy the rest of the code
COPY . .

# Compiling the whole project. You probably need to change this depending on how
# you build your project. The same command you run locally should also work here
RUN go build -o main

# Command to run the project, you will probably also need to change this.
# The same command you use locally should also work here.
CMD [ "./main" ]
```