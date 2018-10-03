Current specification of the web services provided by the IMEx Central site is provided
in the form of a [WSDL](http://www.w3.org/TR/wsdl) file:  

  * WS v1.0: https://imexcentral.org/icentral/ws-v10?wsdl
  * WS v2.0: https://imexcentral.org/icentral/ws-v20?wsdl

## Versioning
  
Service version is returned by calling [getServerStatus](https://github.com/IMExConsortium/imex-central/wiki/getServerStatus) method. Major releases (1.x, 2.x, ...)
are API-compatible (ie any 1.x-based client can call any 1.x service). Minor versions correspond
to the server implementation updates.

## Endpoints

Service endpoints are located at:

  * WS v1.0: https://imexcentral.org/icentral/ws-v10
  * WS v2.0: https://imexcentral.org/icentral/ws-v20

  * WS v1.0: https://imexcentral.org/icentralbeta/ws-v10 (depreciated; will go off-line 2013/11/01)
  * WS v2.0: https://imexcentral.org/icentralbeta/ws-v20 (depreciated; will go off-line 2013/11/01)


Unversioned endpoints ( e.g. https://imexcentral.org/icentral/ws) currently default to WS v1.0.

## Client authentication

In order to gain access to the IMEx Central Web services the identity of the user accessing 
the server must be verified. The user name used for authentication is then used to establish
ownership of the newly created publication records and to limit access to the individual 
records, as specified in the Access Control List (ACL).  
 
[HTTP basic authentication](http://en.wikipedia.org/wiki/Basic_access_authentication) over 
a secure [HTTPS](http://en.wikipedia.org/wiki/Https) communication channel is used. NOTE: In 
case a Java client is used, SSL certificate must be downloaded from the server and made 
available to the client's SSL-layer library as described [here](https://github.com/IMExConsortium/imex-central/wiki/SSL-Client-Configuration).   
 
## Methods

### Server Status

 * [getServerStatus](https://github.com/IMExConsortium/imex-central/wiki/getServerStatus) (since WS 1.0)

### Publication Management

 * [createPublicationById](https://github.com/IMExConsortium/imex-central/wiki/createPublicationById) (since WS 1.0)
 * [updatePublicationStatus](https://github.com/IMExConsortium/imex-central/wiki/updatePublicationStatus) (since WS 1.0)
 * [getPublicationById](https://github.com/IMExConsortium/imex-central/wiki/getPublicationById) (since WS 1.0)
 * [getPublicationImexAccession](https://github.com/IMExConsortium/imex-central/wiki/getPublicationImexAccession) (since WS 1.0)
 * createPublication (''not implemented'') 
 * [getPublicationByOwner](https://github.com/IMExConsortium/imex-central/wiki/getPublicationByOwner) (since WS 1.0; implemented in WS v2.0; NOTE: method signature changed in WS v2.0)
 * [getPublicationByStatus](https://github.com/IMExConsortium/imex-central/wiki/getPublicationByStatus) (since WS 1.0 implemented in WS v2.0; NOTE: method signature changed in WS v2.0)
 * queryPublication (''not implemented'') 
 * updatePublication (''not implemented'')
 * [updatePublicationIdentifier](https://github.com/IMExConsortium/imex-central/wiki/updatePublicationIdentifier) (since WS 1.0)
 * [updatePublicationAdminUser](https://github.com/IMExConsortium/imex-central/wiki/updatePublicationAdminUser) (since WS 1.0)
 * [updatePublicationAdminGroup](https://github.com/IMExConsortium/imex-central/wiki/updatePublicationAdminGroup) (since WS 1.0)

### Attachment Management (introduced in WS 2.0)

 * [addAttachment](https://github.com/IMExConsortium/imex-central/wiki/addAttachment) (since WS 2.0)
 * [getAttchmentById](https://github.com/IMExConsortium/imex-central/wiki/getAttchmentById) (since WS 2.0)
 * [getAttachmentByParent](https://github.com/IMExConsortium/imex-central/wiki/getAttachmentByParent) (since WS 2.0)
 * queryAttachment (''not implemented'')
 * dropAttachment (''not implemented'')

Every method returns information about one or more publication records or throws a predefined 
[service fault](https://github.com/IMExConsortium/imex-central/wiki/WSFaultCodes).

## Clients

 * a simple [perl-based client](https://imex.mbi.ucla.edu/trac/imexcentral/browser/trunk/scripts/client.pl)

## Use Cases
  
 * create a record corresponding to an already published article with [PMID](http://en.wikipedia.org/wiki/PMID) identifier already assigned 
 * update curation/processing status of a publication, given its [PMID](http://en.wikipedia.org/wiki/PMID)identifier
 * assign IMEx accession to a publication, given its [PMID](http://en.wikipedia.org/wiki/PMID) identifier
 * find existing publication record, given its [PMID](http://en.wikipedia.org/wiki/PMID) identifier
 * find existing publication record, given its IMEx accession



