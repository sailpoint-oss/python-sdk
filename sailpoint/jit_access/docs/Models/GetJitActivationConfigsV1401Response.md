---
id: get-jit-activation-configs-v1401-response
title: GetJitActivationConfigsV1401Response
pagination_label: GetJitActivationConfigsV1401Response
sidebar_label: GetJitActivationConfigsV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetJitActivationConfigsV1401Response', 'GetJitActivationConfigsV1401Response'] 
slug: /tools/sdk/python/jit-access/models/get-jit-activation-configs-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetJitActivationConfigsV1401Response', 'GetJitActivationConfigsV1401Response']
---

# GetJitActivationConfigsV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.jit_access.models.get_jit_activation_configs_v1401_response import GetJitActivationConfigsV1401Response

get_jit_activation_configs_v1401_response = GetJitActivationConfigsV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

