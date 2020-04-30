
Architecture Design Document 
Table of Contents
•	1.1 Purpose
•  2. Project Overview 
•	2.1 Design Scope 
o	2.1.1 In Scope
o	2.1.2 Out Of Scope
o	2.1.3 Assumptions
•	2.2 Definitions, Acronyms, and Abbreviations
•	2.3 MF Elimination Road Map
•  3. Architectural Constraints 
•	3.1 Security
•	3.2 Size and Scalability
•	3.3 Other Design Constraints
•	3.4 Data Retention, Archiving and Backup
•	3.5 Disaster Recovery (create a standard statement)
•  4. Technology Architecture 
•	4.1 ASCII to EBCDIC (and vice-versa) conversion 
•	4.2 Environments
•	4.3 Technology View – Mainframe Elimination Project 
o	4.3.1 Programming Framework:
o	4.3.2 Development Tools:
o	4.3.3 Programming Language:
o	4.3.4 Database
o	4.3.5 Scheduling
•	4.4 Reusable Components
•  5. References 
•  6. Table of Reviewers and Approvals 
•  7. List of Attachments 
Solution Designs
•	Architecture Design - ASO Billing
•	Architecture Design - ITS Processing
•	Architecture Design - Table Load, Update, & Purge
•	Architecture Design - PeopleSoft Update
•	Architecture Design - Membership Update
•	Architecture Design - Payments
•	Architecture Design - Member Payments
Initiative Name	Mainframe Elimination - Engagement
Version	1.00
Status	APPROVED
Author / Owner	Vineet Rajput 

Approval Date	20 Dec 2019 
1. Introduction
Architecture design phase is to derive solution architecture for each application in scope for the Mainframe Elimination, Depending on the target architecture, many mainframe components could be merged and designed into a single target application or one job/program split into more modular reusable components, The architecture will factor into the functionalities of mainframe components and other utilities used at present and which would be converted or retro fitted based on the target client server system. End goal was to define a meaningful target state architecture. 
1.1 Purpose
This document provides a comprehensive architectural overview of the Mainframe Elimination Architecture Project solution, using a number of different architectural views to depict different aspects of the solution. It is intended to capture and convey the significant architectural decisions which have been made on the system.
2. Project Overview
The Mainframe Elimination Project is aimed at sun-setting Mainframe from Healthnow Infrastructure. The Architecture phase of the project is aimed at defining the solution architecture and development guidelines for the Software Migration phase of the Elimination project.
2.1 Design Scope
The design scope covers the programs that are need to be migrated as part of the project. This includes the business areas specified in the scope section
2.1.1 In Scope
The areas in scope include

 
1.	ASO Billing
2.	ITS Processing
3.	Client Server Table Load, Update, and Purge
4.	PeopleSoft Update
5.	Membership Update
6.	Member Pay Info
7.	Payments (Analyzed and determined to be Out of Scope)

2.1.2 Out Of Scope
•	Modification of any upstream or downstream programs
•	Any functional changes to the existing programs
•	Reports (On detailed analysis determined to be out-of-scope)
•	Mainframe Archived data conversion is out of scope in this Phase-1. 
2.1.3 Assumptions
•	Processing will be done on each record without considering the sequence in which it arrives. Sequencing if any is required will be handled externally or explicitly stated in business requirements.
•	LogTrace service already exists
•	File Backup and retention methodology is already defined and will be reused where necessary
•	The architecture and design is done based on the knowledge available from programs and SMEs at time of design. A rework may be required if significant additional facts come to light at a later stage.
•	Current optimizations e.g. bulk commit will be utilized as appropriate to maintain performance
•	Current state program level logic will be reviewed and documented during the design for each story. Logic will be signed off as part of story grooming.
•	All data will be sourced from the System Of Record (e.g. Facets, UCDS) unless business reasons require us to do otherwise.
2.2 Definitions, Acronyms, and Abbreviations
Term	Definition
ASO Claims	Administrative Service Only Claims (e.g. self-insuring employers)
DF	Disposition format
Facets	Cognizant (Trizetto) Healthcare System
GME	General Medical Expenses billing (Charges to be paid back to state)
ITS	Interplan Teleprocessing System (Connection with different BCBS plans)
Home	Another Blue process our claim
Host	We run claims for other Blue plans
PX	Plan Connexion
RFs	Reconciliation Format for payment
RPA	Reporting Per Actuarial- Member RPA, RPA Claims,
SCCF	Standard Claim Collection Facility- 17 digit number used by BCBS
SF	Submission Format
UCDS	Universal Claim Disbursement System
XC	Facets claims module- Unknown claim basket/ DB
2.3 MF Elimination Road Map
 
