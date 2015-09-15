One of the most beautiful things about `node` is that if it's installed properly, it automatically adds your current package's `node_modules/.bin` directory to your path.

If you try to run `bolt` and you get something like this:

```
myproject $ bolt dev-server
command not found: bolt
```

then your `node` installation isn't setup to truly leverage this awesome feature of `node`. That means you also can't do this with dependencies such as `eslint`, `webpack` or `gulp`.

Have no fear, this is an easy fix. There are 3 options that I'd recommend:

- Quick & Dirty update of your `PATH`
- Change `npm`'s default directory
- Use `nvm`

## Quick & Dirty

The quick and "dirty" option is to put this in your configuration file for whatever shell you're using (`.zshrc`, `.bash_profile`):

`export PATH="$(npm bin):$PATH"`

This will add the `npm bin` for the project you're in when trying to execute the command to your `PATH` (`nvm` and `node` do this by default if your node `bin` is a directory that doesn't require `sudo`).

Now you should be able to run:

```
myproject $ bolt
```

and get the output of the available commands.

## Change `npm`'s default directory

You can find instructions on how to do this on [npmjs.com, here.](https://docs.npmjs.com/getting-started/fixing-npm-permissions#option-2-change-npm-s-default-directory-to-another-directory).

## Use `nvm`

`nvm` installs into your `~` directory, which doesn't need `sudo` and your `npm bin` will be in `nvm`, so your `node_modules/.bin` should be made available through this option as well.

If you already have `node` installed, you'll need to [remove it first](http://hungred.com/how-to/completely-removing-nodejs-npm/). **anything you installed with `npm install -g` will be blown away, so you'll need to reinstall it that way if you plan on using it, but it's a good idea to just use them the same way you use `bolt`, as a local dependency.**

Then you can install through the [instructions found here](https://github.com/creationix/nvm#install-script).

**A few people who are using `zsh` with `oh-my-zsh` have run into problems even after installing `nvm` with the command not being found, in which case, use suggestion #1.**