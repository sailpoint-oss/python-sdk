---
id: get-account-request-config-v1401-response
title: GetAccountRequestConfigV1401Response
pagination_label: GetAccountRequestConfigV1401Response
sidebar_label: GetAccountRequestConfigV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetAccountRequestConfigV1401Response', 'GetAccountRequestConfigV1401Response'] 
slug: /tools/sdk/python/account-request-config/models/get-account-request-config-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetAccountRequestConfigV1401Response', 'GetAccountRequestConfigV1401Response']
---

# GetAccountRequestConfigV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.account_request_config.models.get_account_request_config_v1401_response import GetAccountRequestConfigV1401Response

get_account_request_config_v1401_response = GetAccountRequestConfigV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

