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