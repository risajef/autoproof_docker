# Autoproof docker

These are the Dockerfiles for creating the docker images found on https://hub.docker.com/repository/docker/risajef/autoproof

There is a Dockerfile for creating a version for void-safe Eiffel and one without. The base library is precompiled appropriately.

## Build from source

The build fetches a pinned revision of [CI-CSE/reif](https://github.com/CI-CSE/reif),
builds the Linux x86-64 batch compiler, and puts the matching Eiffel base-library
precompile under `/precomp/EIFGENs`. Override the source commit with
`--build-arg REIF_REVISION=<commit>`.

```sh
docker build -f Dockerfile -t autoproof:local .
docker build -f Dockerfile-safe -t autoproof:safe .
docker build -f Dockerfile --target browser -t autoproof:browser .
docker build -f Dockerfile-safe --target browser -t autoproof:safe-browser .
docker build -f Dockerfile --target browser-aot -t autoproof:browser-aot .
docker build -f Dockerfile-safe --target browser-aot -t autoproof:safe-browser-aot .
```

Use `/library/base/base.ecf` with the non-void-safe image and
`/library/base/base-safe.ecf` with the void-safe image. The browser targets
omit the IDE and sample projects and use ReadyToRun Boogie with an app-local .NET runtime.

The experimental `browser-aot` target uses Native AOT Boogie with its statically
linked SMTLib prover and the Z3 binary from the image.
