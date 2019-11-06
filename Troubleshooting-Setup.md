## Prerequisites

### XCode (MacOSX developer tools) and Homebrew are installed

```bash
$ xcode-select --install
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Node and NPM Installed

node version must be newer than 6.9 or it will stutter at the `async` usage

```bash
$ brew install node
```

### Building SCSS 

will be unable to `npm run deploy` or build without `scss` required to compile the `header.css`

```bash
$ npm install -g scss
```