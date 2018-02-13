# Pages - Developer Guide

This file includes all the information you need to know about RHOCI web pages & views.


* How do I add a new page?

```
* Create the html template in rhoci/rhoci/templates/<new_page_name>.html that defines how the page looks like

If you add an entire new view:

    * Add a new entry in rhoci/rhoci/views/__init__.py
    * Add a new view in rhoci/rhoci/views/<new_page_name>.html
    * Add a new item to 'views' variable in rhoci/rhoci/web.py

* Add it to the navigation bar as described in next question
```

* How do I add a new tab in navigation bar?

```
You add it [navbar.html](https://github.com/bregman-arie/rhoci/blob/master/rhoci/templates/navbar.html)
More specifically under <ul class="nav navbar-nav navbar-primary">
Just note if you want to add it to existing dropdown or as a new button.
```
