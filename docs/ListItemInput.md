# ListItemInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | **string** | Display label / value for this choice option. | 
**SortOrder** | Pointer to **int32** | Sorting rank for displaying this option in selection lists (lower numbers appear first). | [optional] [default to 0]
**Id** | Pointer to **NullableString** | Optional explicit UUID for the list item. Generated automatically if omitted. | [optional] 
**Tone** | Pointer to **string** | Semantic tone for this choice option. | [optional] [default to "neutral"]

## Methods

### NewListItemInput

`func NewListItemInput(value string, ) *ListItemInput`

NewListItemInput instantiates a new ListItemInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListItemInputWithDefaults

`func NewListItemInputWithDefaults() *ListItemInput`

NewListItemInputWithDefaults instantiates a new ListItemInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *ListItemInput) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ListItemInput) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ListItemInput) SetValue(v string)`

SetValue sets Value field to given value.


### GetSortOrder

`func (o *ListItemInput) GetSortOrder() int32`

GetSortOrder returns the SortOrder field if non-nil, zero value otherwise.

### GetSortOrderOk

`func (o *ListItemInput) GetSortOrderOk() (*int32, bool)`

GetSortOrderOk returns a tuple with the SortOrder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSortOrder

`func (o *ListItemInput) SetSortOrder(v int32)`

SetSortOrder sets SortOrder field to given value.

### HasSortOrder

`func (o *ListItemInput) HasSortOrder() bool`

HasSortOrder returns a boolean if a field has been set.

### GetId

`func (o *ListItemInput) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListItemInput) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListItemInput) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ListItemInput) HasId() bool`

HasId returns a boolean if a field has been set.

### SetIdNil

`func (o *ListItemInput) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *ListItemInput) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetTone

`func (o *ListItemInput) GetTone() string`

GetTone returns the Tone field if non-nil, zero value otherwise.

### GetToneOk

`func (o *ListItemInput) GetToneOk() (*string, bool)`

GetToneOk returns a tuple with the Tone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTone

`func (o *ListItemInput) SetTone(v string)`

SetTone sets Tone field to given value.

### HasTone

`func (o *ListItemInput) HasTone() bool`

HasTone returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


