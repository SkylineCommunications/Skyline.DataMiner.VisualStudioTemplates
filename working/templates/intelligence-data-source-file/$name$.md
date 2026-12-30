---
version: $VERSION$
schema-version: $SCHEMAVERSION$
name: $DATASOURCETOOLNAME$
description: $DESCRIPTION$
<!--#if (SchemaVersion == "2.0")-->
data-source: '{"DataSourceInterface":"Skyline.DataMiner.Analytics.GenericInterface.IGQIDataSource","ScriptName":"$SCRIPTNAME$","LibraryName":"$LIBRARYNAME$","TypeFullName":"$TYPEFULLNAME$","TypeName":"$TYPENAME$"}'
<!--#else-->
dataSource: '{"DataSourceInterface":"Skyline.DataMiner.Analytics.GenericInterface.IGQIDataSource","ScriptName":"$SCRIPTNAME$","LibraryName":"$LIBRARYNAME$","TypeFullName":"$TYPEFULLNAME$","TypeName":"$TYPENAME$"}'
<!--#endif-->
columns:
- name: ExampleColumn_Id
  type: string
  description: ''
- name: ExampleColumn_Name
  type: string
  description: ''
- name: ExampleColumn_Value
  type: string
  description: ''
<!--#if (SchemaVersion == "2.0")-->
input-arguments:
<!--#else-->
inputArguments:
<!--#endif-->
- name: Example_Input
  type: string
  description: ''
  example: ''
---

Place you data-source context here
