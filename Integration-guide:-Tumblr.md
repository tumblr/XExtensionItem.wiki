Describes how XExtensionItem parameters map to fields in the Tumblr share extension. 

# Custom parameters

Tumblr supports the following custom parameters:

* Custom URL path component
* Requested post type
* Consumer key

Please see the [`XExtensionItemTumblrParameters`](https://github.com/tumblr/XExtensionItem/blob/master/XExtensionItem/Custom/Tumblr/XExtensionItemTumblrParameters.h) header documentation for details about each.

Populating an instance and adding it to your item source can be done as follows:

```objc
XExtensionItemSource *itemSource = [[XExtensionItemSource alloc] initWithURL:
  [NSURL URLWithString:@"http://apple.com/ipad-air-2/"]];
itemSource.title = @"Apple";

[itemSource addCustomParameters:
 [[XExtensionItemTumblrParameters alloc] initWithCustomURLPathComponent:@"want-this-for-xmas"
                                                      requestedPostType:XExtensionItemTumblrPostTypeLink
                                                            consumerKey:@"YOUR_CONSUMER_KEY_HERE"]];
```

# Generic parameters

## All posts

<table>
    <tr>
        <th>Tumblr field</th>
        <th>XExtensionItem parameter</th>
    </tr>
    <tr>
        <td>tags</td>
        <td><pre>tags</pre></td>
    </tr>
    <tr>
        <td>Content source URL</td>
        <td><pre>sourceURL</pre></td>
    </tr>
</table>


## Text posts

<table>
    <tr>
        <th>Tumblr field</th>
        <th>XExtensionItem parameter</th>
    </tr>
    <tr>
        <td>title</td>
        <td><pre>title</pre></td>
    </tr>
    <tr>
        <td>body</td>
        <td><pre>attributedContentText</pre></td>
    </tr>
</table>

## Chat posts

<table>
    <tr>
        <th>Tumblr field</th>
        <th>XExtensionItem parameter</th>
    </tr>
    <tr>
        <td>body</td>
        <td><pre>attributedContentText</pre></td>
    </tr>
</table>

## Link posts

<table>
    <tr>
        <th>Tumblr field</th>
        <th>XExtensionItem parameter</th>
    </tr>
    <tr>
        <td>title</td>
        <td><pre>title</pre></td>
    </tr>
    <tr>
        <td>URL</td>
        <td><pre>attachments</pre></td>
    </tr>
    <tr>
        <td>description</td>
        <td><pre>attributedContentText</pre></td>
    </tr>
</table>

## Photo posts

<table>
    <tr>
        <th>Tumblr field</th>
        <th>XExtensionItem parameter</th>
    </tr>
    <tr>
        <td>photo</td>
        <td>Attachments</td>
    </tr>    
    <tr>
        <td>caption</td>
        <td><pre>attributedContentText</pre></td>
    </tr>
</table>

## Video posts

<table>
    <tr>
        <th>Tumblr field</th>
        <th>XExtensionItem parameter</th>
    </tr>
    <tr>
        <td>video</td>
        <td>Attachments</td>
    </tr>       
    <tr>
        <td>caption</td>
        <td><pre>attributedContentText</pre></td>
    </tr>
</table>