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

### test1.md
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/r1.PNG?alt=media&token=850f47ea-0a3c-43b0-a1e1-6cc44d02eb92)

```
# Get user information by ID

This can be run with `silk -silk.url="http://localhost:9001"`

## `GET user?id=1`

Perform a find user information with id `1`.

===

* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
    ```
{"id":1,"firstname":"Jack","lastname":"Parker"}
    ```
```

![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/1.PNG?alt=media&token=770e7640-eafc-48d6-90f6-cfc949612e4e)

### test2.md
![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/r2.PNG?alt=media&token=3e101de9-4e49-4158-92ed-0f3d82765242)
```
# Get user information by ID

This can be run with `silk -silk.url="http://localhost:9001"`

## `GET users?page=10&item_per_page=30`

Perform a find users information with id `271` to  `300`.

===

* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
    ```
[{"id":271,"firstname":"Antonio","lastname":"Burton"},{"id":272,"firstname":"Virginia","lastname":"Johnson"},{"id":273,"firstname":"Chris","lastname":"Payne"},{"id":274,"firstname":"Thomas","lastname":"Nichols"},{"id":275,"firstname":"Lillian","lastname":"Cooper"},{"id":276,"firstname":"Henry","lastname":"Carter"},{"id":277,"firstname":"Phyllis","lastname":"Patterson"},{"id":278,"firstname":"Juan","lastname":"Weaver"},{"id":279,"firstname":"Billy","lastname":"Harvey"},{"id":280,"firstname":"Benjamin","lastname":"Meyer"},{"id":281,"firstname":"Charles","lastname":"Richardson"},{"id":282,"firstname":"Stephanie","lastname":"Peterson"},{"id":283,"firstname":"Tina","lastname":"Moore"},{"id":284,"firstname":"Gary","lastname":"Perkins"},{"id":285,"firstname":"Earl","lastname":"Jordan"},{"id":286,"firstname":"Christine","lastname":"Mcdonald"},{"id":287,"firstname":"Eric","lastname":"Stevens"},{"id":288,"firstname":"Amy","lastname":"Morrison"},{"id":289,"firstname":"Ernest","lastname":"Lewis"},{"id":290,"firstname":"Robert","lastname":"Jones"},{"id":291,"firstname":"Julia","lastname":"Woods"},{"id":292,"firstname":"Lois","lastname":"Wallace"},{"id":293,"firstname":"Chris","lastname":"Ferguson"},{"id":294,"firstname":"Aaron","lastname":"Harvey"},{"id":295,"firstname":"Peter","lastname":"Mills"},{"id":296,"firstname":"Tammy","lastname":"Kelly"},{"id":297,"firstname":"Mark","lastname":"Stone"},{"id":298,"firstname":"Kelly","lastname":"Ray"},{"id":299,"firstname":"Sharon","lastname":"Richards"},{"id":300,"firstname":"Andrea","lastname":"Knight"}]
    ```
```

![](https://firebasestorage.googleapis.com/v0/b/sampletest-5f46a.appspot.com/o/2.PNG?alt=media&token=ef097481-fa90-4f80-a05e-5ac524152862)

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