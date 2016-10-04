# app.json options
   
    * hint_type   you got 3 options.
      * dock can be used to create panels or widgets. 
      * desktop will spawn a fullscreen undecorated window that will stay below all windows.
      * leave blank for a normal application window.

    * fullscreen 
      * leave blank and above sizes will be used or type yes
    * resizable  
      * leave blank or type "no"
    * decorated 
      * leave blank for decorations or type "no"
    * transparent 
      * leave blank for normal or type "yes"  
    * debug 
      * leave blank or type "yes", you can also use (-d option in the command line).
 
 ```
 your app.json should look like this!
 
 {
  "app": {
  
  "name":        "my application name",
  "description": "some description",
  "version":     "0.1",
  "author":      "your name",
  "url":         "your application url",
  "license":     "GPL",
  "help":        ""
  
  },
  
  "window": {
    "icon":        "your icon path",
    "hint_type":   "dock", 3 options --> dock, desktop or leave blank for normal apps
    "width":       800,
    "height":      600,
    "fullscreen":  "yes"
    "resizable":   "no",  
    "decorated":   "no",  
    "transparent": "yes"  
    
  },
  
  "webkit": {
  
    "debug":  "yes"   
  }
}
```