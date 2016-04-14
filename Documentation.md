All documentation regarding the software can be found on [github.io](http://nbezembinder1.github.io/dialog/docs/index.html). If you want to learn more about the apps or libraries, check the [tutorials](/nbezembinder1/nbezembinder1.github.io/wiki/Tutorials), [examples](/nbezembinder1/nbezembinder1.github.io/wiki/Examples) or [libraries](/nbezembinder1/nbezembinder1.github.io/wiki/Libraries) wiki.

To generate documentation for the JavaScript code, [JSDoc](http://usejsdoc.org) is used. JSDoc is a markup language used to annotate JavaScript source code files. By writing comments in the code, HTML or RTF documentation can be generated.

To generate the HTML documentation yourself, install the latest version available on NPM:

```
npm install jsdoc
```

Clone this repository and in the root folder run the following command:

```
./node_modules/.bin/jsdoc -r ./dialog/libs/
```

By default, the generated documentation can be found in the directory `out`.