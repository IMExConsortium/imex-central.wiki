[ImexCentral](https://imexcentral.org/icentral) tracks the status of individual publications as they progress through the curation pipelines of the [IMEx Consortium](http://www.imexconsortium.org) partners.  It replaced _RegIMEx_ - the original server that was used to assign unique keys to publications curated within IMEx.  Besides generation of unique, IMEx-wide identifiers, [ImexCentral](https://imexcentral.org/icentral) provides curators with tools supporting collaborative curation efforts. These include the ability to comment on individual publications and 
to exchange supplementary data files.  [ImexCentral](https://imexcentral.org/icentral) can be accessed directly through its own, stand-alone Web interface and also through a set of Web services that can be used to integrate it with curation pipelines of individual databases. 

## Software

   * [Design Goals/Specification ](https://github.com/IMExConsortium/imex-central/wiki/ImexCentral-Design-Goals)
   * [Implementation](https://github.com/IMExConsortium/imex-central/wiki/Implementation)

## User Manuals

   * [GUI User Manual](https://imexcentral.org/icentral/page?id=help)
   * [Web Services User Manual](https://github.com/IMExConsortium/imex-central/wiki/Web-Services-User-Manual)
   * [User Account Conventions](https://github.com/IMExConsortium/imex-central/wiki/User-Account-Conventions)

## Maven artifacts
Relevant [Maven](https://maven.apache.org/) artifacts can be found on the public Archiva repository located at [https://imex.mbi.ucla.edu/archiva](https://imex.mbi.ucla.edu/archiva)

## Server locations
 * Permanent test site is located at [https://imexcentral.org/icentraltest](https://imexcentral.org/icentraltest). It accesses an autonomous, test copy of the database that is not related in any way to the production data.  It can be thus used for extensive testing of the Web service clients, state/transition models, role/privilege arrangements, _etc._  
 * Beta site is located at [https://imexcentral.org/icentralbeta](https://imexcentral.org/icentralbeta). It accesses the production database and thus it should be only used with caution for a limited, preferably read-only, preview of the upcoming features.   
 * Production site is located at [https://imexcentral.org/icentral](https://imexcentral.org/icentral).