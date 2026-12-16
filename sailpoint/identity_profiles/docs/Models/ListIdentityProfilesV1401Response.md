---
id: list-identity-profiles-v1401-response
title: ListIdentityProfilesV1401Response
pagination_label: ListIdentityProfilesV1401Response
sidebar_label: ListIdentityProfilesV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListIdentityProfilesV1401Response', 'ListIdentityProfilesV1401Response'] 
slug: /tools/sdk/python/identity-profiles/models/list-identity-profiles-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListIdentityProfilesV1401Response', 'ListIdentityProfilesV1401Response']
---

# ListIdentityProfilesV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.identity_profiles.models.list_identity_profiles_v1401_response import ListIdentityProfilesV1401Response

list_identity_profiles_v1401_response = ListIdentityProfilesV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

