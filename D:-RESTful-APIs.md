### REST Endpoints
The GFE Submission Service supports **POST** requests. **GET**, **PUT**, **PATCH** and **DELETE** are not supported. The responses for each **POST** request will be either a JSON object or an ERROR object.

The request parameters are the same for all requests. At the very minimum you only have to provide a sequence and a locus.  

REQUEST PARAMETERS:  
``` feature_url (string, optional),
    locus (string),
    retry (integer, optional),
    sequence (string),
    structures (boolean, optional),
    verbose (boolean, optional)
```

*** 
#### /gfe
RESPONSE:
```
Gfe {
    sequence (string),
    log (Array[string], optional),
    structure (Array[Structure], optional),
    version (string)
}
Structure {
    accession (integer),
    rank (integer),
    sequence (string),
    term (string)
}
```
***
#### /sequence
RESPONSE:
```
Sequence {
    sequence (string),
    log (Array[string], optional),
    structure (Array[Structure], optional),
    version (string)
}
Structure {
    accession (integer),
    rank (integer),
    sequence (string),
    term (string)
}
```
***
#### /fasta
RESPONSE:
```
SubjectData{
    log (Array[string], optional),
    subjects (Array[Subject]),
    version (string, (string)
}
Subject{
    id (string),
    typingData (Array[TypingData])
}
TypingData{
    locus (string),
    typing (Array[Typing])
}
Typing{
    aligned (number, optional),
    gfe (string),
    imgthla (string, optional),
    structure (Array[Structure], optional)
}
Structure {
    accession (integer),
    rank (integer),
    sequence (string),
    term (string)
}
```
***
#### /hml
RESPONSE:

***
#### /flowhml
RESPONSE:

***
#### ERROR OBJECT
RESPONSE:
```
Error{
    Message (string),
    accession (string, optional),
    file (string, optional),
    gfe (string, optional),
    log (Array[string], optional),
    rank (integer, optional),
    sequence (string, optional),
    term (string, optional),
    type (string, optional),
    version (string)
}
```
***
For a more detailed description of the GFE Submission Service RESTful API refer to [http://service-gfe-submission.readthedocs.io/en/latest/restcalls.html#](http://service-gfe-submission.readthedocs.io/en/latest/restcalls.html#)

