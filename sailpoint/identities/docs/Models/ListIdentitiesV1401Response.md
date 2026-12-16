---
id: list-identities-v1401-response
title: ListIdentitiesV1401Response
pagination_label: ListIdentitiesV1401Response
sidebar_label: ListIdentitiesV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListIdentitiesV1401Response', 'ListIdentitiesV1401Response'] 
slug: /tools/sdk/python/identities/models/list-identities-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListIdentitiesV1401Response', 'ListIdentitiesV1401Response']
---

# ListIdentitiesV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.identities.models.list_identities_v1401_response import ListIdentitiesV1401Response

list_identities_v1401_response = ListIdentitiesV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

