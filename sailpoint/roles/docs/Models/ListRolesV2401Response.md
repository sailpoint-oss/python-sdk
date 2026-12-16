---
id: list-roles-v2401-response
title: ListRolesV2401Response
pagination_label: ListRolesV2401Response
sidebar_label: ListRolesV2401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListRolesV2401Response', 'ListRolesV2401Response'] 
slug: /tools/sdk/python/roles/models/list-roles-v2401-response
tags: ['SDK', 'Software Development Kit', 'ListRolesV2401Response', 'ListRolesV2401Response']
---

# ListRolesV2401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.roles.models.list_roles_v2401_response import ListRolesV2401Response

list_roles_v2401_response = ListRolesV2401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

