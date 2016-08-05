If you want to collaborate with Wollok Site, you must install Jekyll (Ruby based) on your system. Follow this steps.

# Install Ruby & RVM
If you are in Linux, this is a good tutorial: http://tecadmin.net/install-ruby-on-rails-on-ubuntu/

# Checkout Site branch
There is a special branch (that we should **never ever** merge into dev or master) called gh-pages-with-hyde

```
# git checkout gh-pages-with-hyde
```

Pull new changes

# Install Jekyll

```
gem install jekyll
```

# Install dependencies

```
# gem install bundler
# gem install github-pages
# gem install jekyll-multiple-languages-plugin
```

# Run Jekyll

```
jekyll server --incremental
```

incremental is important to reload changes in an active server :smile: 

## Troubleshooting
If you see an error like "cannot load such file -- bundler (LoadError)" you should see which rake is missing, and do
```
# gem install -rake-
```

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

# Internationalization

We use [this](https://github.com/Anthony-Gaudino/jekyll-multiple-languages-plugin) Jekyll plugin for i18n  internationalization.