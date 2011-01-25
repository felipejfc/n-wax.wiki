Questions
---------
* **Q: Does Wax work with [Cocos2D](www.cocos2d-iphone.org)?**
  
  A: Yes! There is also a [sample Xcode project](https://github.com/snappycode/cocowax) you can use as a starting point.

* **Q: Can I use luac to compile my lua files to the phone**

  A: You sure can! Check out [[this page|Luac]] for instructions

* **Q: Do I need to use Git to download Wax**
  
  A: No, you can also download it via this url [https://github.com/probablycorey/wax/archives/master](https://github.com/probablycorey/wax/archives/master)

Common Errors
-------------
* **Error invoking method 'addSubview:' on 'UIWindow' because -[??? superview]: unrecognized selector sent to instance**

  If you are trying to add a UIViewController, make sure you are adding the view, not the viewController.


* **-[NSCFNumber isEqualToString:]: unrecognized selector sent to instance 0xXXXXXXXX**

  Objective-C expects a string but you sent it something else. If you want to send an object as a string use the tostring() function first.

* **Why aren't my delegate/datasource methods being called?**

  Did you declare the protocols in your waxClass? It should look like this.

```lua
    waxClass{"MyController", UITableViewController, protocols={"UITableViewDelegate", "UITableViewDataSource"}}  
```
