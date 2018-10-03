Update the status of a publication record identified by a namespace/accession pair. 

### Arguments
  
 * publication identifier, provided as a namespace/accession pair. Currently only '_pmid_'/<_accession_> pair is recognized
 * status, provided as a name of a curation/processing state recognized within IMEx Central. Currently recognized states can be found at...

### Returns
    
 * publication record with updated state field


### Exceptions
  
  * **(6)** - no record(s)
  * **(8)** - status unknown
