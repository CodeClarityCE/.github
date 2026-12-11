# syntax=docker/dockerfile:1

# Same base images as the plugin Dockerfiles.
FROM golang:1.27.5-alpine@sha256:116c17d8c68fa18fe4d06e6701246279c4640780f2b45d91282fa33b3bc8e3b1 AS plugin-build
WORKDIR /src
COPY . .
RUN go build -o plugin

FROM alpine:3.24.2@sha256:294b683cb724975bec92580e1e685676bd4b50bda910ddb8c51d4cabeaec77e6 AS plugin
WORKDIR /app
COPY --from=plugin-build /src/plugin /src/config.json ./
ENTRYPOINT ["./plugin"]
