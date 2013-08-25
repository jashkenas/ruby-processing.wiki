Rather than trying to implement the vanilla processing convenience function "selectInput", which relies on dodgy java reflection nonsense, we provide a more ruby like file chooser (built on JFileChooser). Like the control_panel library, the file_chooser takes a block ( _instead of a string reflection method_ ). On linux using openjdk the default look and feel might be preferred.
```ruby
load_library :file_chooser
attr_reader :img

###########
# Example file chooser (in this case image file chooser), 
# the image loading and resizing is encapsulated in the block.
# Borrows heavily from control_panel. 
###########

def setup
  size 600, 600
  file_chooser do |fc|
    fc.look_feel "Nimbus"
    fc.set_filter "Image Files",  [".png", ".jpg"]
    my_file = fc.display
    @img = load_image(my_file)
    img.resize(width, height)
  end
end

def draw
  image img, 0, 0
end
```
![chooser](http://1.bp.blogspot.com/-yZw28klDZHA/UhcyH-HbyxI/AAAAAAAAEHo/XQ090Y8e2mM/s320/chooser.png)
![sketch](http://2.bp.blogspot.com/-IZxz6KcX2h0/UhcyLJFm3BI/AAAAAAAAEHw/loJfZ47Vjw0/s320/sketch.png)
![Gtk+](http://3.bp.blogspot.com/-8DWy-iV4Pu8/UhmdG0TGH2I/AAAAAAAAEH8/E-hUxCPhf0Q/s1600/gtk.png)