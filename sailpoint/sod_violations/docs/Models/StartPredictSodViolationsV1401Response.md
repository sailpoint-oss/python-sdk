---
id: start-predict-sod-violations-v1401-response
title: StartPredictSodViolationsV1401Response
pagination_label: StartPredictSodViolationsV1401Response
sidebar_label: StartPredictSodViolationsV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'StartPredictSodViolationsV1401Response', 'StartPredictSodViolationsV1401Response'] 
slug: /tools/sdk/python/sod-violations/models/start-predict-sod-violations-v1401-response
tags: ['SDK', 'Software Development Kit', 'StartPredictSodViolationsV1401Response', 'StartPredictSodViolationsV1401Response']
---

# StartPredictSodViolationsV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.sod_violations.models.start_predict_sod_violations_v1401_response import StartPredictSodViolationsV1401Response

start_predict_sod_violations_v1401_response = StartPredictSodViolationsV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

