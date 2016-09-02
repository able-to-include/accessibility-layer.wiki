# 1 Introduction

[Ariadna Servicios Informáticos S.L. (ASI)](http://www.asi-soft.com) has developed a REST API to use the following accessibility services:
* **Simplext**: provides the functionality of simplifying texts to be more understandable by readers.
* **Text2Picto**: translate text to pictograms to help people with difficulties to understand natural language.
* **Picto2Text**: translate from a pictogram names list to text in the indicated language.
* **Text2Speech**: converts the text to audio speech to allow people with reading difficulties.



## API versioning
In the list below you can find the different API versions that have been released and the changes included for each one of them.
- **Version 2.3** (2016-09-02): Adds support for Picto2Text
- **Version 2.2** (2016-08-04): Adds support for ARASAAC pictogram base (Spanish and English)
- **Version 2.1** (2016-04-07): Adds support for Parallel Text2Picto
- **Version 2.0** (2016-02-04): Developed in **PHP**. Runs over an **Apache Server** and listens on the **port 80**. _The reason of this change comes from the difficulty of some of the project partners who could not connect to our service because of their firewall was blocking connections to port 8080._
- **Version 1.0**: Developed in **J2EE**. Runs over a **Tomcat server** and listen on **port 8080**. 

## API Status
You can easily test the last version [API status](http://al.abletoinclude.eu/status).

# 2 Resources

The API provides three different resources. Each of them supports different languages so in the table below you can see which languages supports each of them.

             | Simplext           | Text2Picto         | Text2Speech        | Picto2Text
------------ | ------------------ | ------------------ | ------------------ | ----------
English :gb: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark:
Spanish :es: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark:
Dutch        | :x:                | :white_check_mark: | :white_check_mark: | :white_check_mark:
French  :fr: | :x:                | :x:                | :white_check_mark: | :x:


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
* type \<beta \| sclera \| arasaac\> ARASAAC option is :new: from version 2.2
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
  "textInput": "Hello world",
  "textSimplified": "",
  "pictos": [
    [
      "http:\/\/webservices.ccl.kuleuven.be\/picto\/sclera\/hallo-zeggen-2.png",
      "hello"
    ],
    [
      "http:\/\/webservices.ccl.kuleuven.be\/picto\/sclera\/aarde-3.png",
      "world"
    ],
    "\n",
    "\n"
  ],
  "audioSpeech": "",
  "status": 200
}
```

## 2.3 Picto2Text (:new: in version 2.3)

To run this service, the developer needs to indicate the parameters text, language and type which can have the values indicated between the < and > signs.

The type indicates the pictogram base selected.

The service will return a response with an empty textSimplified and an empty audioSpeech value.

**Path**: http://al.abletoinclude.eu/Picto2Text.php

**Method**: GET

**Parameters**:
* pictos \<The list of pictogram names\>
* language \<dutch \| english \| spanish\>
* type \<beta \| sclera \>

pictos=man%20drinken%20kleur-rood%20wijn
language=english
type=sclera

**Response**:
```json
{
  "textInput": "",
  "textSimplified": "",
  "pictos": [
    "man",
    "drinken",
    "kleur-rood",
    "wijn"
  ],
  "textFromPictos": "the males drink red wine",
  "audioSpeech": "",
  "status": 200
}
```

## 2.4 Text2Speech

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

