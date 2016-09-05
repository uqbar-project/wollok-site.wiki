## Cannot load such file...
If you see an error like "cannot load such file -- bundler (LoadError)" you should see which rake is missing, and do
```
# gem install -rake-
```

## You have activated colorator 1.0 but ...

An error like this in Linux is solved by setting "true" to "Run command as a login shell" in Terminal settings (Edit > Profile Preferences... Title and Command)


## RVM is not a function?
Ok, see this pages:
* [Linux Mint] (https://forums.linuxmint.com/viewtopic.php?t=151758)
* [Ubuntu] (https://rvm.io/integration/gnome-terminal)

## Strange dependencies errors
Something like

```
/home/fernando/.rvm/gems/ruby-2.3.0/gems/bundler-1.12.5/lib/bundler/spec_set.rb:95:in `block in materialize': Could not find minitest-5.9.0 in any of the sources (Bundler::GemNotFound)
```

Try deleting Gemfile.lock and jekyll server afterwards.
