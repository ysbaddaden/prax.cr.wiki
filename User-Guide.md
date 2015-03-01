Prax is a proxy server that will start your Web applications and proxy requests and responses back and forth. It will eventually kill them after a timeout (10 minutes) so they don't clutter your memory forever.

Prax wouldn't exist without Sam Stephenson's Pow!! All credits go to their work on this fantastic idea. Prax only exists because Pow wouldn't work on Linux.

### Port Redirections

Running an application on a port lower than 1024 requires applications to run with root privileges. This prevents to run Prax as an end user, or requires sudo privileges to start or restart it, and to deal with forks and configuration to eventually run with user privileges.

An alternative would require to deal with ports, which more often than not, requires to have to deal with them in your application's code (when redirecting to subdomains for example).

Instead Prax relies on system TCP port redirections. A script is run with root privileges and sets some iptables rules to redirect traffic on `127.0.0.1` and `::1` for ports 80 and 443 to ports 20559 and 20558, which Prax can bind to as a user application.

### Domains and Subdomains

Prax links requests to applications using domains and subdomains under the `.dev` TLD. For example an application named `circles` will be linked as `~/.prax/circles` and will be accessible as http://circle.dev/.

Prax will also link any subdomain like http://www.circles.dev or http://ws.services.circles.dev so they are the same unique circles application. If Prax finds an application at `~/.prax/ws.circles` this application will be used instead of the circles application when accessing http://ws.circles.dev.

Prax also supports the [xip.io](http://xip.io/) service —run by Sam Stephenson and Basecamp— which allows testing from another computer, smartphone or tablet from the same local network.

### Rack Applications

Rack applications are linked into `~/.prax` and require a valid `config.ru`. If your `config.ru` is invalid, Prax will do its best to report the error. Prax uses `rackup` to start your application, and it will rely on the Rack server you defined: thin, puma, ...

For example:

    $ cd ~/projects/myapp
    $ prax link
    $ firefox myapp.dev

Prax supports Bundler, and will start your application using `bundle exec rackup` if a `Gemfile` can be found. Prax only starts your application, and it won't install your bundle —this is your job. Prax will do it's best to print out the problem, so you should be notified when the application won't start because bundler can't find a new version of a gem after a git pull.

### Port Forwarding

Prax supports forwarding requests to arbitrary ports (bound to localhost). This is particularly useful when dealing with Vagrant boxes, where Prax can't start your applications, but you still want to profit from nice domains and skip HTTP ports.

Create a file in `~/.prax` instead of linking your application, and write it the port number which your application is bound to.

### Public Files

Prax will directly serve files from the `public` folder of your application. If your application isn't a Rack application, then Prax will serve files from the root or your project instead. This is great for fully frontend applications that don't ned a backend —like an Angular or Ember application.

### Shell Applications

**WARNING**: this is untested and likely to not work!

If Prax finds an executable file in `~/.prax` instead of a link or a non-executable file which only contains a port number, then Prax will execute this file, providing a `PORT` environment variable, which the Web application must bind on. This should prove useful when dealing with non Ruby applications.

### Monitoring

Prax will monitor your applications. If a Rack or Shell applications hasn't been accessed for some time (10 minutes), it will terminate it. This is so your memory isn't bogged out by applications you don't use.