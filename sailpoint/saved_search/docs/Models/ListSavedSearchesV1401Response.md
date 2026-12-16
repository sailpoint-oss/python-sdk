---
id: list-saved-searches-v1401-response
title: ListSavedSearchesV1401Response
pagination_label: ListSavedSearchesV1401Response
sidebar_label: ListSavedSearchesV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListSavedSearchesV1401Response', 'ListSavedSearchesV1401Response'] 
slug: /tools/sdk/python/saved-search/models/list-saved-searches-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListSavedSearchesV1401Response', 'ListSavedSearchesV1401Response']
---

# ListSavedSearchesV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.saved_search.models.list_saved_searches_v1401_response import ListSavedSearchesV1401Response

list_saved_searches_v1401_response = ListSavedSearchesV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

