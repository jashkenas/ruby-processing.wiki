### Installing processing libraries ###
Install regular processing, if you have not already done so (this is highly recommended for users of external processing libraries, for Mac user you could even use the downloaded binary in the vendors folder).
Since processing-2.0 it is possible to install many [Contributed][] libraries directly via the processing ide (see [Contributed][] where some [Legacy][] libraries are also listed). Other processing libraries should be manually installed following the [Legacy][] libraries instructions. However some [Legacy][] and other libraries may need updating to work with processing-2.0 (and hence ruby-processing-2.0+).
### Loading processing libraries in a sketch ###
You can simply _load_library_ or _load_libraries_ to load the required libraries (if installed as above), will either need to _java_import_, or possibly better _include_package_ to access the java classes. It sometimes also convenient to create a module to access these packages vis a module as below.
```ruby
load_libraries 'simutils','toxiclibscore','colorutils'

module Toxi
  include_package "toxi.sim.grayscott"
  include_package "toxi.math"
  include_package "toxi.color"
end
```
See the included [External Library][] examples



[Contributed]:http://processing.org/reference/libraries/
[Legacy]:http://wiki.processing.org/w/How_to_Install_a_Contributed_Library
[External Library]:https://github.com/jashkenas/ruby-processing/tree/master/samples/external_library/java_processing