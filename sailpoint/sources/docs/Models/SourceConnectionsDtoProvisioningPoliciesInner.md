---
id: source-connections-dto-provisioning-policies-inner
title: SourceConnectionsDtoProvisioningPoliciesInner
pagination_label: SourceConnectionsDtoProvisioningPoliciesInner
sidebar_label: SourceConnectionsDtoProvisioningPoliciesInner
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'SourceConnectionsDtoProvisioningPoliciesInner', 'SourceConnectionsDtoProvisioningPoliciesInner'] 
slug: /tools/sdk/python/sources/models/source-connections-dto-provisioning-policies-inner
tags: ['SDK', 'Software Development Kit', 'SourceConnectionsDtoProvisioningPoliciesInner', 'SourceConnectionsDtoProvisioningPoliciesInner']
---

# SourceConnectionsDtoProvisioningPoliciesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_id** | **str** | ID of the source that owns the provisioning policy. | [optional] 
**source_name** | **str** | Name of the source that owns the provisioning policy. | [optional] 
**provisioning_policy_name** | **str** | Name of the provisioning policy. | [optional] 
**provisioning_policy_usage_type** | **str** | Usage type of the provisioning policy. | [optional] 
}

## Example

```python
from sailpoint.sources.models.source_connections_dto_provisioning_policies_inner import SourceConnectionsDtoProvisioningPoliciesInner

source_connections_dto_provisioning_policies_inner = SourceConnectionsDtoProvisioningPoliciesInner(
source_id='2c9180835d191a86015d28455b4a2329',
source_name='Corporate Active Directory',
provisioning_policy_name='Account Create Policy',
provisioning_policy_usage_type='CREATE'
)

```
[[Back to top]](#) 

