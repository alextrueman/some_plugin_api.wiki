# Welcome to the some_plugin_api!

There are 4 requests to work with with service.

### Get all analyzed sites for user:

endpoint: `/api/v1/analyzed_sites` (#GET)

example result:

```
[
    {
        "id": 6,
        "status": "rejected",
        "url": "http://kunze.info/gwenn"
    },
    {
        "id": 7,
        "status": "approved",
        "url": "http://okunevashields.info/lorenza_abshire"
    },
]
```

### Request analyzed site

endpoint: `/api/v1/analyzed_sites` (#POST)

required parameters: 
```
site_params[url]:    #url of site
site_params[source]: #source code of site
```

example result:

```
{
    "id": 11,
    "url": "foboobar.com",
    "status": "queued"
}
```

### Request show analyzed site

endpoint: `/api/v1/analyzed_sites/:id` (#GET)

required parameters: 
```
id: #id of analyzed site
```

example result:

```
{
    "id": 11,
    "url": "foboobar.com",
    "status": "queued"
}
```

### Create user

endpoint: `/api/v1/users` (#POST)

required parameters:
```
browser_name: #as identifier of user
```

example result:

```
{
    "id": 8,
    "browser_name": "Google Chrome",
    "auth_token": "9f33224d6bdc58079b66e7442ad43b23",
}
```