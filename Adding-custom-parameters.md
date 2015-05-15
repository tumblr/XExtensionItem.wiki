Custom parameters are an easy way for applications to pass metadata to your share extension. 

To give an example, the Tumblr share extension accepts custom parameters that allow applications to optionally specify:

* Which type of post should be created
* What the post’s custom URL path should be (e.g. the “pancakes” in http://bryan.io/post/116820149416/pancakes)
* A Tumblr API consumer key (we use this to provide attribution, linking back to your application from the created post)

## Steps

To add custom parameters to XExtensionItem, simply follow these steps:

1) Create a fork of the XExtensionItem repository.

2) Create a new directory under `XExtensionItem/Custom`, e.g. [`XExtensionItem/Custom/Tumblr`](https://github.com/tumblr/XExtensionItem/tree/master/XExtensionItem/Custom/Tumblr)

3) Create a new class in this directory that conforms to `XExtensionItemCustomParameters`, e.g. [`XExtensionItemTumblrParameters`](https://github.com/tumblr/XExtensionItem/blob/master/Pod/Classes/Custom/Tumblr/XExtensionItemTumblrParameters.h)
    * To conform to this protocol, your class will need to be serializable to and deserializable from an `NSDictionary`. [`XExtensionItemTypeSafeDictionaryValues`](https://github.com/tumblr/XExtensionItem/blob/master/Pod/Classes/XExtensionItemTypeSafeDictionaryValues.h) is a helper class that makes it easier to implement `initWithDictionary:` in a type-safe fashion.

```objc
@interface XExtensionItemYourServiceParameters

@property (nonatomic) NSString *someParameter;

@end
```

4) Add a new subspec to the [Podspec](https://github.com/tumblr/XExtensionItem/blob/master/XExtensionItem.podspec.json), e.g. `XExtensionItem/Tumblr`. By default, all custom parameter classes are imported by applications that use XExtensionItem, but these subspecs allow developers to pick and choose if they’d prefer to only import some.

```json
{
  "name": "YourService",
  "source_files": "XExtensionItem/Custom/YourService/*.{h,m}",
  "dependencies": {
    "XExtensionItem/Core": []
  }
}
```

5) Update the module map. This is conceptually similar to subspecs but intended for developers who use the framework directly (e.g. via Carthage), rather than through CocoaPods.

```
// Exclude your custom file from the “core” module
exclude header "XExtensionItemYourServiceParameters.h"

// Add a new module for your custom file
explicit module YourService {
  header "XExtensionItemYourServiceParameters.h"
}
```

6) Add your extension to the README’s [Apps that use XExtensionItem](https://github.com/tumblr/XExtensionItem/tree/feature/carthage#apps-that-use-xextensionitem) section.

7) Submit a pull request with all of your changes.

Now you can update your extension to consume the new custom parameters.

```objc
@implemention YourExtensionViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    for (NSExtensionItem *inputItem in self.extensionContext.inputItems) {
        XExtensionItem *extensionItem = [[XExtensionItem alloc] initWithExtensionItem:inputItem];

        XExtensionItemYourServiceParameters *yourCustomParameters = 
            [[XExtensionItemYourServiceParameters alloc] initWithDictionary:extensionItem.userInfo];

        NSString *someCustomParameters = yourCustomParameters.someParameter;
    }
}

@end
```