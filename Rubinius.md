[Rubinius] is a Ruby implementation, built on [LLVM] and backed by [RubySpec].

## Requirements

<table>
  <tr>
    <th>Operating System</th>
    <th>Command</th>
  </tr>

  <tr>
    <td><a href="http://www.debian.org/">Debian</a> / <a href="http://www.ubuntu.com/">Ubuntu</a></td>
    <td>
      <pre><code>sudo apt-get install -y git gcc g++ automake flex bison ruby-dev rubygems llvm-dev zlib1g-dev libyaml-dev libssl-dev libgdbm-dev libreadline-dev libncurses5-dev</code></pre>
      <p><strong>Note:</strong> on older Ubuntu systems, install the <kbd>ruby1.9.1-dev</kbd> package instead of <kbd>ruby-dev</kbd>.</p>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.redhat.com/">RedHat</a> / <a href="http://fedoraproject.org/">Fedora</a></td>
    <td>
      <pre><code>sudo yum install -y git gcc gcc-c++ automake flex bison ruby-devel rubygems llvm-devel zlib-devel libyaml-devel openssl-devel gdbm-devel readline-devel ncurses-devel</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.apple.com/osx/">OS X</a></td>
    <td>
      <ul>
        <li>Install <a href="http://mxcl.github.com/homebrew/">Homebrew</a></li>
        <li>Install <a href="https://github.com/kennethreitz/osx-gcc-installer#readme">Command Line Tools</a>
      </ul>
      <pre><code>brew install git openssl readline libyaml gdbm</code></pre>
    </td>
  </tr>
</table>

## Installation

    sudo gem install bundler
    wget -O rubinius-release-2.0.0.tar.bz2 http://releases.rubini.us/rubinius-2.0.0.tar.bz2
    tar -xzvf rubinius-2.0.0.tar.bz2
    cd rubinius-2.0.0
    sudo bundle install
    ./configure --prefix=/opt/rubies/rubinius-2.0.0
    rake build
    sudo rake install

## Homebrew

Since [homebrew] installs all libraries into `/usr/local/Cellar/` by default, `./configure` will not find them by default. Instead, run `./configure` with the `--with-opt-dir` option:

    ./configure --with-opt-dir="$(brew --prefix openssl):$(brew --prefix readline):$(brew --prefix libyaml):$(brew --prefix gdbm):$(brew --prefix libffi)"

[Rubinius]: http://rubini.us/
[LLVM]: http://llvm.org/
[RubySpec]: http://rubyspec.org/