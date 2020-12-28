# Running the test suite

Running all available tests will include tests that need to read and write data from a [Mongo 4.0 compatible server](https://www.mongodb.com/). If you have Docker handy, a `docker-compose.yml` is included to help get you started quickly.

```bash

# start the compose stack, thus providing a local mongo server
docker-compose up -d

# install grift (https://github.com/markbates/grift)
go get github.com/markbates/grift

# run the test suite via grift
grift test

# tear down the compose stack when you're done
docker-compose down

# tests that require a MongoDB server can be skipped by setting the MONGOID_TEST_DB env var to 0
# be aware that this will skip many critical tests
MONGOID_TEST_DB=0 grift test
```



# How to write tests

The tests are currently written using [Ginkgo](https://github.com/onsi/ginkgo/).

Under the hood, `grift test` (and the variants) really just runs some variation of `go run github.com/onsi/ginkgo/ginkgo -r`. You can refer to [grifts/grifts.go](https://github.com/eshork/go-mongoid/blob/master/grifts/grifts.go) for the exact command lines.

