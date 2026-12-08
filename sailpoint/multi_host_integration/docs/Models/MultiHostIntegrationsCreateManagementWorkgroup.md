---
id: multi-host-integrations-create-management-workgroup
title: MultiHostIntegrationsCreateManagementWorkgroup
pagination_label: MultiHostIntegrationsCreateManagementWorkgroup
sidebar_label: MultiHostIntegrationsCreateManagementWorkgroup
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'MultiHostIntegrationsCreateManagementWorkgroup', 'MultiHostIntegrationsCreateManagementWorkgroup'] 
slug: /tools/sdk/python/multi-host-integration/models/multi-host-integrations-create-management-workgroup
tags: ['SDK', 'Software Development Kit', 'MultiHostIntegrationsCreateManagementWorkgroup', 'MultiHostIntegrationsCreateManagementWorkgroup']
---

# MultiHostIntegrationsCreateManagementWorkgroup

Reference to management workgroup for the source.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** |  **Enum** [  'GOVERNANCE_GROUP' ] | Type of object being referenced. | [optional] 
**id** | **str** | Management workgroup ID. | [optional] 
**name** | **str** | Management workgroup's human-readable display name. | [optional] 
}

## Example

```python
from sailpoint.multi_host_integration.models.multi_host_integrations_create_management_workgroup import MultiHostIntegrationsCreateManagementWorkgroup

multi_host_integrations_create_management_workgroup = MultiHostIntegrationsCreateManagementWorkgroup(
type='GOVERNANCE_GROUP',
id='2c91808568c529c60168cca6f90c2222',
name='My Management Workgroup'
)

```
[[Back to top]](#) 

