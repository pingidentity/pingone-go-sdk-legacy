# FIDO2PolicyUserVerificationPinRequirement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MinLength** | Pointer to **int32** | When &#x60;pinRequirement.option&#x60; is set to &#x60;ENABLED&#x60; or &#x60;OPTIONAL&#x60;, use &#x60;minLength&#x60; to specify the minimum PIN code length that you require. | [optional] 
**Option** | [**EnumFIDO2PolicyPinRequirementOption**](EnumFIDO2PolicyPinRequirementOption.md) |  | 

## Methods

### NewFIDO2PolicyUserVerificationPinRequirement

`func NewFIDO2PolicyUserVerificationPinRequirement(option EnumFIDO2PolicyPinRequirementOption, ) *FIDO2PolicyUserVerificationPinRequirement`

NewFIDO2PolicyUserVerificationPinRequirement instantiates a new FIDO2PolicyUserVerificationPinRequirement object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFIDO2PolicyUserVerificationPinRequirementWithDefaults

`func NewFIDO2PolicyUserVerificationPinRequirementWithDefaults() *FIDO2PolicyUserVerificationPinRequirement`

NewFIDO2PolicyUserVerificationPinRequirementWithDefaults instantiates a new FIDO2PolicyUserVerificationPinRequirement object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMinLength

`func (o *FIDO2PolicyUserVerificationPinRequirement) GetMinLength() int32`

GetMinLength returns the MinLength field if non-nil, zero value otherwise.

### GetMinLengthOk

`func (o *FIDO2PolicyUserVerificationPinRequirement) GetMinLengthOk() (*int32, bool)`

GetMinLengthOk returns a tuple with the MinLength field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinLength

`func (o *FIDO2PolicyUserVerificationPinRequirement) SetMinLength(v int32)`

SetMinLength sets MinLength field to given value.

### HasMinLength

`func (o *FIDO2PolicyUserVerificationPinRequirement) HasMinLength() bool`

HasMinLength returns a boolean if a field has been set.

### GetOption

`func (o *FIDO2PolicyUserVerificationPinRequirement) GetOption() EnumFIDO2PolicyPinRequirementOption`

GetOption returns the Option field if non-nil, zero value otherwise.

### GetOptionOk

`func (o *FIDO2PolicyUserVerificationPinRequirement) GetOptionOk() (*EnumFIDO2PolicyPinRequirementOption, bool)`

GetOptionOk returns a tuple with the Option field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOption

`func (o *FIDO2PolicyUserVerificationPinRequirement) SetOption(v EnumFIDO2PolicyPinRequirementOption)`

SetOption sets Option field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


