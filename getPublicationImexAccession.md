

Retrieve or assign IMEx accession assigned to an already existing publication record(s) identified by a namespace/accession pair. 

### Arguments
  
 * publication identifier, provided as a namespace/accession pair. Currently only '_pmid_'/<_accession_>  pair is recognized
 * create flag. When set to **true** the method call will generate a new IMEx accession and assign it to the publication record 
 
### Returns
    
 * publication record with updated IMEx accession field


=== Exceptions: ===
  
  * **(6)** - no record(s)
  * **(9)** - no IMEX id
