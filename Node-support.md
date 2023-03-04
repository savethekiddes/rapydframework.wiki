## About Webpack
To actually allow a complete developer experience, RapydFramework uses Webpack to bundle your Node modules inside a browser executable.

A "package.json" file is generated automatically on the "--init" argument. An actual "webpack.config.js" file isn't generated because
everything that RapydFramework is concered about is handled directly in the main Python script.

Some stuff to remember about this implementation:

- Webpack is used only for JS bundling and its minification. SASS compilation is handled directly by the individual compiler itself
- Webpack will be (very likely) replaced by another bundler, considering its comical slowness