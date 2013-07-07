[Rubinius] is a Ruby implementation, built on [LLVM] and backed by [RubySpec].

## Requirements

<table>
  <tr>
    <th>Operating System</th>
    <th>Command</th>
  </tr>

  <tr>
    <td><a href="http://www.debian.org/">Debian</a></td>
    <td>
      <pre><code>sudo apt-get install -y gcc g++ automake flex bison ruby-dev rake zlib1g-dev libyaml-dev libssl-dev \
     libgdbm-dev libreadline-dev libncurses5-dev</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.ubuntu.com/">Ubuntu</a></td>
    <td>
      <pre><code>sudo apt-get install -y gcc g++ automake flex bison ruby-dev rake llvm-3.0-dev zlib1g-dev libyaml-dev \
     libssl-dev libgdbm-dev libreadline-dev libncurses5-dev
update-alternatives --install /usr/bin/llvm-config llvm-config /usr/bin/llvm-config-3.0 30</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.redhat.com/">RedHat</a> / <a href="http://fedoraproject.org/">Fedora</a></td>
    <td>
      <pre><code>sudo yum install -y gcc gcc-c++ automake flex bison ruby-devel rubygems rubygem-rake llvm-devel zlib-devel \
     libyaml-devel openssl-devel gdbm-devel readline-devel ncurses-devel</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.apple.com/osx/">OS X</a></td>
    <td>
      <ol>
        <li>Install <a href="https://developer.apple.com/downloads/index.action">Command Line Tools</a></li>
        <li>Install <a href="http://mxcl.github.com/homebrew/">Homebrew</a></li>
        <li><pre><code>brew install libyaml gdbm</code></pre></li>
      </ol>
    </td>
  </tr>
</table>

## Installation

    wget -O rubinius-release-2.0.0-rc1.tar.gz https://github.com/rubinius/rubinius/archive/release-2.0.0-rc1.tar.gz
    tar -xzvf rubinius-release-2.0.0-rc1.tar.gz
    cd rubinius-release-2.0.0-rc1
    ./configure --prefix=/opt/rubies/rubinius-2.0.0-rc1
    rake
    sudo rake install

## Homebrew

Since [homebrew] installs all libraries into `/usr/local/Cellar/` by default, `./configure` will not find them by default. Instead, run `./configure` with the `--with-opt-dir` option:

    ./configure --with-opt-dir="$(brew --prefix openssl):$(brew --prefix readline):$(brew --prefix libyaml):$(brew --prefix gdbm):$(brew --prefix libffi)"

[Rubinius]: http://rubini.us/
[LLVM]: http://llvm.org/
[RubySpec]: http://rubyspec.org/