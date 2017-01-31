## Testing API with Silk

* Download and Install [Go](https://golang.org/dl/)
* Setup Git path

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/client1.png?alt=media&token=ef8a2c72-c92d-419d-afdd-8c6268ac61af)

* Create a folder to be a workspace

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/setworkspace.png?alt=media&token=ad067349-4c99-400f-885f-a1b8cb282873)

* Setup gopath and download silk

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/client2.png?alt=media&token=a3530483-b1cb-41ff-b807-7078c2f3938c)

* Access bin folder that just downloaded

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/client3.png?alt=media&token=c1e89082-ce24-4821-a6a7-de4332c0e963)

* Download stubby4j jar file [here](http://search.maven.org/#search%7Cga%7C1%7Cstubby4j)
* Start stubby4j

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/serverside.png?alt=media&token=c49c8a5d-21ed-4f0b-9306-df7ed307defc)

* Start Silk

![](https://firebasestorage.googleapis.com/v0/b/gpsprojecttest.appspot.com/o/client4.png?alt=media&token=d2646c3a-be36-4b9e-91db-b63cf92cdd49)

======

### response.json   
```
{"id": 1, "name": "somkiat1"}
```

### get_user_by_id.md
```
# Get user information by ID

This can be run with `silk -silk.url="http://localhost:8882"`

## `GET user/1`

Perform a find user information with id `1`.

===

* `Status: 200`
* `Content-Type: "application/json"`
    ```
{"id": 1, "name": "somkiat1"}
    ```
```

### test.yaml
```
-  request:
      method: GET
      url: /user/1

   response:
      status: 200
      headers:
         content-type: application/json
      file: response.json
```