3. Architectural Constraints
This section describes the software requirements and objectives that have some significant impact on the architecture. To help the reader better understand the architectural goals and constraints, write an overview leading into the following sections.
3.1 Security
1.	These are mostly batch programs executed within the Healthnow internal infrastructure. The programs will not be accessible to external access and will be protected by the Healthnow perimeter access controls.
2.	Access to any services implemented as part of this solution will also be restricted to programs within the restricted subnet executing the batch programs.
3.	Information Masking for PHI will be addressed as part of Test Data Management (TDM) project.
4.	RACF security and user profile migration to client server system is out of scope for this elimination program.  Jobs will be running under service accounts. Discussed in detail and HN confirmed this point over the meeting.
5.	No specific requirements for Client Server LOGIN services,  Existing model to continue. 
6.	Information Access Control within files and databases is not impacted by this migration.
3.2 Size and Scalability
1.	The programs will execute in a time comparable to the performance of the existing mainframe batch programs
2.	The programs will be implemented in a way to allow both horizontal and vertical scalability as required by growth in the business and data volume
Job/ Program Name	Volume of records
(Typical/ Max)	Execution Duration
(Typical/ Max)
ITS Jobs	500K max	 < 1min 
Other Jobs	TBD	20-30 mins
 		
3.3 Other Design Constraints
The current batch programs ensure that in case of a failure or incomplete execution the program can be restarted without losing any records.
The future state solution should also ensure that the processes can be restarted without losing or duplicating any data.
3.4 Data Retention, Archiving and Backup
1.	The programs in scope are “transition” programs and thus have no data retention, archiving, or backup requirements
2.	Data is retained either in source or target systems.
3.	In case of an event that the transition data is lost, same would be generated from the source systems
4.	For any files that are backed-up and viewed, the programs will follow the framework & patterns already identified in reference architecture
5.	Vira will identify all the Data Retention data sets from the scope of the jobs given and document it.  HNNY will identify a process for client server data retention model 
6.	All the back up steps identified and documented. Future state will consider this input during HLD and make a provision of it
7.	 GDG file retention is at file level.  In the future state, database would be backed up after elimination of files and temp files.  HLD/LLD design considerations should consult end user of DATA OWNER and finalize the data retention.
JOBs	Program	PROC NAME	STEP NAME	GDG NAME	Comments
I1024/I1024A	SAS	IT102402	ISA082	CORE.ISA08230(+1)	ADD TRAILER RECORD to CORE.I1024S2A 
I1025	SAS	IT102501	ISA082	CORE.ISA08240(+1)	ADD TRAILER RECORD to CORE.I1025S1A,
F011	QSAMUTIL	FST01101	F011U1	ITSC.F011U130(+1)	PROF BALANCE RECORD FOR PEGA BACKUP
F012	QSAMUTIL	FST01201	F012U1	ITSC.F012U130(+1)	INST BALANCE RECORD FOR PEGA BACKUP
F031	QSAMUTIL	FST03101	F00019	ITSC.HOST.F0001930(+1)	DF DEPOOLED FILE
				ITSC.HOST.F0001931(+1)	DF MSG CODE FILE
I2039	SAS	IT203901	ISA082	CORE.ISA08260(+1)	ADD TRAILER RECORD to CORE.2039S1A
I007				Not Required	COPYING ALL GDG VERSIONS OF THE FACETS REMITTANCE,SO NO GDG FILE IS CREATED
Note:  I007 is obsolete.  To be removed from this back up list.   SAS program adding trailer record also to be ignored. 
3.5 Disaster Recovery (create a standard statement)
1.	Since the transition programs don’t retain any data, they don’t have any RPO requirements
2.	Infrastructure and programs will be installed and maintained in the backup location to enable execution at the backup location in case of a disaster.
4. Technology Architecture
4.1 ASCII to EBCDIC (and vice-versa) conversion 
1.	
1.	 ETL tool was considered as an option for pre-processing Mainframe data (Packed Decimal to Zoned Decimal format conversion).  COBOL language package is not part of the ETL tool, hence this option not available 
2.	 ITX process could be leveraged for the Phase-1.  ITX team confirmed that up to 500,000 records could be handled in a less than minute (EBCDIC - ASCII) which includes PD to ZD conversion
3.	 Current process flow from ITX is for reference
4.	 
4.2 Environments
The project will conform to Healthnow standards for Prod, QA, and Dev environments
4.3 Technology View – Mainframe Elimination Project
4.3.1 Programming Framework:
The development, integration, batch execution, and test will follow the standard .Net framework in Windows Client Server.
4.3.2 Development Tools:
The development will be performed in Visual Studio and code stored in GIT repository. AXWAY will be used for external file transfer and ftp/robocopy for internal file transfers. OnDemand is used for log maintenance.
4.3.3 Programming Language:
Development will be primarily done in C#
4.3.4 Database
Sybase and SQL Server are assumed to be the core databases for the project. New tables if required would be in SQL server. Standard SQL and ODBC connections will be utilized to ensure database portability.
4.3.5 Scheduling
All Client Server jobs will utilize CA dSeries scheduler for managing batch job execution

