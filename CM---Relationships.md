### Relationships in the conceptual data model for the three use cases selected:  

|Label|Definition|Domain|Range|Cardinality|
|---|---|---|---|---|
|publishes|This property links a contracting authority to a call for tender that it makes available.|Contracting Authority|Call For Tender|0...n|
|specifies|This property links a call for tender with different procurement criteria or links a contract with product(s) or service(s) or work(s).|Contract|Product or Service or Work|1...n|
|asks for|This property links a call for tender with one or more product(s), service(s), or work(s) which should be answered by the tender submitted.|Call For Tender|Product Or Service Or Work|1...1|
|registers|An economic operator registers a profile.|Economic Operator|Profile|1...n|
|submits|An economic operator submits a tender|Economic operator|Tender|0...n|  
|proposes|A tender specifies how the economic operator is planning to answer to the product(s), service(s) or work(s) written in the call for tender and in respect of the procurement criteria.|Tender|Product Or Service Or Work|1...n|  
|replies to|A tender replies to a call for tender.|Tender|Call For Tender|1...n|  
|publishes|A contracting authority publishes a contract award notice.|Contracting Authority|Contract Award Notice|0...n|  
|is specific to|A contract award notice is specific to a call for tender.|Contract Award Notice|Call For Tender|1...1|  
|is bound to|A contracting authority and/or an economic operator is/are bound to zero or more contracts during the duration of the contract.|Contracting Authority; Economic Operator|Contract|0...n|  
|operates in|An economic operator operates in one or more countries.|Economic Operator|Country|1...n|  
|has value|A contract or a payment has a determined value.|Payment; Contract|Value|1...1|  
|sends|An economic operator sends invoice(s).|Economic operator|Invoice|0...n|  
|delivers|An economic operator delivers product(s) or service(s) or work(s).|Economic Operator|Product Or Service Or Work|0...n|
|charges for|An invoice charges for product(s) or service(s).|Invoice|Product Or Service Or Work|1...n|  
|is related to|An invoice is related to a contract.|Invoice|Contract|1...1|  
|receives|A contracting authority receives one or more invoice(s).|Contracting Authority|Invoice|0...n|  
|executes|A contracting authority executes one or more payment(s).|Contracting Authority|Payment|0...n|  
|corresponds|A payment corresponds to an invoice.|Payment|Invoice|1...1|  
|receives|An economic operator receives payment(s).|Economic Operator|Payment|0...n|  
|issues|A contracting authority issues evidence(s).|Contracting Authority|Evidence|0...n|  
|responds to|A payment responds to an invoice|Tender|Call for Tender|1...n|  


### Submit an issue:  
To propose a new relationship or to create any issue related to relationships, please [**click here**](https://github.com/eprocurementontology/eprocurementontology/labels/CM%20-%20Relationships) and then click on "New issue". In the first case, **adapt** the first column of the table proposed to follow the property template below:    

|Element|Description|
|---|---|
|Label|A short title of the property, e.g. “hasVAT”|
|Definition|A definition of the concept that is accepted by the working group members within the context of the e-procurement ontology.|
|Domain|A domain is a way to state that any resource that has a given property is an instance of one or more classes. E.g. the relationship “publishes” has domain “Contracting Authority” and range “call for tender”.|
|Range|A range state that the values of a property are instances of one or more classes, e.g. the relationship “publishes” has domain “Contracting Authority” and range “call for tender”.|
|Cardinality|The cardinality is way to define the relationship between two entities in a data model, e.g. one-to-one (1..1), one-to-many (1..n), etc.|  

Use the second column of the template as **guidance** to propose the new relationship.