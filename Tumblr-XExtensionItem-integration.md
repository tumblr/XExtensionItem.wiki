A rough pass at defining how [XExtensionItem]() parameters could theoretically map to Tumblr API post fields. The target audience for this would be an application developer who wants to ensure that their integration with the Tumblr iOS share extension works as expected.

## All posts

<table>
    <tr>
        <th>Tumblr field</th>
        <th>XExtensionItem parameter</th>
    </tr>
    <tr>
        <td>tags</td>
        <td>`tags`</td>
    </tr>
    <tr>
        <td>Content source URL</td>
        <td>`sourceURL`</td>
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
        <td>`attributedTitle`</td>
    </tr>
    <tr>
        <td>body</td>
        <td>`attributedContentText`</td>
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
        <td>`attributedContentText`</td>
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
        <td>`attributedTitle`</td>
    </tr>
    <tr>
        <td>URL</td>
        <td>`attachments` or `contentURL`</td>
    </tr>
    <tr>
        <td>description</td>
        <td>`attributedContentText`</td>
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
        <td>`attachments` or `imageURL`</td>
    </tr>    
    <tr>
        <td>caption</td>
        <td>`caption`</td>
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
        <td>`attachments`</td>
    </tr>       
    <tr>
        <td>caption</td>
        <td>`caption`</td>
    </tr>
</table>

## Could be supported using custom parameters

* Custom URL slug
* Post type (for apps that specifically only want to create posts of a certain type)
* Post to Twitter (yes/no)
* Post to Facebook (yes/no)
