- this is the web server backend repo for cloud-ladder language, see [cloud-ladder wiki](https://github.com/BIT-SYS/cloud-ladder/wiki/Home) for more infomation about the CL language.
- the server is based on flask web server framework, all the APIs are encapsulated in GET/POST requests.


***

## Supported API Menu
the currently supported APIs are listed in below:
1. Image ➡ Caption Text
    - route "/im2text"
    - store uploaded image in the 'file/image' field of the HTTP requests
    - return the caption raw text as HTTP response, currently there are no additional infomation in the response
2. Audio ➡ Recongnized Text
    - route "/speech_recognition"
    - uploaded audio file should be placed in 'file/audio' field in the requests
    - return the recognized text as HTTP response