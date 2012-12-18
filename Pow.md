chruby can be used with [pow] to select a specific Ruby per project,
or system-wide.

## System wide

To set a default Ruby for all pow apps, puts the following in
`~/.powconfig`.

### ~/.powconfig

    source /usr/local/share/chruby/chruby.sh
    RUBIES=(~/.rubies/*)
    chruby 1.9

Adjust the paths to match your install. This assumes that you have
installed a ruby that matches `*1.9*`.

## Per app

To set a Ruby for a single application put the following in `.powrc` or
`.powenv` in your applications root directory. See [Choosing the Right
Environment Script](http://pow.cx/manual.html#section_2.2.1) in the pow
manual for details on which file to use.

### .powrc or .powenv

    source /usr/local/share/chruby/chruby.sh
    RUBIES=(~/.rubies/*)
    chruby 1.9

Adjust the paths to match your install. This assumes that you have
installed a ruby that matches `*1.9*`.

[pow]: http://pow.cx
