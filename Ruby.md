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

## Install 2.0.0

    wget http://ftp.ruby-lang.org/pub/ruby/2.0/ruby-2.0.0-p195.tar.gz
    tar -xzvf ruby-2.0.0-p195.tar.gz
    cd ruby-2.0.0-p195
    ./configure --prefix=/opt/rubies/ruby-2.0.0-p195
    make
    sudo make install

* **Note:** OSX users must [update their OpenSSL CA cert bundle](https://github.com/raggi/openssl-osx-ca#readme) and compile against Homebrew's OpenSSL:

        ./configure --with-openssl-dir=`brew --prefix openssl`

## Install 1.9.3

    wget http://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p429.tar.gz
    tar -xzvf ruby-1.9.3-p429.tar.gz
    cd ruby-1.9.3-p429
    ./configure --prefix=/opt/rubies/ruby-1.9.3-p429
    make
    sudo make install

* **Note:** MRI 1.9.x requires [GCC] >= 4.2.

## Homebrew

Since [homebrew] installs all libraries into `/usr/local/Cellar/` by default, `./configure` will not find them by default. Instead, run `./configure` with special `--with` options:

    ./configure --with-openssl-dir=`brew --prefix openssl` \
                --with-readline-dir=`brew --prefix readline` \
                --with-yaml-dir=`brew --prefix libyaml` \
                --with-gdbm-dir=`brew --prefix gdbm` \
                --with-libffi-dir=`brew --prefix libffi`

Note that the configure script in the 1.9.3 and 2.0 series (at least) will spit out errors if you use these `--with-x-dir` options. At the top and the bottom of the configure output, you will see this:

    configure: WARNING: unrecognized options: --with-openssl-dir, --with-readline-dir, --with-yaml-dir, --with-gdbm-dir, --with-libffi-dir

However, based on the response to [this bug](https://bugs.ruby-lang.org/issues/7819) the warnings are wrong. That is, the options will actually be used and the build will be fine. (For some reason, the configure script is not being fixed, so the warnings remain.)


[Ruby]: http://www.ruby-lang.org/
[GCC]: http://gcc.gnu.org/
[homebrew]: http://mxcl.github.com/homebrew/
[Bundler]: http://gembundler.com/