If you have a question, please ask it as an [issue](https://github.com/highsource/jsonix/issues) and label as a [question](https://github.com/highsource/jsonix/issues?q=is%3Aissue+label%3Aquestion).  
Alternatively, ask a question on [Stack Overflow](http://stackoverflow.com/) using the tag [`jsonix`](http://stackoverflow.com/questions/tagged/jsonix).

If you've encountered a bug, please [file an issue](https://github.com/highsource/jsonix/issues).

Please provide a minimal reproducible example. A minimal reproducible example must include your Jsonix mappings, the data you're trying to unmarshal or to marshal (XML or JSON samples) and a (preferrably) [nodeunit](https://github.com/caolan/nodeunit) test.

The better your report is, the faster the issue will be resolved.

The best way is actually to commit your minimal reproducible example in [`jsonix-support`](https://github.com/highsource/jsonix-support) in a subdirectory like `f/foobar` (example: [`w/wms`](https://github.com/highsource/jsonix-support/tree/master/w/wms)). Ideally, `npm install` and `npm test` should reproduce the issue you're reporting.

Please do not commit your whole project which integrates Jsonix. It takes too much effort to dive into your project, understand and execute your build and debug to the place where suspected Jsonix bug is.