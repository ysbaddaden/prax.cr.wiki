Please note that only Linux is supported. If you want to use Prax under
Mac OS X, you'll be missing the port redirections (ports 80 -> 20559
and 443 -> 20558) and a DNS resolver. Contributions will be welcomed!

1.
  Install the NSSWitch extension, then restart your browser:

    $ cd ext/
    $ make
    $ sudo make install

2.
  Install the iptables rules:

    $ sudo cp install/debian/initd /etc/init.d/prax
    $ sudo update-rc.d prax defaults
    $ sudo /etc/init.d/prax start

  You'll may want/need an alternative script for non sysvinit init
  systems.

3.
  Either install the Crystal 0.6.0 release, or clone and build the
  [master branch](https://github.com/manastech/crystal).

4.
  Compile Prax:

    $ make

  You'll may want to specify the crystal binary to use:

    $ make CRYSTAL_BIN=/path/to/crystal/bin/crystal

5.
  Prepare Prax environment:

    $ mkdir ~/.prax

6.
  Start Prax, and test that it works:

    $ ./bin/prax start
    $ firefox localhost

7.
  Link your applications, and enjoy:

    $ cd path/to/myapp
    $ prax link
    $ firefox myapp.dev

