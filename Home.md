Java code to manipulate the Civ4 XML files. Java 1.8 is required to compile the code as later versions of Java have a different XML processing mechanism and I am not inclined to rewrite the code to try and keep up with a moving target given the purpose of the code.

Currently the code can do the following:
* Read XML data into an Excel Workbook (Export)
* Read Excel Workbook and recreate XML files (Import)
* Automatically create the java classes necessary for the export/import for a new type from the schema files
* Generate html help files from the schemas

Currently the code can process the following Infos:
* BonusInfo
* BonusTypeInfo
* BuildingInfo
* BuildingClassInfo
* EraInfo
* EventInfo
* EventTriggerInfo
* TechInfo
* UnitInfo
