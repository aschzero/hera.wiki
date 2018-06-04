# Contributing

## Building

You will need an installation of Docker and `make` to build Hera and its dependencies.

### Build Everything

Running `make build` (or just `make`) in the root of the hera directory will do the following:

* Build and start a golang build container
* Build the Hera golang binary within the build container
* Copy the resulting binary into `/dist`
* Build the Hera image

You should see output similar to the following:

```bash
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

### Build the Go Executable

To build just the go executable, run `make buildgo`.

### Build the Hera Image

To build just the Hera image, run `make buildimage`.

### Build and Run

Build everything and start a Hera container with one command: `make dev`

## Run Hera

After a successful build, start a Hera container by running `make run`. You will most likely run into the following error:

```bash
$ make run

docker run --rm --name=hera --network=hera -v /var/run/docker.sock:/var/run/docker.sock -v /Users/andrew/development/hera/.cloudflared:/root/.cloudflared hera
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

Hera v0.1.0

 Hera is unable to run without a cloudflare certificate. To fix this issue:

 1. Ensure this container has a volume mapped to `/root/.cloudflared`
 2. Obtain a certificate by visiting https://www.cloudflare.com/a/warp
 3. Rename the certificate to `cert.pem` and move it to the volume

 See https://github.com/aschaper/hera#obtain-a-certificate for more info.

 Hera is now watching for a `cert.pem` file and will resume operation when a certificate is found.
```

You will need to obtain a Cloudflare certificate before any tunnels can be created.

* Follow the steps here: https://github.com/aschaper/hera#obtain-a-certificate
* Move the `cert.pem` file into a `.cloudflared` directory located at the top-level of the project

### Start a tunnel

A simple nginx container can be used to start and stop tunnels:

```bash
docker run \
  --network=hera \
  --label hera.address=my.domain.com \
  --label hera.port=80 \
  nginx
```