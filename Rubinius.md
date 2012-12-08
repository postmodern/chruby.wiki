[Rubinius] is an alternate Ruby implementation, built on [LLVM] and backed by [RubySpec].

## Requirements

<table>
  <tr>
    <th>Operating System</th>
    <th>Command</th>
  </tr>

  <tr>
    <td><a href="http://www.redhat.com/">RedHat</a> / <a href="http://fedoraproject.org/">Fedora</a></td>
    <td>
      <kbd>sudo yum install -y gcc gcc-c++ automake flex bison ruby-devel rubygems rubygem-rake llvm-devel zlib-devel libyaml-devel openssl-devel gdbm-devel readline-devel ncurses-devel</kbd>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.debian.org/">Debian</a> / <a href="http://www.ubuntu.com/">Ubuntu</a></td>
    <td>
      <kbd>sudo apt-get install -y gcc g++ automake flex bison ruby-dev rake llvm-3.0-dev zlib1g-dev libyaml-dev libssl-dev libgdbm-dev libreadline-dev libncurses5-dev</kbd>
      <kbd>update-alternatives --install /usr/bin/llvm-config llvm-config /usr/bin/llvm-config-3.0 30</kbd>
    </td>
  </tr>

  <tr>
    <td>Mac OS X</td>
    <td>
      <ol>
        <li>Install <a href="https://developer.apple.com/downloads/index.action">Command Line Tools</a></li>
        <li>Install <a href="http://mxcl.github.com/homebrew/">Homebrew</a></li>
        <li><kbd>brew install flex bison llvm zlib libyaml openssl gdbm readline ncurse</kbd></li>
      </ol>
    </td>
  </tr>
</table>

## Installation

    wget -O rubinius-release-2.0.0-rc1.tar.gz https://github.com/rubinius/rubinius/archive/release-2.0.0-rc1.tar.gz
    tar -xzvf rubinius-release-2.0.0-rc1.tar.gz
    cd rubinius-release-2.0.0-rc1
    ./configure --prefix=/usr/local/rubinius-2.0.0-rc1
    rake
    sudo rake install
