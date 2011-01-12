How to add Wax to an exisitng project
---

1. Open your project in xcode and drag wax.framework into the frameworks folder. Make sure you click the "Copy items into destination group's folder" box.

2. Create a file called **init.lua** via Xcode (make sure it is added to the app's bundle!) Add a line like this

```lua
    puts("ZOMG, LUA IS RUNNING")
    puts("Here is Lua talking to ObjC %s", tostring(UIApplication:sharedApplication())")
```

3. Open up your AppDelegate file and import the wax header file by adding this line...

```objc
    #import "wax/wax.h"
```

4. In your AppDelegate's *application:didFinishLaunchingWithOptions:*
   method, add this line.

```objc
   wax_start("init.lua", nil)
   // To add wax with extensions, use this line instead
   // #import "wax/http.h"
   // #import "wax/json.h"
   // wax_start("init.lua", luaopen_wax_http, luaopen_wax_json, nil);
```

**All done**, build your app and you will see Lua printed out some code, it will tell you where to keep your scripts

