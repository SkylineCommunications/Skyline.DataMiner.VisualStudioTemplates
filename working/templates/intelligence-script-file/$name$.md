---
version: $VERSION$
schema-version: $SCHEMAVERSION$
name: $SCRIPTTOOLNAME$
description: $DESCRIPTION$
<!--#if (SchemaVersion == "2.0")-->
script-name: $SCRIPTNAME$
input-arguments:
<!--#else-->
scriptName: $SCRIPTNAME$
inputArguments:
<!--#endif-->
- name: ExampleNameInput
  description: always use $SCRIPTNAME$ as value
  example: $SCRIPTNAME$
sync: true
<!--#if (SchemaVersion == "2.0")-->
requires-user-validation: false
<!--#else-->
requiresUserValidation: false
<!--#endif-->
---

Place you script context here
