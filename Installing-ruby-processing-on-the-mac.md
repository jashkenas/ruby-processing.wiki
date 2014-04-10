Step one install [homebrew](http://brew.sh/)
```bash
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```
or if already installed `brew upgrade` to make sure you are up to date

Step two install wget, unless you've already installed it
```bash
brew install wget
```

Step three install [Oracle java](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html)
```bash
brew install java # installs latest Oracle jdk # currently jdk1.8.0
```

Step four install [processing](http://www.processing.org/)
```bash
brew install processing # installs latest processing currently processing-2.1.1
```

Step five install [rvm](https://rvm.io/), _I hate it, but I'm on linux_, but most people seem to need it
```bash
curl -sSL https://get.rvm.io | bash -s stable
```

Step six install [jruby](http://jruby.org/)
```bash
rvm install jruby
```