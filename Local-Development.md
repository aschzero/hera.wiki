# Building

You will need an installation of Docker and `make` to build Hera and its dependencies.

The [Makefile](https://github.com/aschaper/hera/blob/master/Makefile) defines several commands that you can run for building and testing.

## Build Process

The entire build process can be executed by running `make build` (or just `make`) and does the following:

1. Builds a golang image with the necessary go environment and dependencies for compiling and testing
2. Runs a temporary container (a.k.a: "build container") based on the golang image and compiles the go binary within the container
3. Places the result binary into a `dist` directory at the root of the project
4. Builds a new Hera image with the new binary included
5. Tags the Hera image with version defined in the `VERSION` file at the root of the project

You should see output similar to the following:

```
$ make build

docker build -t hera-build -f build.Dockerfile .
Sending build context to Docker daemon  8.105MB
Step 1/7 : FROM golang:1.10.2-alpine3.7
 ---> 05fe62871090
Step 2/7 : RUN apk update && apk add git

... # truncated

Step 8/9 : COPY dist/hera /usr/bin/hera
 ---> Using cache
 ---> ff76cb7508fc
Step 9/9 : ENTRYPOINT ["/init"]
 ---> Using cache
 ---> 72a1c6851f1e
Successfully built 72a1c6851f1e
Successfully tagged hera:0.1.0
```

## Testing

Prerequisites:
  * A prior build via `make`

Run `make test` to run the unit tests in a build container.

```
$ make test

docker run --rm -it hera-build go test -v
=== RUN   TestVerifyCertificate
--- PASS: TestVerifyCertificate (0.00s)
=== RUN   TestVerifyLabels
--- PASS: TestVerifyLabels (0.00s)
=== RUN   TestPrepareService
--- PASS: TestPrepareService (0.00s)
=== RUN   TestGenerateConfigFile
--- PASS: TestGenerateConfigFile (0.00s)
=== RUN   TestGenerateRunFile
--- PASS: TestGenerateRunFile (0.00s)
PASS
ok  	_/hera	0.007s
```

## Running Hera

Prerequisites:
  * A Docker network named `hera` (see [Create a Network](https://github.com/aschaper/hera#create-a-network))
  * A valid Cloudflare certificate located in the `.cloudflare` directory at the root of the project (see [Obtain a Certificate](https://github.com/aschaper/hera#obtain-a-certificate))

Run `make run` to start a Hera container with preconfigured mounted volumes and a network.

```
$ make run

docker run --rm --name=hera --network=hera -v /var/run/docker.sock:/var/run/docker.sock -v /Users/username/development/hera/.cloudflared:/root/.cloudflared hera:`cat VERSION`
[s6-init] making user provided files available at /var/run/s6/etc...exited 0.
[s6-init] ensuring user provided files have correct perms...exited 0.
[fix-attrs.d] applying ownership & permissions fixes...
[fix-attrs.d] 01-log-permissions: applying...
[fix-attrs.d] 01-log-permissions: exited 0.
[fix-attrs.d] done.
[cont-init.d] executing container initialization scripts...
[cont-init.d] 01-setup-logs: executing...
[cont-init.d] 01-setup-logs: exited 0.
[cont-init.d] done.
[services.d] starting services
[services.d] done.
[INFO] Hera v0.1.1 has started
[INFO] Hera is listening
```

## Create a Tunnel

Prerequisites:
  * A Docker network named `hera` (see [Create a Network](https://github.com/aschaper/hera#create-a-network))
  * A valid Cloudflare certificate located in the `.cloudflare` directory at the root of the project (see [Obtain a Certificate](https://github.com/aschaper/hera#obtain-a-certificate))
  * A supplied `HOSTNAME` environment variable with which the root domain matches the domain configured in your certificate (i.e.: matches `*.domain.com`)

Run `HOSTNAME=a.host.com make tunnel` to quickly create a tunnel for testing purposes. This runs a minimal nginx container with preconfigured labels and a network.

```
$ HOSTNAME=my.domain.com make tunnel

docker run --rm --label hera.hostname=my.domain.com --label hera.port=80 --network=hera nginx
```