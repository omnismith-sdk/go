# WorkspaceViewFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Field** | **string** | Attribute slug or UUID, a standard field (&#x60;id&#x60;, &#x60;created_at&#x60;, &#x60;updated_at&#x60;, &#x60;external_key&#x60;), a one-hop reference path &#x60;&lt;reference&gt;.&lt;attribute&gt;&#x60;, or &#x60;\&quot;__restricted__\&quot;&#x60; when hidden from the caller&#39;s role. | 
**Operator** | **string** | Canonical filter operator: eq, neq, gt, gte, lt, lte, contains, not_contains, in, not_in, between, is_empty, is_not_empty | 
**Value** | Pointer to [**NullableWorkspaceViewFilterValue**](WorkspaceViewFilterValue.md) |  | [optional] 
**IsActive** | Pointer to **bool** | Whether this filter condition is currently active in the saved view | [optional] [default to true]

## Methods

### NewWorkspaceViewFilter

`func NewWorkspaceViewFilter(field string, operator string, ) *WorkspaceViewFilter`

NewWorkspaceViewFilter instantiates a new WorkspaceViewFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWorkspaceViewFilterWithDefaults

`func NewWorkspaceViewFilterWithDefaults() *WorkspaceViewFilter`

NewWorkspaceViewFilterWithDefaults instantiates a new WorkspaceViewFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetField

`func (o *WorkspaceViewFilter) GetField() string`

GetField returns the Field field if non-nil, zero value otherwise.

### GetFieldOk

`func (o *WorkspaceViewFilter) GetFieldOk() (*string, bool)`

GetFieldOk returns a tuple with the Field field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetField

`func (o *WorkspaceViewFilter) SetField(v string)`

SetField sets Field field to given value.


### GetOperator

`func (o *WorkspaceViewFilter) GetOperator() string`

GetOperator returns the Operator field if non-nil, zero value otherwise.

### GetOperatorOk

`func (o *WorkspaceViewFilter) GetOperatorOk() (*string, bool)`

GetOperatorOk returns a tuple with the Operator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperator

`func (o *WorkspaceViewFilter) SetOperator(v string)`

SetOperator sets Operator field to given value.


### GetValue

`func (o *WorkspaceViewFilter) GetValue() WorkspaceViewFilterValue`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *WorkspaceViewFilter) GetValueOk() (*WorkspaceViewFilterValue, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *WorkspaceViewFilter) SetValue(v WorkspaceViewFilterValue)`

SetValue sets Value field to given value.

### HasValue

`func (o *WorkspaceViewFilter) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *WorkspaceViewFilter) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *WorkspaceViewFilter) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil
### GetIsActive

`func (o *WorkspaceViewFilter) GetIsActive() bool`

GetIsActive returns the IsActive field if non-nil, zero value otherwise.

### GetIsActiveOk

`func (o *WorkspaceViewFilter) GetIsActiveOk() (*bool, bool)`

GetIsActiveOk returns a tuple with the IsActive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsActive

`func (o *WorkspaceViewFilter) SetIsActive(v bool)`

SetIsActive sets IsActive field to given value.

### HasIsActive

`func (o *WorkspaceViewFilter) HasIsActive() bool`

HasIsActive returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


