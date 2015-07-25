# [MarkdownPad faq](https://markdownpad.com/faq.html)
1. [Can I use named anchors (also known as "internal links") in my Markdown document?](https://markdownpad.com/faq.html#markdown-namedanchors)


StartFragment
#### Can I use named anchors (also known as "internal links") in my Markdown document?
> Named anchors allow you to click a link in a document and be taken to a different location within the same document.


Yes, this is possible. Markdown specification allows raw HTML to be used in a Markdown document, so we can use that functionality to insert named anchors.

**Example:**

To get started, you just need to insert some very simple HTML into your document wherever you want to define a destination. This HTML is called a "named anchor", and looks like this:

    <a name="myAnchor"></a>
    

Add that code in front of whatever content you want to "jump" to, like so:

    <a name="myAnchor"></a>
    ## My Header ##
    This is some content in my first section.
    

When your document is converted to HTML, you won't see the `<a name="..."` part anymore, but now you can refer to its specific name from anywhere else in the document.

You can add a link to `myAnchor` in your Markdown document like this:

    [Go To Section One](#myAnchor)
    

> > Note: Make sure to prefix the link with the # symbol.


So to put it all together, a document with named anchors might look like this:

    # Table of Contents
    
    - [Go to Section One](#sectionOne)
    - [Go to Section Two](#sectionTwo)
    
    <a name="sectionOne"></a>
    ## My First Header ##
    This is some content in my first section.
    
    <a name="sectionTwo"></a>
    ## My Second Header ##
    This is some content in my second section.
    

  
EndFragment

