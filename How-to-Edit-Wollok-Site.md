If you want to collaborate with Wollok Site, you must install Jekyll (Ruby based) on your system. Follow this steps.

# Install Ruby & RVM
- If you are in Linux, [this is a good tutorial](http://tecadmin.net/install-ruby-on-rails-on-ubuntu/)
- If you are in Windows, try [Ruby installer](https://rubyinstaller.org/)
- [General instructions in Spanish](https://www.ruby-lang.org/es/documentation/installation/)

While setting ruby default version to 2.4.3, if you get "RVM is not a function" error, then [here](https://rvm.io/integration/gnome-terminal) is the way you can solve it.

# Checkout Site branch

```bash
$ mkdir your_folder
$ git clone https://github.com/uqbar-project/wollok-site
$ git checkout master
```

Pull new changes

# Install Jekyll

```bash
$ cd wollok-site
$ gem install jekyll
```

# Install and build dependencies

```bash
$ gem install bundler
$ bundle install
```

# Gemfile.lock

Gemfile.lock is a generated file with bundle dependencies. Please don't delete it because right now there is a problem while deploying gh-pages branch into netlify: dependencies need CMake compiler to be present and netlify doesn't neither support sudo commands nor any other installation. Maybe we can move deploy to circle-ci.

# Run Jekyll

```
$ jekyll server --incremental
```

incremental is important to reload changes in an active server :smile: 

Then you can navigate a local site in http://localhost:4000

```
fernando@dodain-pc ~/workspaces/wollok-dev/wollok $ jekyll server --incremental
Configuration file: /home/fernando/workspaces/wollok-dev/wollok/_config.yml
            Source: /home/fernando/workspaces/wollok-dev/wollok
       Destination: /home/fernando/workspaces/wollok-dev/wollok/_site
 Incremental build: enabled
      Generating... 
   GitHub Metadata: No GitHub API authentication could be found. Some fields may be missing or have incorrect data.
                    done in 61.768 seconds.
 Auto-regeneration: enabled for '/home/fernando/workspaces/wollok-dev/wollok'
Configuration file: /home/fernando/workspaces/wollok-dev/wollok/_config.yml
    Server address: http://127.0.0.1:4000/
  Server running... press ctrl-c to stop.
```

# Edit pages
Pages can be written with any editor tool, such as Sublime Text or [Visual Studio Code](https://code.visualstudio.com/). Pages use [Material Design for Bootstrap Framework](http://mdbootstrap.com/) 

# [Troubleshooting](Troubleshooting)

# Working with the site

* Every time you make a change in a .md or .html file, it will be regenerate into _site folder.
* Changes in _config.yml have no effect, you have to stop & start Jekyll server

# Publishing site
If you push to branch master the site will be automatically published in netlify.

Although we don't need to do anything, here's [the tutorial that shows how to accomplish this task](https://www.netlify.com/blog/2015/10/28/a-step-by-step-guide-jekyll-30-on-netlify) just in case we forget.

# Picture effects
Some tools you can use:

- https://pixlr.com/express/ : Picture manipulation
- http://gifmaker.org/ : Gif manipulation
- In Linux: Pinta, Gimp for picture manipulation, [Silentcast](https://launchpad.net/~sethj/+archive/ubuntu/silentcast) or [Peek](https://ubunlog.com/peek-gif-animados-ubuntu/) for screencasts

