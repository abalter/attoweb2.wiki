1. Make sure the _index.html_ file has the slots you need. For instance:

```html
  <header id="header"></header>
  <main id="main" class="layot"></main>
```

1. Copy major HTML elements from your page into a template. Example:
   Suppose your site has:

```html
<div class="some-content">
   <h1>Container Title</h1>
   <picture class="container-image">
      <img src="the path to image" />
   </picture>
   <h2>Content Title</h2>
   ... lots of paragraphs ...
   <img class="content-image" src="random image" />
   ...
</div>
```

Then create this file:

_templates/stuff.html_
```
{{#data}}
<div class="some-content">
   <h1>{{container_title}}</h1>
   <picture class="container-image">
      <img src="{{container_image_path}}" />
   </picture>
   <h2>{{{content_heading}}}</h2>
   {{{container_content}}}
</div>
{{/data}}
```

And this file:

_content/stuff/config.json_

```json
{
    "slot": "main", 
    "template": "stuff.html",
    "data": {
      "container_title": "The ",
      "main_image": "container_image_path",
      "main_alt_text": "Alt text if you want",
      "sources": [
        {
          "content_name": "container_content",
          "source": "content.md"
        }
      ]
    }
  }
```
 
And this file:

_content/stuff/content.md_
```md
---
content_heading: "Content heading here"
---

## Other heading
Just content
Just content

![image](can use in-place markdown image here)
```

1. If you have to, you can put a slot inside a template. But just make sure that slot is referred to 2nd in the config.json. Example:

_content/_home/config.json
```json
[
  {
    "slot": "main", 
    "template": "content.html",
    "data": {
      "main_title": "The UnCommons",
      "main_image": "images/tree.png",
      "main_alt_text": "A tree",
      "sources": [
        {
          "content_name": "article_content",
          "source": "main.md"
        },
        {
          "content_name": "aside_content",
          "source": "aside.md"
        }
      ]
    }
  },
  {
    "slot": "footer",
    "template": "footer.html",
    "data": [
      {
        "footer_image": "logos/aagu_logo.png",
        "email": "info@aagu.org",
        "footer_content": "Website &copy; 2025. All rights reserved."
      }
    ]
  }
 
]
```

_templates/content.html_
```html
{{#data}}
<h1 class="main-title">{{article_title}}</h1>
<div class="main-image">
  <img src="{{main_image}}" alt="Colorful abstract art">
</div>
<article class="article">
  <h2>{{article_title}}</h2>
  {{{article_content}}}
  <div class="inset">
    <img src="{{inset_image}}" alt="Colorful craft items">
  </div>
</article>

<aside class="aside">
  <h2>{{{aside_title}}}</h2>
  {{{aside_content}}}
</aside>
{{/data}}

<footer id="footer"></footer>  
```