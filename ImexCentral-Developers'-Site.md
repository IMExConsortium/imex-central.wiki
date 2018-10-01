
# ImexCentral Developers' Site

[ImexCentral](https://imexcentral.org/icentral) tracks the status of individual publications as they progress through the curation pipelines of the [IMEx Consortium](http://www.imexconsortium.org) partners.  It replaced ''RegIMEx'' - the original server that was used to assign unique keys to publications curated within IMEx.  Besides generation of unique, IMEx-wide identifiers, [ImexCentral](https://imexcentral.org/icentral) provides curators with tools supporting collaborative curation efforts. These include the ability to comment on individual publications and 
to exchange supplementary data files.  [ImexCentral](https://imexcentral.org/icentral) can be accessed directly through its own, stand-alone Web interface and also through a set of Web services that can be used to integrate it with curation pipelines of individual databases. 

# Software

   * [wiki:Design Design Goals/Specification]
   * [wiki:Implementation Implementation]

# User Manual ==

   * [wiki:GuiManual GUI User Manual]
   * [wiki:WsManual Web Services User Manual]
   * [wiki:UserAccounts User Account Conventions]

# Source Code Access

The source code of the is available from a [http://subversion.tigris.org/ subversion] 
repository located at https://imex.mbi.ucla.edu/svn/central. The most recent version of 
the code can be checked out from the trunk directory:

{{{
svn co https://imex.mbi.ucla.edu/svn/central/trunk central
}}}

NOTE: Anonymous (i.e. unlogged) users can only check the code out. Please email lukasz@mbi.ucla.edu if you would like write access. 

Relevant [wiki:Maven_artifacts Maven artifacts] can be found on the public Archiva repository located at [http://imex.mbi.ucla.edu/archiva]

# Server locations

 * Bleeding-edge developer's version can be found (if up - it's my - lukasz@mbi.ucla.edu - personal working copy ;o) at http://dip.doe-mbi.ucla.edu:55508/icentral
 * Permanent test site is located at [https://imexcentral.org/icentraltest]. It accesses an autonomous, test copy of the database that is not related on any way to the production data.  It can be thus used for extensive testing of the Web service clients, state/transition models, role/privilege arrangements, ''etc.''     
 * Beta site is located at [https://imexcentral.org/icentralbeta]. It accesses the production database and thus it should be only used with caution for a limited, preferably read-only, preview of the upcoming features.   
 * Production site will be located at !https://imexcentral.org/icentral (once it is up).

