[TruffleRuby] is a Ruby implementation using the [GraalVM].

## Requirements

<table>
  <tr>
    <th>Operating System</th>
    <th>Command</th>
  </tr>

  <tr>
    <td><a href="http://www.debian.org/">Debian</a> / <a href="http://www.ubuntu.com/">Ubuntu</a></td>
    <td>
      <pre><code>sudo apt-get install -y zlib1g-dev libssl-dev clang llvm make</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.redhat.com/">RedHat</a> / <a href="http://fedoraproject.org/">Fedora</a></td>
    <td>
      <pre><code>sudo yum install -y zlib-devel openssl-devel clang llvm make</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.archlinux.org/">Arch Linux</a></td>
    <td>
      <pre><code>sudo pacman -S zlib openssl clang llvm make</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.opensuse.org/en/">openSUSE</a></td>
    <td>
      <pre>sudo zypper install zlib-devel libopenssl-devel llvm-clang llvm make</pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.freebsd.org">FreeBSD</a></td>
    <td>
      <pre><code>sudo pkg install openssl llvm-devel</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.apple.com/osx/">macOS</a></td>
    <td>
      <pre><code>brew install openssl llvm@4</code></pre>
    </td>
  </tr>
</table>

## Install

### Linux

```bash
curl -LO https://github.com/oracle/truffleruby/releases/download/vm-1.0.0-rc2/truffleruby-1.0.0-rc2-linux-amd64.tar.gz
sudo mkdir -p /opt/rubies/
sudo tar -xzvf truffleruby-1.0.0-rc2-linux-amd64.tar.gz -C /opt/rubies/
sudo mv /opt/rubies/truffleruby-1.0.0-rc2-linux-amd64 /opt/rubies/truffleruby-1.0.0-rc2
/opt/rubies/truffleruby-1.0.0-rc2/lib/truffle/post_install_hook.sh
```

### macOS
```bash
curl -LO https://github.com/oracle/truffleruby/releases/download/vm-1.0.0-rc2/truffleruby-1.0.0-rc2-macos-amd64.tar.gz
mkdir -p ~/.rubies
tar -xzvf truffleruby-1.0.0-rc2-macos-amd64.tar.gz -C ~/.rubies
mv ~/.rubies/truffleruby-1.0.0-rc2-macos-amd64 ~/.rubies/truffleruby-1.0.0-rc2
~/.rubies/truffleruby-1.0.0-rc2/lib/truffle/post_install_hook.sh
```

[TruffleRuby]: https://github.com/oracle/truffleruby
[GraalVM]: http://www.graalvm.org/