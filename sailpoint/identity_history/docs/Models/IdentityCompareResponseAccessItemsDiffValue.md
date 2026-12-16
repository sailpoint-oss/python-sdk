---
id: identity-compare-response-access-items-diff-value
title: IdentityCompareResponseAccessItemsDiffValue
pagination_label: IdentityCompareResponseAccessItemsDiffValue
sidebar_label: IdentityCompareResponseAccessItemsDiffValue
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'IdentityCompareResponseAccessItemsDiffValue', 'IdentityCompareResponseAccessItemsDiffValue'] 
slug: /tools/sdk/python/identity-history/models/identity-compare-response-access-items-diff-value
tags: ['SDK', 'Software Development Kit', 'IdentityCompareResponseAccessItemsDiffValue', 'IdentityCompareResponseAccessItemsDiffValue']
---

# IdentityCompareResponseAccessItemsDiffValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_added** | **int** | Number of access items of this type that were added. | [optional] 
**access_removed** | **int** | Number of access items of this type that were removed. | [optional] 
}

## Example

```python
from sailpoint.identity_history.models.identity_compare_response_access_items_diff_value import IdentityCompareResponseAccessItemsDiffValue

identity_compare_response_access_items_diff_value = IdentityCompareResponseAccessItemsDiffValue(
access_added=2,
access_removed=3
)

```
[[Back to top]](#) 

