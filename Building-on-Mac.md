First, follow [the instructions](http://www.iheinrich.com/wordpress/?p=154) to update your ruby version (except in `rbenv install 2.0.0-preview1` command you can change the version to the current ruby version, in my case it was `2.0.0-p247`).

`ripple-cli` gem contains a managed executable which can't be executed on MaxOS directly. So in order to continue we should make some modifications.

    mv /Users/ilukyanov/.rbenv/versions/2.0.0-p247/lib/ruby/gems/2.0.0/gems/ripple-cli-2.1.0.125/bin/ripple.exe \
    /Users/ilukyanov/.rbenv/versions/2.0.0-p247/lib/ruby/gems/2.0.0/gems/ripple-cli-2.1.0.125/bin/ripple.managed.exe

    nano /Users/ilukyanov/.rbenv/versions/2.0.0-p247/lib/ruby/gems/2.0.0/gems/ripple-cli-2.1.0.125/bin/ripple.exe

Type the following code:
    
    #!/bin/sh
    
    BASEDIR=$(dirname $0)
    mono $BASEDIR/ripple.managed.exe`

And finally:
    chmod +x /Users/_user_name_/.rbenv/versions/2.0.0-p247/lib/ruby/gems/2.0.0/gems/ripple-cli-2.1.0.125/bin/ripple.exe

It's done.
Then, from the root project directory run either `rake`, or `rake ci`. 

The former will compile and run the tests and the latter will do both and produce in the artfacts directory the nuget package.

P.S. Currently it's a [bug](https://github.com/ilyalukyanov/Lightning.NET/issues/10) which makes compilation fail. A temporary solution could be to remove post build events from projects. And put liblmdb.so into required directories manually. 