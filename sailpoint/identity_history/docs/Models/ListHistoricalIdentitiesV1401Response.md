---
id: list-historical-identities-v1401-response
title: ListHistoricalIdentitiesV1401Response
pagination_label: ListHistoricalIdentitiesV1401Response
sidebar_label: ListHistoricalIdentitiesV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'ListHistoricalIdentitiesV1401Response', 'ListHistoricalIdentitiesV1401Response'] 
slug: /tools/sdk/python/identity-history/models/list-historical-identities-v1401-response
tags: ['SDK', 'Software Development Kit', 'ListHistoricalIdentitiesV1401Response', 'ListHistoricalIdentitiesV1401Response']
---

# ListHistoricalIdentitiesV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.identity_history.models.list_historical_identities_v1401_response import ListHistoricalIdentitiesV1401Response

list_historical_identities_v1401_response = ListHistoricalIdentitiesV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

