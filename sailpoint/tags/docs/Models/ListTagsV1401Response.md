---
id: list-tags-v1401-response
title: ListTagsV1401Response
pagination_label: ListTagsV1401Response
sidebar_label: ListTagsV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListTagsV1401Response', 'ListTagsV1401Response'] 
slug: /tools/sdk/python/tags/models/list-tags-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListTagsV1401Response', 'ListTagsV1401Response']
---

# ListTagsV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.tags.models.list_tags_v1401_response import ListTagsV1401Response

list_tags_v1401_response = ListTagsV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

