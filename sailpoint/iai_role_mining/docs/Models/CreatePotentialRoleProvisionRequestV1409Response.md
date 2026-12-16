---
id: create-potential-role-provision-request-v1409-response
title: CreatePotentialRoleProvisionRequestV1409Response
pagination_label: CreatePotentialRoleProvisionRequestV1409Response
sidebar_label: CreatePotentialRoleProvisionRequestV1409Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'CreatePotentialRoleProvisionRequestV1409Response', 'CreatePotentialRoleProvisionRequestV1409Response'] 
slug: /tools/sdk/python/iai-role-mining/models/create-potential-role-provision-request-v1409-response
tags: ['SDK', 'Software Development Kit', 'CreatePotentialRoleProvisionRequestV1409Response', 'CreatePotentialRoleProvisionRequestV1409Response']
---

# CreatePotentialRoleProvisionRequestV1409Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error_message** | **str** | The reason for the conflict. | [optional] 
}

## Example

```python
from sailpoint.iai_role_mining.models.create_potential_role_provision_request_v1409_response import CreatePotentialRoleProvisionRequestV1409Response

create_potential_role_provision_request_v1409_response = CreatePotentialRoleProvisionRequestV1409Response(
error_message='Role name: Finance Role resulted in conflict with existing role/access profile'
)

```
[[Back to top]](#) 

