---
id: list-capabilities-v1401-response
title: ListCapabilitiesV1401Response
pagination_label: ListCapabilitiesV1401Response
sidebar_label: ListCapabilitiesV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListCapabilitiesV1401Response', 'ListCapabilitiesV1401Response'] 
slug: /tools/sdk/python/capabilities/models/list-capabilities-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListCapabilitiesV1401Response', 'ListCapabilitiesV1401Response']
---

# ListCapabilitiesV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.capabilities.models.list_capabilities_v1401_response import ListCapabilitiesV1401Response

list_capabilities_v1401_response = ListCapabilitiesV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