4.4 Reusable Components
•	Transaction Marker 
o	A class/ component that can be used to setup transaction milestones for restarting the job.
o	The component will be able to atomically save a “Key Value” while performing an operation, marking the boundary of the transaction.
o	Another process (or same process on restart) can use the marker as the starting point for next execution of the operation.
•	ReadByCopyBook 
o	Using existing Copybooks to read from binary file formats
o	The component would be able to take a COBOL copybook as an input and use that to read data from binary format files.
o	The read data would be stored in standard C# format e.g. internal variable or an object with standard JSON representation
•	Table 
o	Initialize a table structure
o	CRUDS methods
o	Be able to perform operations like purge instead of having to explicit SQL statement
o	Be able to handle standard C# variables
o	Be able to protect against SQL injection etc.
o	Be able to optimize by preparing statements once an reusing
•	Parameter 
o	Externalizing configuration
o	Allow the program to use parameter names that can be set to different values through configuration.
o	Allow different configurations to be used in different environments
•	LogTrace 
o	High-performance log maintenance
o	Facilities for viewing, monitoring, and setting alarms on monitored value
•	EBCDIC to ASCII and Vice-Versa 
o	ITX has a services now to assist small volume of conversion 
o	ITS processing needs a in-house solution in the long term which would simplify the file conversion as well as reading/viewing a file in both forrnat.
5. References
Document Name	Document Description	Document Link
Document Name and Version	Short Document Description	Document URL
		
		
		

6. Table of Reviewers and Approvals
Role	Name	Approval Date
HealthNow Solution Architect	James Papapanu
19 Dec 2019 
HealthNow Enterprise Architect	Robert Wilson
20 Dec 2019 
Vira Solution Architect	Vineet Rajput
12/18/2019
Vira Mainframe Architect	Rajan Sundar
18 Dec 2019 
HealthNow Tech Lead (Facets Support)	Patricia Wildman
12/18/2019
HealthNow Tech Lead (Enrollment & Billing)	Mark Harlach
12/19/2019
Vira Tech Lead	TBD	
HealthNow QA Lead	Melody Carlisle
20 Dec 2019

7. List of Attachments

 	File 
Modified 

	PNG File image2019-12-6_15-2-51.png 
Dec 06, 2019 by Vineet Rajput 

	Labels
•	No labels 
•	Edit Labels 
Preview Properties 

	PNG File image2019-12-9_16-36-31.png 
Dec 09, 2019 by Vineet Rajput 

	Labels
•	No labels 
•	Edit Labels 
Preview Properties 

	PNG File image2019-12-13_15-28-12.png 
Dec 13, 2019 by Rajan Sundar 

	Labels
•	No labels 
•	Edit Labels 
Preview Properties 

	PNG File image2019-12-14_21-37-1.png 
Dec 14, 2019 by Rajan Sundar 

	Labels
•	No labels 
•	Edit Labels 
Preview Properties 

	Microsoft Excel Spreadsheet GDG Files list in scope.xlsx 
Dec 16, 2019 by Rajan Sundar 

	Labels
•	No labels 
•	Edit Labels 
Preview View Properties 

	Microsoft Excel Spreadsheet Copy of GDG Files list in scope.xlsx 
Dec 16, 2019 by Rajan Sundar 

	Labels
•	No labels 
•	Edit Labels 
Preview View Properties 

	PNG File image2019-12-16_14-17-57.png 
Dec 16, 2019 by James Papapanu 

	Labels
•	No labels 
•	Edit Labels 
Preview Properties 

	File Landscape.vsdx 
Dec 17, 2019 by Vineet Rajput 

	Labels
•	No labels 
•	Edit Labels 
Preview Properties 

	PNG File image2019-12-17_9-59-44.png 
Dec 17, 2019 by Vineet Rajput 

	Labels
•	No labels 
•	Edit Labels 
Preview Properties 

	PNG File image2019-12-17_10-2-22.png 
Dec 17, 2019 by Vineet Rajput 

	Labels
•	No labels 
•	Edit Labels 
Preview Properties 

•  Drag and drop to upload or browse for files  

Upload file 
File description  
 
Download All 
