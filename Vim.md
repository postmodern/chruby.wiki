In order to use chruby from the `!sh` shell, you need to change vim's shell:

    set shell=$SHELL\ -l

This will cause vim to spawn a login shell, which will load chruby.

## Auto-Switching

If you have `auto.sh` loaded, you can `cd` into a project with a `.ruby-version` file and invoke the editor from the command-line. This will cause the editor to inherit the environment variables setup by chruby.