The Tumblr share extension uses XExtensionItem to parse incoming data. This guide explains how applications can use XExtensionItem to pass their data in a format that the Tumblr share extension expects.

# Custom parameters

Tumblr supports the following custom parameters:

* Custom URL path component
* Requested post type
* Consumer key

Please see the [`XExtensionItemTumblrParameters`](https://github.com/tumblr/XExtensionItem/blob/master/XExtensionItem/Custom/Tumblr/XExtensionItemTumblrParameters.h) header documentation for details about each.

Populating an instance and adding it to your item source can be done as follows:

```objc
XExtensionItemSource *itemSource = [[XExtensionItemSource alloc] initWithURL:[NSURL URLWithString:@"http://apple.com/ipad-air-2/"]];
itemSource.title = @"Apple";

[itemSource addCustomParameters:
 [[XExtensionItemTumblrParameters alloc] initWithCustomURLPathComponent:@"want-this-for-xmas"
                                                      requestedPostType:XExtensionItemTumblrPostTypeLink
                                                            consumerKey:@"YOUR_CONSUMER_KEY_HERE"]];
```

# Attachments and built-in parameters

XExtensionItem’s attachments and built-in parameters map to Tumblr post fields in the following way:

## All posts

<table>
    <tr>
        <th>Tumblr field</th>
        <th>XExtensionItem parameter</th>
    </tr>
    <tr>
        <td>tags</td>
        <td>tags</td>
    </tr>
    <tr>
        <td>Content source URL</td>
        <td>sourceURL</td>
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
        <td>title</td>
    </tr>
    <tr>
        <td>body</td>
        <td>attributedContentText</td>
    </tr>
</table>

## Quote posts

<table>
    <tr>
        <th>Tumblr field</th>
        <th>XExtensionItem parameter</th>
    </tr>
    <tr>
        <td>quote</td>
        <td>title, if exists, otherwise attributedContentText</td>
    </tr>
    <tr>
        <td>source</td>
        <td>attributedContentText if title exists</td>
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
        <td>attributedContentText</td>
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
        <td>title</td>
    </tr>
    <tr>
        <td>URL</td>
        <td>attachments</td>
    </tr>
    <tr>
        <td>description</td>
        <td>attributedContentText</td>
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
        <td>attributedContentText</td>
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
        <td>attributedContentText</td>
    </tr>
</table>