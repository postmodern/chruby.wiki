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
      <pre><code>sudo apt-get install -y automake bison flex g++ gcc libgdbm-dev libncurses5-dev \<br>    libreadline-dev libssl-dev libyaml-dev rake ruby-dev zlib1g-dev</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.ubuntu.com/">Ubuntu</a></td>
    <td>
      <pre><code>sudo apt-get install -y automake bison flex g++ gcc libgdbm-dev libncurses5-dev \<br>    libreadline-dev libssl-dev libyaml-dev llvm-3.0-dev rake ruby-dev zlib1g-dev
update-alternatives --install /usr/bin/llvm-config llvm-config /usr/bin/llvm-config-3.0 30</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.redhat.com/">RedHat</a> / <a href="http://fedoraproject.org/">Fedora</a></td>
    <td>
      <pre><code>sudo yum install -y automake bison gcc gcc-c++ gdbm-devel flex libyaml-devel llvm-devel \<br>    ncurses-devel openssl-devel readline-devel ruby-devel rubygems rubygem-rake zlib-devel</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.apple.com/osx/">OS X</a></td>
    <td>
      <ul>
        <li>Install <a href="http://mxcl.github.com/homebrew/">Homebrew</a></li>
        <li>Install <a href="https://github.com/kennethreitz/osx-gcc-installer#readme">Command Line Tools</a>
      </ul>
      <pre><code>brew install gdbm libyaml</code></pre>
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