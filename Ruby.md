CRuby, also known as MRI (Matz's Ruby Implementation), is the defacto [Ruby] and sets the standards for other Ruby implementations. CRuby can be installed with tools like [ruby-install](https://github.com/postmodern/ruby-install#readme) and [ruby-build](https://github.com/sstephenson/ruby-build#readme) or Ruby requirements can be manually installed and Ruby can be built from source as shown below.

## Requirements

<table>
  <tr>
    <th>Operating System</th>
    <th>Command</th>
  </tr>

  <tr>
    <td><a href="https://www.debian.org/">Debian</a> / <a href="http://www.ubuntu.com/">Ubuntu</a></td>
    <td>
      <pre><code>sudo apt install -y build-essential bison zlib1g-dev libyaml-dev libssl-dev libreadline-dev libffi-dev</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.redhat.com/">RedHat</a> / <a href="https://getfedora.org/">Fedora</a></td>
    <td>
      <pre><code>sudo dnf install -y gcc automake bison zlib-devel libyaml-devel openssl-devel readline-devel libffi-devel</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.opensuse.org/en/">openSUSE</a></td>
    <td>
      <pre>sudo zypper install gcc automake bison libffi-devel libyaml-devel openssl-devel readline-devel zlib-devel</pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.archlinux.org">Arch Linux</a></td>
    <td>
      <pre><code>sudo pacman -S gcc make bison zlib openssl readline libyaml libffi</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.freebsd.org">FreeBSD</a></td>
    <td>
      <pre><code>sudo pkg install bison libffi libyaml openssl readline</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.netbsd.org">NetBSD</a></td>
    <td>
      <pre><code>sudo pkgin -y install bison libffi libyaml openssl readline</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.apple.com/osx/">macOS</a></td>
    <td>
      <ul>
        <li>Install <a href="http://brew.sh/">Homebrew</a></li>
      </ul>
      <pre><code>brew install bison gmp jemalloc libffi libyaml openssl readline zlib</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.alpinelinux.org">Alpine Linux</a></td>
    <td>
      <pre><code>sudo apk add gcc g++ make linux-headers zlib-dev openssl-dev readline-dev</code></pre>
    </td>
  </tr>

</table>

## Installation

    wget https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.5.tar.xz
    tar -xJvf ruby-3.4.5.tar.xz
    cd ruby-3.4.5
    ./configure --prefix=/opt/rubies/ruby-3.4.5
    make
    sudo make install

**Note:** macOS users must properly specify `./configure --with-openssl-dir=... --with-opt-dir=...` to compile Ruby against Homebrew's packages:

    curl https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.5.tar.xz | tar -x
    cd ruby-3.4.5
    ./configure \
        --prefix="$HOME/.rubies/ruby-3.4.5" \
        --with-gmp-dir="$(brew --prefix gmp)" \
        --with-libyaml-dir="$(brew --prefix libyaml)" \
        --with-openssl-dir="$(brew --prefix openssl)" \
        --with-readline-dir="$(brew --prefix readline)" \
        --with-zlib-dir="$(brew --prefix zlib)" \
        --with-opt-dir="$(brew --prefix jemalloc)" \
        --with-jemalloc
    make
    make install

[Ruby]: https://www.ruby-lang.org/
[GCC]: https://gcc.gnu.org/
[OpenSSL]: https://www.openssl.org/
[Homebrew]: http://brew.sh/
