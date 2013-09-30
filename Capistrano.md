chruby can be used with [Capistrano] to select a specific Ruby when deploying.

## Capfile / deploy.rb

    default_run_options[:shell] = '/bin/bash'
    set :ruby_version, "1.9.3-p327"
    set :chruby_config, "/etc/profile.d/chruby.sh"
    set :set_ruby_cmd, "source #{chruby_config} && chruby #{ruby_version}"
    set(:bundle_cmd) {
      "#{set_ruby_cmd} && exec bundle"
    }

## Alternative

If `chruby-exec` is in your server's PATH (and if it's not, why isn't it?), the following solution will work, too:

```
set :ruby_version,  "2.0"
set :bundle_cmd,    "chruby-exec #{ruby_version} -- bundle"
```

[Capistrano]: http://capistranorb.com/