---
id: get-managed-clients-v1401-response
title: GetManagedClientsV1401Response
pagination_label: GetManagedClientsV1401Response
sidebar_label: GetManagedClientsV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetManagedClientsV1401Response', 'GetManagedClientsV1401Response'] 
slug: /tools/sdk/python/managed-clients/models/get-managed-clients-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetManagedClientsV1401Response', 'GetManagedClientsV1401Response']
---

# GetManagedClientsV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.managed_clients.models.get_managed_clients_v1401_response import GetManagedClientsV1401Response

get_managed_clients_v1401_response = GetManagedClientsV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

