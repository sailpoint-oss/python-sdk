---
id: list-accounts-v1401-response
title: ListAccountsV1401Response
pagination_label: ListAccountsV1401Response
sidebar_label: ListAccountsV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListAccountsV1401Response', 'ListAccountsV1401Response'] 
slug: /tools/sdk/python/accounts/models/list-accounts-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListAccountsV1401Response', 'ListAccountsV1401Response']
---

# ListAccountsV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.accounts.models.list_accounts_v1401_response import ListAccountsV1401Response

list_accounts_v1401_response = ListAccountsV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

