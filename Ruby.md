CRuby or MRI (Matz's Ruby Implementation), is the defacto [Ruby] and sets the standards for other Ruby implementations.

## Requirements

<table>
  <tr>
    <th>Operating System</th>
    <th>Command</th>
  </tr>

  <tr>
    <td><a href="https://www.debian.org/">Debian</a> / <a href="http://www.ubuntu.com/">Ubuntu</a></td>
    <td>
      <pre><code>sudo apt-get install -y build-essential bison zlib1g-dev libyaml-dev libssl-dev libgdbm-dev libreadline-dev libffi-dev</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.redhat.com/">RedHat</a> / <a href="https://getfedora.org/">Fedora</a></td>
    <td>
      <pre><code>sudo dnf install -y gcc automake bison zlib-devel libyaml-devel openssl-devel gdbm-devel readline-devel libffi-devel</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.opensuse.org/en/">openSUSE</a></td>
    <td>
      <pre>sudo zypper install gcc automake bison gdbm-devel libffi-devel libyaml-devel openssl-devel readline-devel zlib-devel</pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.archlinux.org">Arch Linux</a></td>
    <td>
      <pre><code>sudo pacman -S gcc make bison zlib openssl readline libyaml gdbm libffi</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.freebsd.org">FreeBSD</a></td>
    <td>
      <pre><code>sudo pkg install bison gdbm libffi libyaml openssl readline</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.netbsd.org">NetBSD</a></td>
    <td>
      <pre><code>sudo pkgin -y install bison gdbm libffi libyaml openssl readline</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.apple.com/osx/">macOS</a></td>
    <td>
      <ul>
        <li>Install <a href="http://brew.sh/">Homebrew</a></li>
      </ul>
      <pre><code>brew install automake bison openssl readline libyaml gdbm libffi</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.alpinelinux.org">Alpine Linux</a></td>
    <td>
      <pre><code>sudo apk add gcc g++ make linux-headers zlib-dev gdbm-dev openssl-dev readline-dev</code></pre>
    </td>
  </tr>

</table>

## Installation

**Note:** MRI requires [OpenSSL] >= 1.0.1.

    wget https://cache.ruby-lang.org/pub/ruby/2.5/ruby-2.5.1.tar.bz2
    tar -xjvf ruby-2.5.1.tar.bz2
    cd ruby-2.5.1
    ./configure --prefix=/opt/rubies/ruby-2.5.1
    make
    sudo make install

**Note:** macOS users must [update their OpenSSL CA cert bundle](https://github.com/raggi/openssl-osx-ca#readme) and properly set `./configure --with-opt-dir` to compile against Homebrew's libraries:

    curl --remote-name https://cache.ruby-lang.org/pub/ruby/2.5/ruby-2.5.1.tar.bz2
    tar -xjvf ruby-2.5.1.tar.bz2
    cd ruby-2.5.1
    ./configure --prefix="$HOME/.rubies/ruby-2.5.1" --with-opt-dir="$(brew --prefix openssl):$(brew --prefix readline):$(brew --prefix libyaml):$(brew --prefix gdbm):$(brew --prefix libffi)"
    make -j2
    make install

[Ruby]: https://www.ruby-lang.org/
[GCC]: https://gcc.gnu.org/
[OpenSSL]: https://www.openssl.org/
[Homebrew]: http://brew.sh/
[Bundler]: http://gembundler.com/