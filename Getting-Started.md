Read platform requirements [here](https://github.com/jashkenas/ruby-processing/wiki/Platform-and-Environment). Before you start you might wish to install jruby on your system see [jruby site](http://www.jruby.org/getting-started), you will also need to [install vanilla processing](http://processing.org/tutorials/gettingstarted/) ([processing-2.0.3](https://processing.org/download/) MacOSX, and preferably [processing-2.1.0](https://processing.org/download/) for everyone else, although other versions may also work). You will also need to set your `PROCESSING_ROOT` in your `.rp5rc` configuration file, this is easiest done by running the `SetProcessingRoot.pde` (see this [gist](https://gist.github.com/monkstone/7438749)) sketch from the vanilla processing ide. Anyone tried installing processing using [homebrew](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=5&cad=rja&ved=0CFEQFjAE&url=https%3A%2F%2Fgithub.com%2Fphinze%2Fhomebrew-cask%2Fblob%2Fmaster%2FCasks%2Fprocessing.rb&ei=4HDEUsedNfKw7AbGtoD4AQ&usg=AFQjCNGSxZOEzwgXHhLmzbnM_lBAt4ZKxA&sig2=MCf4Js0zQE1gerXaL53V6Q&bvm=bv.58187178,d.ZGU) on the Mac?

```bash
gem install ruby-processing
install_jruby_complete   # uses wget to download and install jruby-complete-1.7.9.jar
rp5 unpack samples
rp5 run samples/contributed/jwishy.rb
```
Or if not using an installed jruby

```bash
rp5 unpack samples
rp5 --nojruby run samples/contributed/jwishy.rb
```

And voilà.

![jwishy](http://s3.amazonaws.com/jashkenas/images/jwishy.png)

See also examples from the [Learning Processing](http://learningprocessing.com) book, check out [Learning Processing with Ruby](http://github.com/jashkenas/learning-processing-with-ruby), and [download the examples](http://github.com/jashkenas/learning-processing-with-ruby/zipball/master) (note many of the sketches will need updating for processing-2.0, and the latest ruby-processing).

## Making Your Own

Since the latest release bare sketches are preferred, although class wrapped sketches are still supported.
Because every sketch has a `setup` method, called once at the start, and a `draw` method, called continuously as it animates; Ruby-Processing includes a sketch creator to get you started on the right foot with the proper (minimal) boilerplate. Using `rp5 create my_sketch 800 600`, will generate a Processing::App that's 800 by 600 pixels in size, and just displays a blank window. 

```ruby
def setup
  size 800, 600  
end
  
def draw 

end
```

## P3D sketches

`jruby -S rp5 create my_sketch --p3d 800 600`

```ruby
def setup
  size 800, 600, P3D  
end
  
def draw 

end
```

## Windows caveats
You may not have `wget` installed, if so you can download the jar into the `vendors` folder, before running 'install_jruby_complete`
    
Gem install didn't seem to create environment variable **RP5_ROOT** upon which ruby-processing depends.  Adding this environment variable to the path of the gem seemed to do the trick.  If you're getting some errors where you don't know what's going on this might be the issue.  For permanent solution amend your .rp5rc configuration file.