Ruby or MRI (Matz's Ruby Implementation), is the defacto [Ruby] and sets the standards for other Ruby implementations.

## Requirements

<table>
  <tr>
    <th>Operating System</th>
    <th>Command</th>
  </tr>

  <tr>
    <td><a href="https://www.debian.org/">Debian</a> / <a href="http://www.ubuntu.com/">Ubuntu</a></td>
    <td>
      <pre><code>sudo apt-get install -y build-essential libffi-dev libgdbm-dev libncurses5-dev libreadline-dev libssl-dev libyaml-dev zlib1g-dev</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.redhat.com/">RedHat</a> / <a href="https://getfedora.org/">Fedora</a></td>
    <td>
      <pre><code>sudo yum install -y gcc automake gdbm-devel libffi-devel libyaml-devel openssl-devel ncurses-devel readline-devel zlib-devel</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.opensuse.org/en/">openSUSE</a></td>
    <td>
      <pre>sudo zypper install gcc automake gdbm-devel libffi-devel libyaml-devel openssl-devel ncurses-devel readline-devel zlib-devel</pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.archlinux.org">Arch Linux</a></td>
    <td>
      <pre><code>sudo pacman -S base-devel libffi libyaml openssl zlib</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.freebsd.org">FreeBSD</a></td>
    <td>
      <pre><code>sudo pkg install gdbm libffi libyaml openssl readline</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.netbsd.org">NetBSD</a></td>
    <td>
      <pre><code>sudo pkgin -y install gdbm libffi libyaml openssl readline</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.apple.com/osx/">OS X</a></td>
    <td>
      <ul>
        <li>Install <a href="http://brew.sh/">Homebrew</a></li>
        <li>Install <a href="https://github.com/kennethreitz/osx-gcc-installer#readme">Command Line Tools</a> or latest <a href="https://itunes.apple.com/us/app/xcode/id497799835">Xcode</a>
      </ul>
      <pre><code>brew install gdbm libffi libyaml openssl readline</code></pre>
    </td>
  </tr>
</table>

## Installation

**Note:** MRI requires [OpenSSL] >= 1.0.1.

    wget http://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.2.tar.bz2
    tar -xjvf ruby-2.2.2.tar.bz2
    cd ruby-2.2.2
    ./configure --prefix=/opt/rubies/ruby-2.2.2
    make
    sudo make install

**Note:** OS X users must [update their OpenSSL CA cert bundle](https://github.com/raggi/openssl-osx-ca#readme) and properly set `./configure --with-opt-dir` to compile against Homebrew's libraries:

    wget http://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.2.tar.bz2
    tar -xjvf ruby-2.2.2.tar.bz2
    cd ruby-2.2.2
    ./configure --prefix="$HOME/.rubies/ruby-2.2.2" --with-opt-dir="$(brew --prefix openssl):$(brew --prefix readline):$(brew --prefix libyaml):$(brew --prefix gdbm):$(brew --prefix libffi)"
    make
    sudo make install

[Ruby]: https://www.ruby-lang.org/
[GCC]: https://gcc.gnu.org/
[OpenSSL]: https://www.openssl.org/
[Homebrew]: http://brew.sh/
[Bundler]: http://gembundler.com/
