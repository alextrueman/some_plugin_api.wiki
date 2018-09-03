# Welcome to the some_plugin_api!

There are 4 requests to work with with service.

### Get all analyzed sites for user:

endpoint: `/api/v1/analyzed_sites` (#GET)

example result:
```
{
    "analyzed_sites": [
        {
            "id": 6,
            "url": "http://kunze.info/gwenn",
            "hexdigest": "c46a0309177e19a5f15a88f5a8797935755c1c53",
            "source": "<!doctype html>
                      <html>
                      <head>
                          <title>Example Domain</title>

                          <meta charset="utf-8" />
                          <meta http-equiv="Content-type" content="text/html; charset=utf-8" />
                          <meta name="viewport" content="width=device-width, initial-scale=1" />
                          <style type="text/css">
                          body {
                              background-color: #f0f0f2;
                      ...
                      ",
            "created_at": "2018-09-03T14:50:14.854Z",
            "updated_at": "2018-09-03T14:50:14.854Z",
            "status": "queued"
        },
        {
            "id": 7,
            "url": "http://okunevashields.info/lorenza_abshire",
            "hexdigest": "1940182416b2288a67f662a74178fd71a517048d",
            "source": "<!doctype html>
                      <html>
                      <head>
                          <title>Example Domain</title>

                          <meta charset="utf-8" />
                          <meta http-equiv="Content-type" content="text/html; charset=utf-8" />
                          <meta name="viewport" content="width=device-width, initial-scale=1" />
                          <style type="text/css">
                          body {
                              background-color: #f0f0f2;
                      ...
                      ",
            "created_at": "2018-09-03T14:50:14.865Z",
            "updated_at": "2018-09-03T14:50:14.865Z",
            "status": "queued"
        }
    ]
}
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
    "hexdigest": "1b9cf762e7c6d1d7f0eba3e47cb241b1655b7795",
    "source": "<!doctype html>
              <html>
              <head>
                  <title>Example Domain</title>

                  <meta charset="utf-8" />
                  <meta http-equiv="Content-type" content="text/html; charset=utf-8" />
                  <meta name="viewport" content="width=device-width, initial-scale=1" />
                  <style type="text/css">
                  body {
                      background-color: #f0f0f2;
              
              "
    "created_at": "2018-09-03T15:08:20.104Z",
    "updated_at": "2018-09-03T15:08:20.104Z",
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
    "hexdigest": "1b9cf762e7c6d1d7f0eba3e47cb241b1655b7795",
    "source": "<!doctype html>
              <html>
              <head>
                  <title>Example Domain</title>

                  <meta charset="utf-8" />
                  <meta http-equiv="Content-type" content="text/html; charset=utf-8" />
                  <meta name="viewport" content="width=device-width, initial-scale=1" />
                  <style type="text/css">
                  body {
                      background-color: #f0f0f2;
              
              "
    "created_at": "2018-09-03T15:08:20.104Z",
    "updated_at": "2018-09-03T15:08:20.104Z",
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
    "created_at": "2018-09-03T15:17:16.750Z",
    "updated_at": "2018-09-03T15:17:16.750Z"
}
```