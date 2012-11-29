MRI, short for Matz's Ruby Implementation, is the defacto [Ruby] and sets the standards for other Ruby implementations.

## Requirements

<table>
  <tr>
    <th>Operating System</th>
    <th>Command</th>
  </tr>

  <tr>
    <td><a href="http://fedoraproject.org/">Fedora</a></td>
    <td>
      <code># yum install automake autoconf zlib-devel libyaml-devel openssl-devel readline-devel</code>
    </td>
  </tr>
</table>

## Install

    wget http://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p327.tar.gz
    tar -xzvf ruby-1.9.3-p327.tar.gz
    cd ruby-1.9.3-p327
    ./configure --prefix=/usr/local/ruby-1.9.3-p237
    make
    make install
