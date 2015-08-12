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
      <pre><code>sudo apt-get install -y openjdk-8-jdk</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.redhat.com/">RedHat</a> / <a href="http://fedoraproject.org/">Fedora</a></td>
    <td>
      <pre><code>sudo yum install -y java-1.8.0-openjdk</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="https://www.archlinux.org/">Arch Linux</a></td>
    <td>
      <pre><code>sudo pacman -S jdk8-openjdk</code></pre>
    </td>
  </tr>

  <tr>
    <td><a href="http://www.apple.com/osx/">OS X</a></td>
    <td>Install <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">Oracle JDK</a></td>
  </tr>
</table>

## Install

    wget https://s3.amazonaws.com/jruby.org/downloads/9.0.0.0/jruby-bin-9.0.0.0.tar.gz
    sudo mkdir -p /opt/rubies/
    sudo tar -xzvf jruby-bin-9.0.0.0.tar.gz -C /opt/rubies/
    sudo ln -s jruby /opt/rubies/jruby-9.0.0.0/bin/ruby

* **Note:** For improved start-up time install [jruby-launcher]:

        chruby jruby
        gem install jruby-launcher

[JRuby]: http://jruby.org/
[JVM]: http://www.java.com/en/download/index.jsp
[jruby-launcher]: https://github.com/jruby/jruby-launcher#readme