---
id: get-password-policy-by-id-v1401-response
title: GetPasswordPolicyByIdV1401Response
pagination_label: GetPasswordPolicyByIdV1401Response
sidebar_label: GetPasswordPolicyByIdV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetPasswordPolicyByIdV1401Response', 'GetPasswordPolicyByIdV1401Response'] 
slug: /tools/sdk/python/password-policies/models/get-password-policy-by-id-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetPasswordPolicyByIdV1401Response', 'GetPasswordPolicyByIdV1401Response']
---

# GetPasswordPolicyByIdV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.password_policies.models.get_password_policy_by_id_v1401_response import GetPasswordPolicyByIdV1401Response

get_password_policy_by_id_v1401_response = GetPasswordPolicyByIdV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

