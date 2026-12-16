---
id: list-machine-identity-subtypes-v1401-response
title: ListMachineIdentitySubtypesV1401Response
pagination_label: ListMachineIdentitySubtypesV1401Response
sidebar_label: ListMachineIdentitySubtypesV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListMachineIdentitySubtypesV1401Response', 'ListMachineIdentitySubtypesV1401Response'] 
slug: /tools/sdk/python/machine-identity-metadata/models/list-machine-identity-subtypes-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListMachineIdentitySubtypesV1401Response', 'ListMachineIdentitySubtypesV1401Response']
---

# ListMachineIdentitySubtypesV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.machine_identity_metadata.models.list_machine_identity_subtypes_v1401_response import ListMachineIdentitySubtypesV1401Response

list_machine_identity_subtypes_v1401_response = ListMachineIdentitySubtypesV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

