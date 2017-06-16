### REST Endpoints
The GFE Submission Service supports **POST** requests. **GET**, **PUT**, **PATCH** and **DELETE** are not supported. The responses for each **POST** request will be either a JSON object or an ERROR object.  

*** 
#### /gfe
REQUEST PARAMETERS:  
``` feature_url (string, optional),
    locus (string),
    retry (integer, optional),
    sequence (string),
    structures (boolean, optional),
    verbose (boolean, optional)
```
At the very minimum you only have to provide a sequence and a locus.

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
REQUEST:
```
feature_url (string, optional),
locus (string),
retry (integer, optional),
gfe (string),
structures (boolean, optional),
verbose (boolean, optional)
```
At the very minimum you only have to provide a gfe annotation and a locus.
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
REQUEST:
```
feature_url (string, optional),
locus (string),
retry (integer, optional),
file (file),
structures (boolean, optional),
verbose (boolean, optional)
```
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
REQUEST:
```
feature_url (string, optional),
locus (string),
retry (integer, optional),
file (file),
type (string, optional),
structures (boolean, optional),
verbose (boolean, optional)
```
RESPONSE:
The response from the hml API is either a SubjectData object or an error object. The Subject object id will be the subject ids in the HML file. The type parameter allows you to specify either JSON or HML output. The default for type is JSON. If you chose HML as the output then the GFE annotation will be included within typing element in the HML file as a new allele-assignment.

***
#### /flowhml
RESPONSE:
This API does the same as hml API but it runs significantly faster and the structure object for each feature will not be returned. The response from the flowhml API is either a SubjectData object or an error object. The Subject object id will be the subject ids in the HML file. The type parameter allows you to specify either JSON or HML output. The default for type is JSON. If you chose HML as the output then the GFE annotation will be included within typing element in the HML file as a new allele-assignment.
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

