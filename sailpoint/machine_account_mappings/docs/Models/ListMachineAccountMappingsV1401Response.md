---
id: list-machine-account-mappings-v1401-response
title: ListMachineAccountMappingsV1401Response
pagination_label: ListMachineAccountMappingsV1401Response
sidebar_label: ListMachineAccountMappingsV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListMachineAccountMappingsV1401Response', 'ListMachineAccountMappingsV1401Response'] 
slug: /tools/sdk/python/machine-account-mappings/models/list-machine-account-mappings-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListMachineAccountMappingsV1401Response', 'ListMachineAccountMappingsV1401Response']
---

# ListMachineAccountMappingsV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.machine_account_mappings.models.list_machine_account_mappings_v1401_response import ListMachineAccountMappingsV1401Response

list_machine_account_mappings_v1401_response = ListMachineAccountMappingsV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

