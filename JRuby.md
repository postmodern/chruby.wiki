[JRuby] is a Ruby implementation using the [Java Virtual Machine (JVM)][JVM].

## Requirements

<table>
  <tr>
    <th>Operating System</th>
    <th>Command</th>
  </tr>

  <tr>
    <td><a href="http://www.debian.org/">Debian</a> / <a href="http://www.ubuntu.com/">Ubuntu</a></td>
    <td>
      <pre><code>sudo apt-get install -y openjdk-7-jdk</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.redhat.com/">RedHat</a> / <a href="http://fedoraproject.org/">Fedora</a></td>
    <td>
      <pre><code>sudo yum install -y java-1.7.0-openjdk</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.archlinux.org/">Arch Linux</a></td>
    <td>
      <pre><code>sudo pacman -S jdk7-openjdk</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.apple.com/osx/">OS X</a></td>
    <td>Install <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">Oracle JDK</a></td>
  </tr>
</table>

## Install

    wget https://s3.amazonaws.com/jruby.org/downloads/1.7.16.1/jruby-bin-1.7.16.1.tar.gz
    sudo mkdir -p /opt/rubies/
    sudo tar -xzvf jruby-bin-1.7.16.1.tar.gz -C /opt/rubies/
    sudo ln -s jruby /opt/rubies/jruby-1.7.16.1/bin/ruby

* **Note:** For improved start-up time install [jruby-launcher]:

        chruby jruby
        gem install jruby-launcher

[JRuby]: http://jruby.org/
[JVM]: http://www.java.com/en/download/index.jsp
[jruby-launcher]: https://github.com/jruby/jruby-launcher#readme