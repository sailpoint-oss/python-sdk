---
id: auth-profile-summary
title: AuthProfileSummary
pagination_label: AuthProfileSummary
sidebar_label: AuthProfileSummary
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'AuthProfileSummary', 'AuthProfileSummary'] 
slug: /tools/sdk/python/auth-profile/models/auth-profile-summary
tags: ['SDK', 'Software Development Kit', 'AuthProfileSummary', 'AuthProfileSummary']
---

# AuthProfileSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tenant** | **str** | Tenant name. | [optional] 
**id** | **str** | ID of the Authentication Profile. | [optional] 
}

## Example

```python
from sailpoint.auth_profile.models.auth_profile_summary import AuthProfileSummary

auth_profile_summary = AuthProfileSummary(
tenant='test-tenant',
id='2c91808458ae7a4f0158b1bbf8af0628'
)

```
[[Back to top]](#) 

