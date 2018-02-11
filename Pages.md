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
