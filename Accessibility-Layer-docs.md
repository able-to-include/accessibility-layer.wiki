# 1 Introduction

[Ariadna Servicios Informáticos S.L. (ASI)](http://www.asi-soft.com) has developed a REST API to use the following accessibility services:
* **Simplext**: provides the functionality of simplifying texts to be more understandable by readers.
* **Text2Picto**: translate text to pictograms to help people with difficulties to understand natural language.
* **Text2Speech**: converts the text to audio speech to allow people with reading difficulties.

The API is now on its **version 2.1**.

The **version 2.0** of the _Accessibility Layer_ has been developed using the **PHP** language and runs over an **Apache Server**. The reason of this change comes from the difficulty of some of the project partners who could not connect to the _Accessibility Layer_ because the previous version (1.0), developed in J2EE over Tomcat was listening on port 8080 and their firewall did not allow them to connect to our service.

The _Accessibility Layer_ now runs over the **port 80**.

# 2 Resources

The API provides three different resources. Each of them supports different languages so in the table below you can see which languages supports each of them.

             | Simplext           | Text2Picto         | Text2Speech
------------ | ------------------ | ------------------ | ------------
English :gb: | :white_check_mark: | :white_check_mark: | :white_check_mark:
Spanish :es: | :white_check_mark: | :white_check_mark: | :white_check_mark:
Dutch        | :x:                | :white_check_mark: | :white_check_mark:
French  :fr: | :x:                | :x:                | :white_check_mark:


All this services are now available under the API Root: [http://al.abletoinclude.eu](http://al.abletoinclude.eu).

In the following subsections, you can find how to use each of the services provided by the _Accessibility Layer_.

_Note that the parameters between brackets are optional._

## 2.1 Simplext

To run this service, the developer needs to indicate the parameters text and language which can have the values indicated between the < and > signs.

The service will return a response with an empty pictos list and an empty audioSpeech value.

**Path**: http://al.abletoinclude.eu/Simplext.php

**Method**: GET

**Parameters**:
* text \<The input text you want to simplify\>
* language   | \<english \| spanish\>

**Response**:
```json
{
  "textInput":"Se registraron en España un total de 451 agresiones a facultativos.",
  "textSimplified":"Se registraron en España un total de 451 agresiones a médicos.",
  "pictos":[],
  "audioSpeech":"",
  "status":200
}
```

## 2.2 Text2Picto

To run this service, the developer needs to indicate the parameters text, language and type which can have the values indicated between the < and > signs.

The type indicates the pictogram base selected.

The service will return a response with an empty textSimplified and an empty audioSpeech value.

**Path**: http://al.abletoinclude.eu/Text2Picto.php

**Method**: GET

**Parameters**:
* text \<The input text you want to convert to pictograms\>
* language \<dutch \| english \| spanish\>
* type \<beta \| sclera \>
* \[parallel\] \<true \| false\> :new: in version 2.1

**Response**:
```json
{
  "textInput":"Hello world",
  "textSimplified":"",
  "pictos":[
    "http:\/\/webservices.ccl.kuleuven.be\/picto\/sclera\/hallo-zeggen-2.png",
    "http:\/\/webservices.ccl.kuleuven.be\/picto\/sclera\/aarde-3.png",
    "\n",
    "\n"
  ],
  "audioSpeech":"",
  "status":200
}
```

**Response (parallel)**:
```json
{
  "input": "hello world.",
  "output": [
    ["http://webservices.ccl.kuleuven.be/picto/sclera//hallo-zeggen-2.png","hello"],
    ["http://webservices.ccl.kuleuven.be/picto/sclera//aarde-3.png","world"],
    "\n",
    "\n"
  ]
}
```


## 2.3 Text2Speech

To run this service, the developer needs to indicate the parameters text and language which can have the values indicated between the < and > signs.

The service will return a response with an empty pictos list and an empty textSimplified value.

**Path**: http://al.abletoinclude.eu/Text2Speech.php

**Method**: GET

**Parameters**:
text \<The input text you want to convert to pictograms\>
language \<english \| spanish \| french\>

**Response**:
```json
{
  "textInput":"Good morning",
  "textSimplified":"",
  "pictos":[],
  "audioSpeech":"http:\/\/able2include.teamnet.ro:8090\/AudioFiles\/3c1tqgevlih2wli3.mp4",
  "status":200
}
```

# 3 Error codes

The below presents the possible error codes that the _Accessibility Layer_ can return and their description.

Code | Error description
---- | -----------------
200  | Everything OK
408  | Exceed the maximum time
451  | No InputText has been introduced
452  | No Language has been introduced
453  | No Picto database has been introduced
454  | No InputText or Language has been introduced
455  | No Inputtext, Language or Picto database has been introduced
456  | No Language or Picto database has been introduced
457  | No Inputtext or Picto database has been introduced
458  | Language is not valid
459  | Picto database is not valid
460  | Parallel indicator must be "true" or "false". :new: in version 2.1

