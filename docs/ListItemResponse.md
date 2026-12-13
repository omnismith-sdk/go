# ListItemResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Unique identifier for the list item | [optional] 
**AttributeId** | Pointer to **string** | UUID of the parent List attribute | [optional] 
**Value** | Pointer to **string** | Display label / choice value | [optional] 
**SortOrder** | Pointer to **int32** | Display sorting rank (lower numbers first) | [optional] 
**Tone** | Pointer to **string** | Semantic tone for this choice option | [optional] 

## Methods

### NewListItemResponse

`func NewListItemResponse() *ListItemResponse`

NewListItemResponse instantiates a new ListItemResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListItemResponseWithDefaults

`func NewListItemResponseWithDefaults() *ListItemResponse`

NewListItemResponseWithDefaults instantiates a new ListItemResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListItemResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListItemResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListItemResponse) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ListItemResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAttributeId

`func (o *ListItemResponse) GetAttributeId() string`

GetAttributeId returns the AttributeId field if non-nil, zero value otherwise.

### GetAttributeIdOk

`func (o *ListItemResponse) GetAttributeIdOk() (*string, bool)`

GetAttributeIdOk returns a tuple with the AttributeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributeId

`func (o *ListItemResponse) SetAttributeId(v string)`

SetAttributeId sets AttributeId field to given value.

### HasAttributeId

`func (o *ListItemResponse) HasAttributeId() bool`

HasAttributeId returns a boolean if a field has been set.

### GetValue

`func (o *ListItemResponse) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ListItemResponse) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ListItemResponse) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *ListItemResponse) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetSortOrder

`func (o *ListItemResponse) GetSortOrder() int32`

GetSortOrder returns the SortOrder field if non-nil, zero value otherwise.

### GetSortOrderOk

`func (o *ListItemResponse) GetSortOrderOk() (*int32, bool)`

GetSortOrderOk returns a tuple with the SortOrder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSortOrder

`func (o *ListItemResponse) SetSortOrder(v int32)`

SetSortOrder sets SortOrder field to given value.

### HasSortOrder

`func (o *ListItemResponse) HasSortOrder() bool`

HasSortOrder returns a boolean if a field has been set.

### GetTone

`func (o *ListItemResponse) GetTone() string`

GetTone returns the Tone field if non-nil, zero value otherwise.

### GetToneOk

`func (o *ListItemResponse) GetToneOk() (*string, bool)`

GetToneOk returns a tuple with the Tone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTone

`func (o *ListItemResponse) SetTone(v string)`

SetTone sets Tone field to given value.

### HasTone

`func (o *ListItemResponse) HasTone() bool`

HasTone returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


