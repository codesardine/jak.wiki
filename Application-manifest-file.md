#### Every application package should contain a manifest file named application-settings.json, it will tell JAK (Jade Application Kit) your application name, version, window size, author, and tell the browser how to behave and display that information for the user.
   
   application-settings.json is in json format! 
```
 {
  "application": {
  
  "name":        "my application name",
  "description": "some description",
  "version":     "0.1",
  "author":      "your name",
  "url":         "your application url",
  "license":     "GPL"
  
  },
  
  "window": {
    
    "hint_type":   "", 
    "width":       "800",
    "height":      "600",
    "fullscreen":  ""
    "resizable":   "",  
    "decorated":   "",  
    "transparent": ""  
    
  },
  
  "webkit": {
  
    "debug":  "yes"   
  }
}
```
### Required Fields

The manifest file must provide all the following fields in its application-settings.json descriptor file, all the fields are string type:

### Manifest File Options

#### hint_type:   
  * you have 3 options:
    
    * The keyword 'dock' can be used to create panels or widgets. 
    * The keyword 'desktop' will spawn a fullscreen undecorated window that will stay below all windows.
    * No keyword is needed for a normal application window.
    
#### width and height:
   * desired window width and height dimensions

#### fullscreen: 
  * will override width, height 
  * leave blank and above sizes will be used or type "yes" 

#### resizable:
  * leave blank or type "no"

#### decorated:
 * leave blank for decorations or type "no"

#### transparent:
  * leave blank for normal or type "yes" 
 
#### debug
  * leave blank or type "yes", you can also use (-d option in the command line).
