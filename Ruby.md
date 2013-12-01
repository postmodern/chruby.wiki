Ruby or MRI (Matz's Ruby Implementation), is the defacto [Ruby] and sets the standards for other Ruby implementations.

## Requirements

<table>
  <tr>
    <th>Operating System</th>
    <th>Command</th>
  </tr>

  <tr>
    <td><a href="http://www.debian.org/">Debian</a> / <a href="http://www.ubuntu.com/">Ubuntu</a></td>
    <td>
      <pre><code>sudo apt-get install -y build-essential libffi-dev libgdbm-dev libncurses5-dev libreadline-dev libssl-dev libyaml-dev zlib1g-dev</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.redhat.com/">RedHat</a> / <a href="http://fedoraproject.org/">Fedora</a></td>
    <td>
      <pre><code>sudo yum install -y gcc automake gdbm-devel libffi-devel libyaml-devel openssl-devel ncurses-devel readline-devel zlib-devel</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.archlinux.org">Arch Linux</a></td>
    <td>
      <pre><code>sudo pacman -S base-devel libffi libyaml openssl zlib</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.apple.com/osx/">OS X</a></td>
    <td>
      <ul>
        <li>Install <a href="http://brew.sh/">Homebrew</a></li>
        <li>Install <a href="https://github.com/kennethreitz/osx-gcc-installer#readme">Command Line Tools</a> or latest <a href="https://itunes.apple.com/us/app/xcode/id497799835">Xcode</a>
      </ul>
      <pre><code>brew install gdbm libffi libyaml openssl readline</code></pre>
    </td>
  </tr>
</table>

## Install 2.0.0

    wget http://cache.ruby-lang.org/pub/ruby/2.0/ruby-2.0.0-p353.tar.bz2
    tar -xjvf ruby-2.0.0-p353.tar.bz2
    cd ruby-2.0.0-p353
    ./configure --prefix=/opt/rubies/ruby-2.0.0-p353
    make
    sudo make install

**Note:** OS X users must [update their OpenSSL CA cert bundle](https://github.com/raggi/openssl-osx-ca#readme) and compile against Homebrew's OpenSSL:

    wget http://cache.ruby-lang.org/pub/ruby/2.0/ruby-2.0.0-p353.tar.bz2
    tar -xjvf ruby-2.0.0-p353.tar.bz2
    cd ruby-2.0.0-p353
    ./configure --prefix="$HOME/.rubies/ruby-2.0.0-p353" --with-opt-dir="$(brew --prefix openssl):$(brew --prefix readline):$(brew --prefix libyaml):$(brew --prefix gdbm):$(brew --prefix libffi)"
    make
    sudo make install

## Install 1.9.3

    wget http://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p484.tar.gz
    tar -xzvf ruby-1.9.3-p484.tar.gz
    cd ruby-1.9.3-p484
    ./configure --prefix=/opt/rubies/ruby-1.9.3-p484
    make
    sudo make install

**Note:** MRI 1.9.x requires [GCC] >= 4.2.

**Note:** OS X Mavericks requires [GCC] 4.4-4.8 to build:

    brew tap homebrew/versions
    brew install gcc48
    wget http://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p484.tar.gz
    tar -xzvf ruby-1.9.3-p484.tar.gz
    cd ruby-1.9.3-p484
    CC=/usr/local/bin/gcc-4.8 ./configure --prefix="$HOME/.rubies/ruby-1.9.3-p484" --with-opt-dir="$(brew --prefix openssl):$(brew --prefix readline):$(brew --prefix libyaml):$(brew --prefix gdbm):$(brew --prefix libffi)"
    make
    sudo make install

## Homebrew

Since [homebrew] installs all libraries into `/usr/local/Cellar/` by default, `./configure` will not find them by default. Instead, run `./configure` with the `--with-opt-dir` option:

    ./configure --with-opt-dir="$(brew --prefix openssl):$(brew --prefix readline):$(brew --prefix libyaml):$(brew --prefix gdbm):$(brew --prefix libffi)"

[Ruby]: http://www.ruby-lang.org/
[GCC]: http://gcc.gnu.org/
[homebrew]: http://brew.sh/
[Bundler]: http://gembundler.com/