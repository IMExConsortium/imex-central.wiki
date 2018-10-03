Creates a new publication record based on information retrieved directly from 
[PubMed][http://www.ncbi.nlm.nih.gov/pubmed]. Thus it is possible the request 
might fail simply due to a malfunction of the relevant 
[Web services](http://www.ncbi.nlm.nih.gov/entrez/query/static/esoap_help.html) 
provided by [NCBI](http://www.ncbi.nlm.nih.gov). The record owner field is set 
to the service client user, the status field is set to _PreQueue/NEW_.  

### Arguments
  
 * publication identifier, provided as a namespace/accession pair. Currently only {{{'pmid'}}}/<''accession''> pair is recognized

### Returns
    
 * publication record - newly created or already existing



### Exceptions
  
  * **(7)** - record not created
