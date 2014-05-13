## Wait until is updated to processing-2.2
### Step one install [homebrew](http://brew.sh/), this is required because Apple are stupid.
Full instructions at [homebrew wiki](https://github.com/Homebrew/homebrew/wiki/Installation).
```bash
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```
or if already installed `brew upgrade` to make sure you are up to date

### Step two install [wget](https://www.gnu.org/software/wget/), unless you've already installed it
```bash
brew install wget
```

### Step three install [Oracle java](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html), you absolutely do not want any Apple version of java
```bash
brew install java # installs latest Oracle jdk, currently jdk1.8.0
```
NB: this is not required for vanilla processing (which includes its own version of Oracles jdk1.7.0_45) but it is required for jruby and ruby-processing

### Step four install [processing](http://www.processing.org/), give a [donation](https://processing.org/download/) to processing.org if you like
```bash
brew install processing # installs latest processing currently processing-2.1.2
```
Use [SetProcessingRoot.pde](https://gist.github.com/monkstone/7438749) to create `.rp5rc` yaml configuration file (copy to processing ide and run the sketch). Or just use your favourite editor to edit `.rp5rc`.


### Step five install [rvm](https://rvm.io/), _I hate it, but I'm on linux_, but most people seem to need it
```bash
curl -sSL https://get.rvm.io | bash -s stable
```

### Step six install [jruby](http://jruby.org/)
```bash
rvm install jruby
```

### Step seven install ruby-processing (using MRI ruby, you don't need jruby here)
```bash
gem install ruby-processing
```

### Step eight install jruby-complete (uses wget to download)
```bash
install_jruby_complete
```

### Step nine unpack the samples
```bash
rp5 unpack samples
```

### Step ten run the demo
```bash
cd samples
rake
```

### Step eleven unless you have a favourite editor install [jedit](http://www.jedit.org/)
```bash
brew install jedit
```
Install the console plugin and anything else you fancy from jedit (the ruby-plugin is out of date but can be used but it doesn't recognize the latest syntax).
Use the macro and commando file here https://gist.github.com/monkstone/9636961 to configure jedit for ruby-processing. [Back to getting started](https://github.com/jashkenas/ruby-processing/wiki/Getting-Started).

