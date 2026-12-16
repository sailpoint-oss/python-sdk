---
id: list-non-employee-records-v1401-response
title: ListNonEmployeeRecordsV1401Response
pagination_label: ListNonEmployeeRecordsV1401Response
sidebar_label: ListNonEmployeeRecordsV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListNonEmployeeRecordsV1401Response', 'ListNonEmployeeRecordsV1401Response'] 
slug: /tools/sdk/python/non-employee-lifecycle-management/models/list-non-employee-records-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListNonEmployeeRecordsV1401Response', 'ListNonEmployeeRecordsV1401Response']
---

# ListNonEmployeeRecordsV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.non_employee_lifecycle_management.models.list_non_employee_records_v1401_response import ListNonEmployeeRecordsV1401Response

list_non_employee_records_v1401_response = ListNonEmployeeRecordsV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

