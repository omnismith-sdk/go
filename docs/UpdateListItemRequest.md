# UpdateListItemRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | **string** | Updated display value / label for this list item. | 
**SortOrder** | Pointer to **int32** | Updated display sorting rank (lower numbers appear first). | [optional] [default to 0]
**Tone** | Pointer to **string** | Semantic tone for this choice option. | [optional] [default to "neutral"]

## Methods

### NewUpdateListItemRequest

`func NewUpdateListItemRequest(value string, ) *UpdateListItemRequest`

NewUpdateListItemRequest instantiates a new UpdateListItemRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateListItemRequestWithDefaults

`func NewUpdateListItemRequestWithDefaults() *UpdateListItemRequest`

NewUpdateListItemRequestWithDefaults instantiates a new UpdateListItemRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *UpdateListItemRequest) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *UpdateListItemRequest) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *UpdateListItemRequest) SetValue(v string)`

SetValue sets Value field to given value.


### GetSortOrder

`func (o *UpdateListItemRequest) GetSortOrder() int32`

GetSortOrder returns the SortOrder field if non-nil, zero value otherwise.

### GetSortOrderOk

`func (o *UpdateListItemRequest) GetSortOrderOk() (*int32, bool)`

GetSortOrderOk returns a tuple with the SortOrder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSortOrder

`func (o *UpdateListItemRequest) SetSortOrder(v int32)`

SetSortOrder sets SortOrder field to given value.

### HasSortOrder

`func (o *UpdateListItemRequest) HasSortOrder() bool`

HasSortOrder returns a boolean if a field has been set.

### GetTone

`func (o *UpdateListItemRequest) GetTone() string`

GetTone returns the Tone field if non-nil, zero value otherwise.

### GetToneOk

`func (o *UpdateListItemRequest) GetToneOk() (*string, bool)`

GetToneOk returns a tuple with the Tone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTone

`func (o *UpdateListItemRequest) SetTone(v string)`

SetTone sets Tone field to given value.

### HasTone

`func (o *UpdateListItemRequest) HasTone() bool`

HasTone returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


