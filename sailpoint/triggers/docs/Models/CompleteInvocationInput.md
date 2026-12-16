---
id: complete-invocation-input
title: CompleteInvocationInput
pagination_label: CompleteInvocationInput
sidebar_label: CompleteInvocationInput
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'CompleteInvocationInput', 'CompleteInvocationInput'] 
slug: /tools/sdk/python/triggers/models/complete-invocation-input
tags: ['SDK', 'Software Development Kit', 'CompleteInvocationInput', 'CompleteInvocationInput']
---

# CompleteInvocationInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**localized_error** | [**CompleteInvocationInputLocalizedError**](complete-invocation-input-localized-error) |  | [optional] 
**output** | **object** | Trigger output that completed the invocation. Its schema is defined in the trigger definition. | [optional] 
}

## Example

```python
from sailpoint.triggers.models.complete_invocation_input import CompleteInvocationInput

complete_invocation_input = CompleteInvocationInput(
localized_error=sailpoint.triggers.models.complete_invocation_input_localized_error.CompleteInvocationInput_localizedError(
                    locale = 'en-US', 
                    locale_origin = 'DEFAULT', 
                    text = 'request failed with status: 405', ),
output={"approved":false}
)

```
[[Back to top]](#) 

