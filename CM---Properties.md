### Properties in the conceptual data model for the three use cases selected:  

|Label|Definition|Class|Data type|Cardinality|
|---|---|---|---|---|
|hasVAT|This property specifies an amount of Value Added Tax charged on an invoice.|Invoice|Integer|1...n|
|hasAmount|Value consists of a numeric amount, e.g. “1.000”, and a currency, e.g. “EUR”. The hasAmount property is used to indicate the numeric amount of instances of the Value class.|Value|Integer|1...1|
|hasCurrency|Value consists of a numeric amount, e.g. “1.000”, and a currency, e.g. “EUR”. The hasCurrency property is used to indicate the currency of instances of the Value class.|Value||1...1|
|hasName|This property specifies a name for an economic operator.|Economic Operator|String|1...n|  
  
### Submit an issue:  
To propose a new property or to create any issue related to properties, please [click here](https://github.com/eprocurementontology/eprocurementontology/labels/CM%20-%20Properties) and then click on "New issue". In the first case, adapt the first column of the table proposed to follow the property template below:    

|Element|Description|
|---|---|
|Label|A short title of the property, e.g. “hasVAT”|
|Definition|A clear and concise description of the characteristics and the function of the property.|
|Class|The class to which the property belongs.|
|Data type|The data type describes the type of value in which a property can be expressed, for example “number”, “string” or “value from a controlled vocabulary”.|
|Cardinality|The cardinality is way to define the relationship between two entities in a data model, e.g. one-to-one (1..1), one-to-many (1..n), etc.|  

Use the second column of the template as guidance to propose the new property.