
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

After install dependencies (with npm and/or bower), running your project using default task on Gulp, running:

```sh
gulp
```

If you use client too, you can pass a flag to gulp, to open automatically on your Google Chrome (editable on gulpfile), running:

```sh
gulp --open
```