---
id: list-dimensions-v1401-response
title: ListDimensionsV1401Response
pagination_label: ListDimensionsV1401Response
sidebar_label: ListDimensionsV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListDimensionsV1401Response', 'ListDimensionsV1401Response'] 
slug: /tools/sdk/python/dimensions/models/list-dimensions-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListDimensionsV1401Response', 'ListDimensionsV1401Response']
---

# ListDimensionsV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.dimensions.models.list_dimensions_v1401_response import ListDimensionsV1401Response

list_dimensions_v1401_response = ListDimensionsV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

