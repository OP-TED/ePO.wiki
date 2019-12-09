Please find below a summary of the conference calls from 26/11/2019 and 28/11/2019:

Meeting: 28/11/2019

Participants: Paloma Arillo Aranda, Ana-Maria Babaligea, Cécile Guasch, Natalie Muric, Roberto Reale, Giampaolo Sellito, Juan Carlos Segura and Enric Staromiejski.

The meeting of the 22nd November was focused on the mapping on the CAN in the “Result” stage. The following table shows the BTs mapped as well as how it is represented in the ePO EA file. All the mappings can be consult in the “Result” diagram:

![](https://github.com/eprocurementontology/eprocurementontology/blob/master/v2.0.0/08-Project%20Management/Summaries%20of%20Conference%20Calls/28112019.JPG)
***

Meeting: 26/11/2019

Participants: Ana-Maria Babaligea, Giorgia Lodi, Natalie Muric, Giampaolo Sellitto, Roberto Reale, Juan Carlos Segura and Enric Staromiejski.

The meeting of the 22nd November was focused on the mapping on the CAN in the “Result” stage.  Work commenced on mapping BT-161 and BT-118 and how to treat the aggregation of the different lots per notice, the work will continue in the next meeting. The following table shows the BTs mapped as well as how it is represented in the ePO EA file. All the mappings can be consult in the “Result” diagram:

![](https://github.com/eprocurementontology/eprocurementontology/blob/master/v2.0.0/08-Project%20Management/Summaries%20of%20Conference%20Calls/26112019.JPG)
***

Please find below a summary of the conference calls from  21/11/2019 and 22/11/2019:

Meeting: 22/11/2019
 
Participants: Paloma Arillo Aranda, Vibeke Engesaeth, Thor Møller, Natalie Muric, Giampaolo Sellitto, Roberto Reale, Juan Carlos Segura and Enric Staromiejski.
 
 
The meeting of the 22nd November was focused on the mapping on the CAN in the “Result” stage. The following table shows the BTs mapped as well as how it is represented in the ePO EA file. All the mappings can be consult in the “Result” diagram:

![](https://github.com/eprocurementontology/eprocurementontology/blob/master/v2.0.0/08-Project%20Management/Summaries%20of%20Conference%20Calls/22112019.JPG)
***

Meeting: 21/11/2019
 
Participants: Ana-Maria Babaligea, Vibeke Engesaeth, Cécile Guasch, Thor Møller, Natalie Muric, Giampaolo Sellitto, Roberto Reale, Juan Carlos Segura, Jalini Srisgantharajah and Enric Staromiejski.
 
The meeting of the 21st November was focused on the mapping on the CAN in the “Result” stage. OP explained that the mappings are only related to those BTs that only apply to the “Result” stage and therefore were not covered during the mappings on the “Competition” stage. The following table shows the BTs mapped as well as how it is represented in the ePO EA file. All the mappings can be consult in the “Result” diagram: 

![](https://github.com/eprocurementontology/eprocurementontology/blob/master/v2.0.0/08-Project%20Management/Summaries%20of%20Conference%20Calls/21112019.JPG)

 
Other actions:
 
-	Codelist legal-regime, the code "none" has changed into "standard". The definition too has changed to adapt it to  the concept "standard" legal-regime.
***

Please find below a summary of the conference calls from  11/11/2019 and 12/11/2019:

Meeting: 12/11/2019

Participants: Paloma Arillo Aranda, Cécile Guasch, Thor Moller, Natalie Muric, Giampaolo Sellitto, Juan Carlos Segura and Enric Staromiejski.

The meeting of the 12th November was focused on two topics: Mapping of the Planning stage and IFLA presentation related to the versioning. 

Everis started the meeting with the mappings performed internally. Everis explained that those cases where the Lot and Procedure are needed for the mapping, they have been indicated in the mappings file. Enric also explained that he talked with Marc Christopher Schmidt from DG GROW regarding the use of Procedure in the Planning Stage. As a conclusion of the call, Marc Christopher proposed to create an issue.  Everis agreed with the WG,  proposed to create an issue in the eForms GitHub platform in order to clarify the situation detected. The WG agreed that it is also needed to understand whether the purpose foresee, or not, planned procurement as well as procurement and lots.

After the mapping status explanation, Enric continued the meeting with the IFLA presentation related to the versioning. Enric indicated that regarding the versioning, LEX has 2 types of versions: (1) Multi-version and (2) Single version. However, Enric indicated that in ePO the idea is to have only 1 version, a single version which means a new distinct object per version. This new object contains classes explicitly designed to indicate which parts of the documents have change, how, the reason, etc. 

Enric continued the presentation explaining the kind of versioning used in LEX and the proposal for ePO: 
* •	LEX 
* o	Current: in-force version
* o	Self: this version
* o	Next: next version
* o	Previous: previous version
* o	First: Original version
* •	ePO
* o	Current: in-force
* o	Previous

Enric proposed the following identification of the version in ePO: 

o	CEN/BII (CEN TC440) versioning policy--->MajorVersionID.MinorVersionID.BugFixingID

After the versioning explanation, the meeting was focused on how to represent the attributes and properties in the ontology. This discussion came from the need of to have naming and design rules. Everis will work on the definition of the naming and design rules for ePO. 
***

Meeting 11/11/2019

Participants: Vibeke Engesaeth, Cécile Guasch, Thor Moeller, Natalie Muric, Giampaolo Sellitto, Juan Carlos Segura, Jalini Srisgantharajah and Enric Staromiejski. 

The meeting of 11th November was focused on the mapping of the PINs in the Planning phase. 

Everis explained to the WG the situation detected during the mapping performed. During the mapping, Everis detected that the new regulation says that the “Procedure” in some cases is optional and mandatory, and therefore this creates confusion since in the Planning phase the Planned Procurement Part should be used instead the Procedure. The same situation happens with the Lot which force us to make the mapping through Lot class. 

According to the situation explained by Everis, the WG decided to work in some BTs in order to find a solution. The WG took the BG-2 Purpose. The definition says: “the Information about the purpose. This information must be given for the whole procurement procedure and, if they exist, also per lot. In case of a prior information notice used only for in¬formation, this information may differ per part of the notice that may later become a lot or a self-standing procedure”. The WG said that this definition should also make reference to the Planned Procurement Part and not only to the Procedure and lot. 
***