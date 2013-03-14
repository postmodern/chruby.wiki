MRI, short for Matz's Ruby Implementation, is the defacto [Ruby] and sets the standards for other Ruby implementations.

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
    <td>Mac OS X</td>
    <td>
      <ol>
        <li>Install <a href="https://developer.apple.com/downloads/index.action">Command Line Tools</a></li>
        <li>Install <a href="http://mxcl.github.com/homebrew/">Homebrew</a></li>
        <li>Install packages:</li>
      </ol>
      <pre><code>brew install openssl readline libyaml gdbm libffi</code></pre>
    </td>
  </tr>
</table>

* **Note:** MRI 1.9.x requires [GCC] >= 4.2.

## Install 2.0.0

    wget http://ftp.ruby-lang.org/pub/ruby/2.0/ruby-2.0.0-p0.tar.gz
    tar -xzvf ruby-2.0.0-p0.tar.gz
    cd ruby-2.0.0-p0
    ./configure --prefix=/opt/rubies/ruby-2.0.0-p0
    make
    sudo make install

* **Note:** OSX users must first [update their OpenSSL CA cert bundle](https://github.com/raggi/openssl-osx-ca#readme).
* **Note:** MRI 2.0.0 ships with RubyGems 2.0.0, which is incompatible with [Bundler] < 1.3.0. You must
  install the 1.3.0 or higher:

        $ gem install bundler -v 1.3.0

## Install 1.9.3

    wget http://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p392.tar.gz
    tar -xzvf ruby-1.9.3-p392.tar.gz
    cd ruby-1.9.3-p392
    ./configure --prefix=/opt/rubies/ruby-1.9.3-p392
    make
    sudo make install

### Homebrew

Since [homebrew] installs all libraries into `/usr/local/Cellar/` by default, `./configure` will not find them by default. Instead, run `./configure` with special `--with` options:

    ./configure --with-openssl-dir=`brew --prefix openssl` \
                --with-readline-dir=`brew --prefix readline` \
                --with-yaml-dir=`brew --prefix libyaml` \
                --with-gdbm-dir=`brew --prefix gdbm` \
                --with-libffi-dir=`brew --prefix libffi`


[Ruby]: http://www.ruby-lang.org/
[GCC]: http://gcc.gnu.org/
[homebrew]: http://mxcl.github.com/homebrew/
[Bundler]: http://gembundler.com/