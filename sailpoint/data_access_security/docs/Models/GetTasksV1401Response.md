---
id: get-tasks-v1401-response
title: GetTasksV1401Response
pagination_label: GetTasksV1401Response
sidebar_label: GetTasksV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetTasksV1401Response', 'GetTasksV1401Response'] 
slug: /tools/sdk/python/data-access-security/models/get-tasks-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetTasksV1401Response', 'GetTasksV1401Response']
---

# GetTasksV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.data_access_security.models.get_tasks_v1401_response import GetTasksV1401Response

get_tasks_v1401_response = GetTasksV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

