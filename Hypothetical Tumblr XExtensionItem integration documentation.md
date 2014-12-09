A rough pass at defining how [XExtensionItem]() parameters could theoretically map to Tumblr post fields. 

This would be useful to application developers who want to ensure that they’re structuring the data being passing to the Tumblr iOS share extension in a way that the extension expects it. 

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
        <td>`attributedContentText`</td>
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
        <td>`attributedContentText`</td>
    </tr>
</table>

## Could be supported using custom parameters

* Suggested custom URL slug
* Post type (for apps that specifically only want to create posts of a certain type)
* Shareable to Twitter (yes/no)
* Shareable to Facebook (yes/no)