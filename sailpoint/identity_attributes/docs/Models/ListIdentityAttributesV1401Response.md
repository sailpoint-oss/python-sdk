---
id: list-identity-attributes-v1401-response
title: ListIdentityAttributesV1401Response
pagination_label: ListIdentityAttributesV1401Response
sidebar_label: ListIdentityAttributesV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListIdentityAttributesV1401Response', 'ListIdentityAttributesV1401Response'] 
slug: /tools/sdk/python/identity-attributes/models/list-identity-attributes-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListIdentityAttributesV1401Response', 'ListIdentityAttributesV1401Response']
---

# ListIdentityAttributesV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.identity_attributes.models.list_identity_attributes_v1401_response import ListIdentityAttributesV1401Response

list_identity_attributes_v1401_response = ListIdentityAttributesV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

