---
id: get-reassignment-config-types-v1401-response
title: GetReassignmentConfigTypesV1401Response
pagination_label: GetReassignmentConfigTypesV1401Response
sidebar_label: GetReassignmentConfigTypesV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetReassignmentConfigTypesV1401Response', 'GetReassignmentConfigTypesV1401Response'] 
slug: /tools/sdk/python/work-reassignment/models/get-reassignment-config-types-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetReassignmentConfigTypesV1401Response', 'GetReassignmentConfigTypesV1401Response']
---

# GetReassignmentConfigTypesV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.work_reassignment.models.get_reassignment_config_types_v1401_response import GetReassignmentConfigTypesV1401Response

get_reassignment_config_types_v1401_response = GetReassignmentConfigTypesV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

