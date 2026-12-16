---
id: get-identity-intelligence-v1401-response
title: GetIdentityIntelligenceV1401Response
pagination_label: GetIdentityIntelligenceV1401Response
sidebar_label: GetIdentityIntelligenceV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetIdentityIntelligenceV1401Response', 'GetIdentityIntelligenceV1401Response'] 
slug: /tools/sdk/python/intelligence/models/get-identity-intelligence-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetIdentityIntelligenceV1401Response', 'GetIdentityIntelligenceV1401Response']
---

# GetIdentityIntelligenceV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.intelligence.models.get_identity_intelligence_v1401_response import GetIdentityIntelligenceV1401Response

get_identity_intelligence_v1401_response = GetIdentityIntelligenceV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

