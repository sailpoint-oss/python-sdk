---
id: get-connector-rule-list-v1401-response
title: GetConnectorRuleListV1401Response
pagination_label: GetConnectorRuleListV1401Response
sidebar_label: GetConnectorRuleListV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'GetConnectorRuleListV1401Response', 'GetConnectorRuleListV1401Response'] 
slug: /tools/sdk/python/connector-rule-management/models/get-connector-rule-list-v1401-response
tags: ['SDK', 'Software Development Kit', 'GetConnectorRuleListV1401Response', 'GetConnectorRuleListV1401Response']
---

# GetConnectorRuleListV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.connector_rule_management.models.get_connector_rule_list_v1401_response import GetConnectorRuleListV1401Response

get_connector_rule_list_v1401_response = GetConnectorRuleListV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

