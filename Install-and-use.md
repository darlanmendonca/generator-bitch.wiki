
<!-- Tools and frameworks:
- jQuery (2x)
- Angular.js
- Bootstrap
- Foundation -->

### Requirements
This generator, is a yeoman generator, and require following modules:

- yo
- gulp
- bower

To install these:
```sh
npm i -g yo gulp bower
```

### Install and use

First install this module as global
```sh
npm i -g generator-bitch
```

And to use, go to a empty folder, where you want generate project, and run:
```sh
yo bitch
```
or
```sh
yo bitch nameProject
```


###  Start

Only in the first time, run tasks vendorJS and vendorCSS to bundle vendors. After all, when you install dependencies with bower --save..., this tasks will run automatically.

```gulp vendorJS vendorCSS```

And finally, to start project in development environment, use default task of Gulp, just run in terminal:

```sh
gulp
```

If you use client too, you can pass a flag to gulp, to open automatically on your Google Chrome (editable on gulpfile), running:

```sh
gulp --open
```