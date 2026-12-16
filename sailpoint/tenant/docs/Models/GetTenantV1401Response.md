---
id: get-tenant-v1401-response
title: GetTenantV1401Response
pagination_label: GetTenantV1401Response
sidebar_label: GetTenantV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetTenantV1401Response', 'GetTenantV1401Response'] 
slug: /tools/sdk/python/tenant/models/get-tenant-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetTenantV1401Response', 'GetTenantV1401Response']
---

# GetTenantV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.tenant.models.get_tenant_v1401_response import GetTenantV1401Response

get_tenant_v1401_response = GetTenantV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

