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
      <pre><code>sudo apt-get install -y build-essential zlib1g-dev libyaml-dev libssl-dev libgdbm-dev \ 
     libreadline-dev libncurses5-dev libffi-dev</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.redhat.com/">RedHat</a> / <a href="http://fedoraproject.org/">Fedora</a></td>
    <td>
      <pre><code>sudo yum install -y gcc automake zlib-devel libyaml-devel openssl-devel gdbm-devel \
     readline-devel ncurses-devel libffi-devel</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.archlinux.org">Arch Linux</a></td>
    <td>
      <pre><code>sudo pacman -S base-devel libffi zlib libyaml openssl</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.apple.com/osx/">OS X</a></td>
    <td>
      <ol>
        <li>Install <a href="http://mxcl.github.com/homebrew/">Homebrew</a></li>
        <li>Install a compiler unless you already have XCode Command Line Tools:</li>
        <pre><code>brew tap homebrew/dupes && brew install apple-gcc42</code></pre>
        <li>Install Ruby dependencies:</li>
        <pre><code>brew install openssl readline libyaml gdbm libffi</code></pre>
      </ol>
    </td>
  </tr>
</table>

## Install 2.0.0

    wget http://ftp.ruby-lang.org/pub/ruby/2.0/ruby-2.0.0-p247.tar.gz
    tar -xzvf ruby-2.0.0-p247.tar.gz
    cd ruby-2.0.0-p247
    ./configure --prefix=/opt/rubies/ruby-2.0.0-p247
    make
    sudo make install

**Note:** OSX users must [update their OpenSSL CA cert bundle](https://github.com/raggi/openssl-osx-ca#readme) and compile against Homebrew's OpenSSL:

    ./configure --with-opt-dir="$(brew --prefix openssl):$(brew --prefix readline):$(brew --prefix libyaml):$(brew --prefix gdbm):$(brew --prefix libffi)"

## Install 1.9.3

    wget http://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p448.tar.gz
    tar -xzvf ruby-1.9.3-p448.tar.gz
    cd ruby-1.9.3-p448
    ./configure --prefix=/opt/rubies/ruby-1.9.3-p448
    make
    sudo make install

**Note:** MRI 1.9.x requires [GCC] >= 4.2.

## Homebrew

Since [homebrew] installs all libraries into `/usr/local/Cellar/` by default, `./configure` will not find them by default. Instead, run `./configure` with the `--with-opt-dir` option:

    ./configure --with-opt-dir="$(brew --prefix openssl):$(brew --prefix readline):$(brew --prefix libyaml):$(brew --prefix gdbm):$(brew --prefix libffi)"

[Ruby]: http://www.ruby-lang.org/
[GCC]: http://gcc.gnu.org/
[homebrew]: http://mxcl.github.com/homebrew/
[Bundler]: http://gembundler.com/