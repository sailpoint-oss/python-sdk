---
id: operation2
title: Operation2
pagination_label: Operation2
sidebar_label: Operation2
sidebar_class_name: pythonsdk
keywords: ['python', 'Python', 'sdk', 'Operation2', 'Operation2'] 
slug: /tools/sdk/python/custom-forms/models/operation2
tags: ['SDK', 'Software Development Kit', 'Operation2', 'Operation2']
---

# Operation2

A JSON Patch operation, as defined in [RFC 6902](https://tools.ietf.org/html/rfc6902).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** |  **Enum** [  'add',    'remove',    'replace',    'move',    'copy',    'test' ] | The operation to perform. | [required]
**path** | **str** | JSON Pointer to the field that the operation changes. | [required]
**var_from** | **str** | JSON Pointer to the source field, for the `move` and `copy` operations. | [optional] 
**value** | **object** | The value to add, replace or test. Its type depends on the field at `path`; for example a string for `/description` or an object of form element keys and values for `/formData` of a form instance. | [optional] 
}

## Example

```python
from sailpoint.custom_forms.models.operation2 import Operation2

operation2 = Operation2(
op='replace',
path='/description',
var_from='/name',
value=a new description
)

```
[[Back to top]](#) 

