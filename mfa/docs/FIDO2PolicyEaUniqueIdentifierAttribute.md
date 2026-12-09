# FIDO2PolicyEaUniqueIdentifierAttribute

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | The name of a single-value string custom attribute that already exists in the PingOne environment, representing the unique identifier for the authenticator. If you include this field when creating the FIDO policy, a user&#39;s authenticator will be registered only if its identifier matches the value of the custom attribute. | [optional] 

## Methods

### NewFIDO2PolicyEaUniqueIdentifierAttribute

`func NewFIDO2PolicyEaUniqueIdentifierAttribute() *FIDO2PolicyEaUniqueIdentifierAttribute`

NewFIDO2PolicyEaUniqueIdentifierAttribute instantiates a new FIDO2PolicyEaUniqueIdentifierAttribute object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFIDO2PolicyEaUniqueIdentifierAttributeWithDefaults

`func NewFIDO2PolicyEaUniqueIdentifierAttributeWithDefaults() *FIDO2PolicyEaUniqueIdentifierAttribute`

NewFIDO2PolicyEaUniqueIdentifierAttributeWithDefaults instantiates a new FIDO2PolicyEaUniqueIdentifierAttribute object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *FIDO2PolicyEaUniqueIdentifierAttribute) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FIDO2PolicyEaUniqueIdentifierAttribute) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FIDO2PolicyEaUniqueIdentifierAttribute) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *FIDO2PolicyEaUniqueIdentifierAttribute) HasName() bool`

HasName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


