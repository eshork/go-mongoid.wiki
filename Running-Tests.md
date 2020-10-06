# How to run the test suite

The test suite currently requires a [Mongo 4.0 compatible server](https://www.mongodb.com/). If you have Docker handy, a `docker-compose.yml` is included.

```bash
# start a local mongo server
docker-compose up -d

# install grift (https://github.com/markbates/grift)
go get github.com/markbates/grift

# run the test suite via grift
grift test
```