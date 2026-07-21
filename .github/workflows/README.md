In this scenario:

`*-bootstrap-consumer` is the client's repository, which initially uses
`*-bootstrap-proxy-test` as the "public" proxy for the private df-lite
repository.

And `*-bootstrap` becomes the "newly public" version of df-lite.

The test:

- First we create this repository as a copy of bootstrap
- Then we connect the consumer to it
- Then we update this proxy to directly forwad to bootstrap
