### How do I get started writing tests?

In general, if you want to contribute code to `securedrop-client` then you'll have to write tests to ensure 100% test coverage. If you add untested code paths and run `make test` you'll see the following error message:

```
FAIL Required test coverage of 100% not reached. 
```

Here are some resources for getting started with writing tests:

* [Where our tests live](https://github.com/freedomofpress/securedrop-client/tree/master/tests)
* [Where to patch](https://docs.python.org/3/library/unittest.mock.html#where-to-patch)