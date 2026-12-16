---
id: org-config-segmentation-scopes-inner
title: OrgConfigSegmentationScopesInner
pagination_label: OrgConfigSegmentationScopesInner
sidebar_label: OrgConfigSegmentationScopesInner
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'OrgConfigSegmentationScopesInner', 'OrgConfigSegmentationScopesInner'] 
slug: /tools/sdk/python/org-config/models/org-config-segmentation-scopes-inner
tags: ['SDK', 'Software Development Kit', 'OrgConfigSegmentationScopesInner', 'OrgConfigSegmentationScopesInner']
---

# OrgConfigSegmentationScopesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope_type** | **str** | The object type that the segmentation scope applies to, for example `ROLE`, `ACCESS_PROFILE`, `IDENTITY` or `ENTITLEMENT`. | [optional] 
**enabled** | **bool** | Flag to determine whether segmentation is enabled for this object type. | [optional] [default to False]
}

## Example

```python
from sailpoint.org_config.models.org_config_segmentation_scopes_inner import OrgConfigSegmentationScopesInner

org_config_segmentation_scopes_inner = OrgConfigSegmentationScopesInner(
scope_type='ROLE',
enabled=False
)

```
[[Back to top]](#) 

