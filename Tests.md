# Running the test suite

The test suite currently requires a [Mongo 4.0 compatible server](https://www.mongodb.com/). If you have Docker handy, a `docker-compose.yml` is included to help get you started quickly.

```bash

# start the compose stack, providing a local mongo server
docker-compose up -d

# install grift (https://github.com/markbates/grift)
go get github.com/markbates/grift

# run the test suite via grift
grift test

# tear down the compose stack, removing the local mongo server
docker-compose down

# run the test suite, bypassing tests that require a database
MONGOID_TEST_DB=0 grift test
```



# How to write tests

The tests are currently written using [Ginkgo](https://github.com/onsi/ginkgo/).

Under the hood, `grift test` really just runs some variation of `go run github.com/onsi/ginkgo/ginkgo -r`.

