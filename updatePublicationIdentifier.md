Update identifier of a publication record identified by a namespace/accession pair. 

### Arguments
  
 * publication identifier, provided as a namespace/accession pair. Supported identifiers:
    * '_imex_' 
    * '_pmid_'
    * '_doi_'

 * new namespace/accession pair. Mutable identifiers:
     * '_pmid_'
     * '_doi_'
     

### Returns
    
 * publication record with updated state field


### Exceptions
  
  * **(6)** - no record(s)
  * **(8)** - status unknown
