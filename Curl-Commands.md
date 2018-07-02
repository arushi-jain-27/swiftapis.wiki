# Basic Curl Commands to Access API Endpoints 

[Executed Curl Commands Screenshots](https://drive.google.com/drive/folders/19OhYUHv0IYyxlEIMWueCB4HrxeIDv-dl)


### Display List of containers

`curl -i <server ip address>:<port no.>/files/info/`
   
Eg:-  `curl -i 10.196.0.56:8000/files/info/`


### Display List of objects inside a container

`curl -i <server ip address>:<port no.>/files/info/<container name>`
   
Eg:-  `curl -i 10.196.0.56:8000/files/info/marktwain`


### View object metadata

`curl -i <server ip address>:<port no.>/files/info/<container name>/<object name>`
   
Eg:-  `curl -i 10.196.0.56:8000/files/info/marktwain/article.pdf`


### Download object

`curl -i <server ip address>:<port no.>/files/info/<container name>/<object name>/download -o "<file.ext>" `

Eg:-  `curl -i 10.196.0.56:8000/files/info/marktwain/article.pdf/download -o "article.pdf"  ` 
   
Note: The object will be downloaded in the current directory where curl is looking into.


### Delete object
   
`curl -i <server ip address>:<port no.>/files/info/<container name>/<object name> -X DELETE`

Eg:-  `curl -i 10.196.0.56:8000/files/info/marktwain/birthday.png -X DELETE`

### Delete container
    
`curl -i <server ip address>:<port no.>/files/info/<container name> -X DELETE`

Eg:-  `curl -i 10.196.0.56:8000/files/info/marktwain -X DELETE`

Note: A container which is not empty cannot be deleted.


### Add/ Update object metadata

`curl -i <server ip address>:<port no.>/files/info/<container name>/<object name> -X POST -d '{"X-Object-Meta-<field name>":"<value of the field>"}'`

Eg:- ` curl -i 10.196.0.56:8000/files/info/swift-container1/swiftfile.txt -X POST -d '{"X-Object-Meta-Name":"swiftfile"}'`


### Remove object metadata

`curl -i <server ip address>:<port no.>/files/info/<container name>/<object name> -X POST -d '{"X-Remove-Object-Meta-<field name>":"x"}'`

Eg:-  `curl -i 10.196.0.56:8000/files/info/swift-container1/swiftfile.txt -X POST -d '{"X-Remove-Object-Meta-Name":"x"}'`


### Create new container

`curl -i <server ip address>:<port no.>/files/info/ -X PUT -d '{"name":"<container-name>"}'`

Eg:-  `curl -i 10.196.0.56:8000/files/info/ -X PUT -d '{"name":"new_cont"}'`


### Add/ Update container metadata
 
`curl -i <server ip address>:<port no.>/files/info/<container name> -X POST -d '{"X-Container-Meta-<field name>":"<value of the field>"}'`

Eg:-  `curl -i 10.196.0.56:8000/files/info/swift-container1/swiftfile.txt -X POST -d '{"X-Container-Meta-Example":"Demo"}'`


### Remove container metadata

`curl -i <server ip address>:<port no.>/files/info/<container name> -X POST -d '{"X-Remove-Container-Meta-<field name>":"x"}'`

Eg:-  `curl -i 10.196.0.56:8000/files/info/swift-container1/swiftfile.txt -X POST -d '{"X-Remove-Container-Meta-Example":"x"}'`

### View container metadata

`curl -i <server ip address>:<port no.>/files/info/<container name>/metadata -X POST -d '{"X-Remove-Container-Meta-<field name>":"x"}'`

Eg:-  `curl -i 10.196.0.56:8000/files/info/swift-container1/metadata -X GET`


### Upload a new Object

`curl --form file=@<path/to/file> <server ip address>:<port no.>/files/info/<container name>/upload`

Eg:- `curl --form file=@desktop/inscription.pdf 10.196.0.56:8000/files/info/swift-container1/upload`

Note: Enter the path relative to the current directory.
