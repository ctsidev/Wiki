# How to process an XDR Request intake

### This is a walk through to address the XDR intake process and help to gain an optimal understanding of the request, identify any potential missing data elements or information from the requestor and set up the project to work on the actual data extraction.

##  Instructions

Start by reviewing the following elements in the request

1. **Identify the consults folder and Jira entry for the project.** If there isn’t one, request it/them from the consultant involved in the case
2. **Review existing documentation:** Data Extraction Template (DET), Data Usage Agreement (DUA) and any other document/screenshot provided by the requestor/consultant.
    1. Take a second to check the DUA for the “***Estimated Number of Patients requested***” amount and make sure that we do not provision data beyond this threshold without the proper approval from the IRB.
3. **Confirm cohort definition:** Do you have everything that you need? 
    1. *Inclusion:* Does it include all the necessary information (coding, time-frame, i2b2 query name, i2b2 query saved as dataset ...) 
    2. *Exclusions:* are there any exclusion criteria? Is it properly documented/explained?
    3. *Controls group:* is it requested? If so, what's the matching criteria and the ratio of how many patients are needed?
    4. *Confirm date range for cohort identification.*
4. **Is this a recruitment project? **Below is a list of relevant question for this kind of request:
    1. Is REDCAP set up for it or is it going into ULEAD?
        1. If REDCAP is selected use the Size calculator to gauge if the dataset will be the appropriate size. DOMSTATS recommends \< 50MB. Calculator file is under \[**I:\\Bell\\\_BIP\\ConsultsREDCAP\_Size\_Calculator.xlsx**\] \*(it’s not 100% completed but it should still work for this purpose)
    2. Batches 250/500 or full delivery? How many patients are expected?
        1. If batches are being used, Is there a specific criteria to select them or is it random?
    3. Do they only need the contact information. or are other elements needed as well (encounters/diagnosis? Try to understand what the recruitment process looks like to make our work serves this purpose.
    4. Ask PI if they need a merge list - If so, you can use the following code and deliver to Box project folder.  No need to add this to the data dictionary as study team will simply use this as a mail merge list, since they cannot export from ULEAD.  Study team can use ip\_patient\_id to link to ULEAD data.
        - select distinct xref.study\_id ip\_patient\_id, pat\_name  
		,address\_1 || case when address\_2 is not null then ', ' || address\_2 else null end  
		 || ', ' || city || ', ' || state || ' ' || zip as address  
		,home\_phone,cell\_phone	,work\_phone,email  
	from xdr\_123456\_demoi d  
	join xdr\_124356\_coh\_patonly xref on d.study\_id = xref.study\_id  
	order by xref.study\_id
5. **Confirm data delivery mechanism and ask Consultant to validate that it’s available:**
    1. *ULEAD*: has the request been made by the consultant? Check the link below to our own ULEAD documentation.  Remember to create the project folder in the internal ULEAD environment.
    2. *REDCAP:*
        1. Who is in charge of loading the data? DOMSTATS, the PI after data manipulation in ULEAD, us?
        2. Has the REDCAP project already been created?  If so, and we are responsible for the load, please request PI to grant the assigned programmer access to the REDCap project.
    3. *HealthBox*: 
        1. Is there one folder already in place? Whoever is delivering the data needs access to it 
        2. **There shouldn’t be PHI going into Box **except under special circumstances that the consultant should be aware of.
6. **Confirm data extraction template items:**
    1. *Identifiers*: the goal here is to avoid disclosing PHI unless is needed. For instance, does the requestor need contact info for the patient if they are not doing outreach/recruitment? Would it make sense to provide the Social Vulnerability Index even if it’s not selected?
    2. *Confirm that the selected elements* shall have individual fields marked as well. Otherwise we will default to all
    3. Are there *comments *in the elements that seem out of place and prompt for a follow up question?
    4. Again, are *any elements missing* that you think would benefit the investigator, or are there any element selected that seem unnecessary? (keep in mind our goal or reducing PHI sharing when not needed)
    5. Is the *extraction driven *by patient or by encounter?
    6. If *pathology and/or imaging data are requested*, will the Pathology/Imaging Honest Broker need to be notified to request further data?  If so, inform the investigator that selections will need to be made after data delivery.  Refer to <https://uclabip.atlassian.net/wiki/spaces/UBIG/pages/670007297/Useful+Queries+and+Other+Resources#Pathology-HonestBroker-Accession-Numbers>  and/or <https://uclabip.atlassian.net/wiki/spaces/UBIG/pages/670007297/Useful+Queries+and+Other+Resources#Imaging-HonestBroker-Accession-Numbers> 
    7. *Confirm extraction date range.*
7. **Data Size check:** if you anticipate the request to yield a large amount of data and. You could use the Size calculator in E:\\Projects\\REDCAP\_Size\_Calculator.xlsx a large cohort in combination with unstructured data elements (ex notes) would also be a good indicator.
    1. **ULEAD** we must notify Cao, Jennifer <JenniferCao@mednet.ucla.edu> (OHIA/ULEAD) so she can anticipate this when creating the ULEAD environment and deploy a “Desktop” VDI instead of just the apps version of ULEAD.
    2. **REDCAP:** we must ask them to reconsider to use UELAD and assist with that process.
8. **Document this process in **[**Monday.com**](https://ucsd-group.monday.com/boards/4006397717)


**QUICK COPY:**

- Project Folder:
- Documentation:
- Cohort Definition:
- Recruitment?
- Number of Patients Requested:
- Delivery System:
- Date Range
- Tables Provided:


Remember that we need to make sure that we have all the elements necessary to identify the cohort and execute the data extraction. Ultimately, if the project seems like it prompts too many questions, prepare a summary of them and ask to schedule a meeting with the requestor (include the consultant and myself in that process).



As we make progress in the request, we shall warn the PI and the consultant once the 15 hours threshold has been meet for billing purposes. This is part of the agreement with investigators when they agree to our services.

##  Related articles

The content by label feature automatically displays related articles based on labels you choose. To edit options for this feature, select the placeholder and tap the pencil icon.
