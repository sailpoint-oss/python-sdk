---
id: list-human-account-subtypes-v2401-response
title: ListHumanAccountSubtypesV2401Response
pagination_label: ListHumanAccountSubtypesV2401Response
sidebar_label: ListHumanAccountSubtypesV2401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListHumanAccountSubtypesV2401Response', 'ListHumanAccountSubtypesV2401Response'] 
slug: /tools/sdk/python/human-account-subtypes/models/list-human-account-subtypes-v2401-response
tags: ['SDK', 'Software Development Kit', 'ListHumanAccountSubtypesV2401Response', 'ListHumanAccountSubtypesV2401Response']
---

# ListHumanAccountSubtypesV2401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.human_account_subtypes.models.list_human_account_subtypes_v2401_response import ListHumanAccountSubtypesV2401Response

list_human_account_subtypes_v2401_response = ListHumanAccountSubtypesV2401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

