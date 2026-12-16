---
id: multi-host-integration-template-type
title: MultiHostIntegrationTemplateType
pagination_label: MultiHostIntegrationTemplateType
sidebar_label: MultiHostIntegrationTemplateType
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'MultiHostIntegrationTemplateType', 'MultiHostIntegrationTemplateType'] 
slug: /tools/sdk/python/multi-host-integration/models/multi-host-integration-template-type
tags: ['SDK', 'Software Development Kit', 'MultiHostIntegrationTemplateType', 'MultiHostIntegrationTemplateType']
---

# MultiHostIntegrationTemplateType

This represents a Multi-Host Integration template type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | This is the name of the type. | [optional] 
**type** | **str** | This is the type value for the type. | [required]
**script_name** | **str** | This is the scriptName attribute value for the type. | [required]
**generic** | **bool** | True if the type is a generic connector (for example JDBC or AIX) that can be used as a Multi-Host Integration, false if it is a dedicated Multi-Host connector. | [optional] [default to False]
}

## Example

```python
from sailpoint.multi_host_integration.models.multi_host_integration_template_type import MultiHostIntegrationTemplateType

multi_host_integration_template_type = MultiHostIntegrationTemplateType(
name='aName',
type='aType',
script_name='aScriptName',
generic=False
)

```
[[Back to top]](#) 

