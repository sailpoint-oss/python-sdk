---
id: submit-machine-identity-lifecycle-action-v1401-response
title: SubmitMachineIdentityLifecycleActionV1401Response
pagination_label: SubmitMachineIdentityLifecycleActionV1401Response
sidebar_label: SubmitMachineIdentityLifecycleActionV1401Response
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'SubmitMachineIdentityLifecycleActionV1401Response', 'SubmitMachineIdentityLifecycleActionV1401Response'] 
slug: /tools/sdk/python/machine-identities-lifecycle-actions/models/submit-machine-identity-lifecycle-action-v1401-response
tags: ['SDK', 'Software Development Kit', 'SubmitMachineIdentityLifecycleActionV1401Response', 'SubmitMachineIdentityLifecycleActionV1401Response']
---

# SubmitMachineIdentityLifecycleActionV1401Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **object** | A message describing the error | [optional] 
**error_description** | **str** | A longer description of the error, returned by some services. | [optional] 
}

## Example

```python
from sailpoint.machine_identities_lifecycle_actions.models.submit_machine_identity_lifecycle_action_v1401_response import SubmitMachineIdentityLifecycleActionV1401Response

submit_machine_identity_lifecycle_action_v1401_response = SubmitMachineIdentityLifecycleActionV1401Response(
error=JWT validation failed: JWT is expired,
error_description='Full authentication is required to access this resource'
)

```
[[Back to top]](#) 

