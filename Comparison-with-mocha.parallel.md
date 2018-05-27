[mocha.parallel](https://github.com/danielstjules/mocha.parallel) is a tool which allows you to run `mocha` tests in parallel. Actually, there's much more difference between `mocha-parallel-tests` and `mocha.parallel`: internally `mocha.parallel` is more like a tool which is trying to mimic `mocha` API while `mocha-parallel-tests` is more like a wrapper on top of `mocha` which is running all tests in subprocesses.

## API

This is one of the primary differences between these two. `mocha.parallel` requires you to use its API which mimics `mocha` to run tests while `mocha-parallel-tests` is just a parallel tests runner which ideally doesn't require you to change your tests written for `mocha`: you can just run them with `mocha-parallel-tests`.

When you're using `mocha.parallel` you write tests in a bit different way than with `mocha` although the API looks quite similar:

```javascript
var parallel = require('mocha.parallel');

parallel('delays', function() {
  it('test1', function(done) {
    setTimeout(done, 500);
  });

  it('test2', function(done) {
    setTimeout(done, 500);
  });

  it('test3', function() {
    return Promise.delay(500);
  });
});
```

The pros are you can see what's happening in "parallel". The cons: your test is specific to `mocha.parallel` only and its limitations because `mocha.parallel` has nothing in common with `mocha` and is not using its API even although `mocha` is defined as its peerDependency. Actually, `mocha.parallel` API gives you a really small subset of `mocha` APIs.

With `mocha-parallel-tests` your tests are ordinary `mocha` tests and you don't need to import something specific. The only thing which you should keep in mind is that your test spec files are executed at the same time each in its own process. Also `mocha-parallel-tests` is heavily using `mocha` APIs and is literally extending it, not re-implementing.

> `mocha-parallel-tests`: ★★★<br>`mocha.parallel`: ★☆☆

## Running tests
* processes

## Mocha API compatibility

## Mocha CLI compatibility
* no mocha
* 

## Performance