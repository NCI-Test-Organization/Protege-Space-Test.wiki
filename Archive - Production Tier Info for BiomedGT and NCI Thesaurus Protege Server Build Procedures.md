# Archive - Production Tier Info for BiomedGT and NCI Thesaurus Protege Server Build Procedures

<a id="ArchiveProductionTierInfoforBiomedGTandNCIThesaurusProtegeServerBuildProcedures-ProductionTierInfoforBiomedGTandNCIThesaurusProtégéServerBuildProcedures"></a>

# Production Tier Info for BiomedGT and NCI Thesaurus Protégé Server Build Procedures

Production builds usually involve transferring a tested version of a build from a lower tier to production (usually the QA tier), using a secure shell client. Upon transferring the folders, careful configuration will have to be performed in order to have the new version run smoothly. Follow instructions for Protege Software Updates, or Protege Software Updates & Configuring a New Database Project if there is a change to the production database schema.

The directory structure in Production differs from the other tiers. The directory structure also differs within production between the BiomedGT and NCI Thesaurus instances, but that's not all. The username to access either instance also differ. Below is Production specific info:

- Server Address: cbiows501.nci.nih.gov:2633
- RMI Registry Port (BGT): 2633
- RMI Server Port (BGT): 1524
- RMI Registry Port (NCIt): 2822
- RMI Server Port(NCIt): 2824
- Username: xxxxxx (Obtained from system admin)
- Password: xxxxxx (Obtained from system admin)
- Explanation server port (BGT): 8090
- Explanation server port (NCIt): 8092

Protégé Production database info:

- Database address: cbiows501.nci.nih.gov:3610
- Database name (BGT): protégé
- Database name(NCIt): ncit_demo
- Username: xxxxxx (Obtained from system admin - same username for BGT and NCIt instance)
- Password: xxxxxx ((Obtained from system admin - same username for BGT and NCIt instance)

The directory for Production environment where the Protégé packages (Client, Server, and Explanation folders) are stored is **/usr/local/protégé/ (BGT),** and **/usr/local/protegeqa/ (NCI Thesaurus)**.
