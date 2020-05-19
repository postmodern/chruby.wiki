[TruffleRuby] is a Ruby implementation using the [GraalVM].

## Requirements

See [TruffleRuby Dependencies].
## Install

See the [TruffleRuby Standalone Distribution] installation instructions for an up-to-date installation guide. The following shows installing TruffleRuby in a location that chruby will automatically detect.

### First, Pick a Version to Install
Export an environment variable to select the TruffleRuby version to install. Check the [TruffleRuby Releases] for the latest version.

```bash
export TRUFFLERUBY_VERSION=<desired_version>
```

### Choose Linux or macOS

#### Linux

```bash
curl -LO https://github.com/oracle/truffleruby/releases/download/vm-$TRUFFLERUBY_VERSION/truffleruby-$TRUFFLERUBY_VERSION-linux-amd64.tar.gz
sudo mkdir -p /opt/rubies/
sudo tar -xzvf truffleruby-$TRUFFLERUBY_VERSION-linux-amd64.tar.gz -C /opt/rubies/
sudo mv /opt/rubies/truffleruby-$TRUFFLERUBY_VERSION-linux-amd64 /opt/rubies/truffleruby-$TRUFFLERUBY_VERSION
/opt/rubies/truffleruby-$TRUFFLERUBY_VERSION/lib/truffle/post_install_hook.sh
```

#### macOS
```bash
curl -LO https://github.com/oracle/truffleruby/releases/download/vm-$TRUFFLERUBY_VERSION/truffleruby-$TRUFFLERUBY_VERSION-macos-amd64.tar.gz
mkdir -p ~/.rubies
tar -xzvf truffleruby-$TRUFFLERUBY_VERSION-macos-amd64.tar.gz -C ~/.rubies
mv ~/.rubies/truffleruby-$TRUFFLERUBY_VERSION-macos-amd64 ~/.rubies/truffleruby-$TRUFFLERUBY_VERSION
~/.rubies/truffleruby-$TRUFFLERUBY_VERSION/lib/truffle/post_install_hook.sh
```

### Use TruffleRuby

Restart your shell or source `chruby.sh` and switch Rubies to TruffleRuby.

```bash
chruby truffleruby
ruby -v #=> truffleruby ...
```

[TruffleRuby]: https://github.com/oracle/truffleruby
[GraalVM]: http://www.graalvm.org/
[TruffleRuby Dependencies]: https://github.com/oracle/truffleruby/blob/master/README.md#dependencies
[TruffleRuby Releases]: https://github.com/oracle/truffleruby/releases
[TruffleRuby Standalone Distribution]: https://github.com/oracle/truffleruby/blob/master/doc/user/standalone-distribution.md
