One of the most beautiful things about `node` is that if it's installed properly, it automatically adds your current package's `node_modules/.bin` directory to your path.

If you try to run `bolt` and you get something like this:

```
myproject $ bolt dev-server
command not found: bolt
```

Have no fear, this is an easy fix.

The quick and "dirty" option is to put this in your configuration file for whatever shell you're using (`.zshrc`, `.bash_profile`):

`export PATH="$(npm bin):$PATH"`

This will add the `npm bin` for the project you're in when trying to execute the command to your `PATH` (`nvm` and `node` do this by default if your node `bin` is a directory that doesn't require `sudo`).

Now you should be able to run:

```
myproject $ bolt
```

and get the output of the available commands.