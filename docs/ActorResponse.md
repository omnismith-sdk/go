# ActorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | **string** | Principal category | 
**Id** | **string** | Principal identifier (user UUID, OAuth client id, \&quot;assistant\&quot;, token UUID, automation UUID, or inbound endpoint UUID) | 
**Name** | **string** | Human-readable principal display name (user email, OAuth client name, \&quot;Assistant\&quot;, token name, automation name, or inbound endpoint name) | 

## Methods

### NewActorResponse

`func NewActorResponse(kind string, id string, name string, ) *ActorResponse`

NewActorResponse instantiates a new ActorResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewActorResponseWithDefaults

`func NewActorResponseWithDefaults() *ActorResponse`

NewActorResponseWithDefaults instantiates a new ActorResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *ActorResponse) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ActorResponse) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ActorResponse) SetKind(v string)`

SetKind sets Kind field to given value.


### GetId

`func (o *ActorResponse) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ActorResponse) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ActorResponse) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *ActorResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ActorResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ActorResponse) SetName(v string)`

SetName sets Name field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


