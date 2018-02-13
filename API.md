# API - Developer Guide

This file includes all the information you need to know about RHOCI API.


* Where the API is defined?

```
API is in [views/home.py](https://github.com/bregman-arie/rhoci/blob/master/rhoci/views/home.py) at the moment.
```

* How do I add something new to the API?

```
Here is an example for adding API for releases

@auto.doc(groups=['release', 'public'])
@home.route('/v2.0/releases', methods=['GET'])
def list_releases():
    """Returns all the releases in the DB."""
    releases = [i.serialize for i in models.Release.query.all()]

    return jsonify(releases=releases) 

auto.doc is for having automated documentation in dashboard for this API
Next we define the route (how people can use it) you can see that accessing /v2.0/releases will execute this function
Next is definition of what will happen when user access this API. Just note that you need to return the result in JSON.
```
