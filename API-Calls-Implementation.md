**To use API calls as part of testing, they must be described.**     

**To perform API calls we using gems:**     
```ruby 
gem 'faraday', '~> 1.3' #HTTP client library  
gem 'faraday-cookie_jar', '~> 0.0.7' #API calls with cookies gem'faraday_middleware', '~> 1.0' #Common tools for API calls (like Redirect, etc)  
gem 'oj', '~> 3.11', '>= 3.11.3' #A fast JSON parser and Object marshaller 
```
    
**In order to describe the API, the call is needed:**     
1. In service/endpoints create or use the already existing endpoint class for API call. Example: MemberEndpoint 
(located at `service/tas/endpoints/member_endpoint.rb`)
2. Inherit it from BaseTASEndpoint class (located at `service/tas/endpoints/_base_tas_api_client.rb`)
3. Specify the API path as a constant. Example: TAS_V4_MEMBER_CONSULTATIONS='v4/members/%s/consultations'
4. Implement API call using specified path. Example:       
```ruby
  # status should be All, Upcoming, Cancelled
  def retrieve_member_consultations(member_id, consult_status = 'All', specialty_name = nil, expected_code = 200)
    LOGGER.info("Retrieve consultation using #{TAS_V4_MEMBER_CONSULTATIONS} with expected code #{expected_code}")
    params = {}
    params['consult_status'] = consult_status
    params['specialty_name'] = specialty_name unless specialty_name.nil?
    get(format(TAS_V4_MEMBER_CONSULTATIONS, member_id), expected_code, params)
  end
```     
**In this request, we can see the implementation of the receipt of member consultations using get request with query params.**        

Currently 5 API calls are implemented:     
* GET
* GET with payload
* POST
* PUT
* DELETE           

Detailed description of the call data you can find directly in **BaseAPIClient** class
Payloads that uses in API calls are defined by FactoryBot models. FactoryBot models locates in service/tas/factories. Example: service/tas/factories/group/group_factory.rb

**To implement API call with payload  is needed:**
1. Convert JSON payload (API call body) to FactoryBot model. Create FactoryBot model in service/tas/factories/<your_specific_folder>/<your_specific_model>_factory.rb
Example of payload in JSON format: 
```json
  {
    "group": {
        "parent_organization_id": 313,
        "group_nm": "auto_group_y4lv1qvicgk5xkth6cqal0qh9rb11kab",
        "registration_group_cd": "TG_g967pugst7xryuggrf6jai1gkfsx2561",
        "card_nm": "CD_kb36q85pjx",
        "group_type_cd": "GROUPTYPE_COMPANY",
        "lob_cd": "LOBTYPE_MEDICAID",
        "lob_state": "CT",
        "fees": {
            "primary_registration": {
                "member": "0.00",
                "company": "0.00"
            },
            "dependent_registration": {
                "member": "0.00",
                "company": "0.00"
            }
        }
    }
}
```

Converted JSON object into FactoryBot model. Example:     
```ruby
FactoryBot.define do
  factory :tas_group_payload, class: Hash do
    transient do
      random_group_data { {} }
    end
 
    parent_organization_id { random_group_data['organization_id'] }
    group_nm { random_group_data['name'] }
    registration_group_cd { random_group_data['code'] }
    card_nm { random_group_data['card_name'] }
    group_type_cd { GROUP_TYPES[random_group_data['functions']['group_type']] }
    lob_state { random_group_data['address']['state'] }
    primary_source_cd { 'REGTYPE_OPEN' }
    dependent_source_cd { 'REGTYPE_OPEN' }
    lob_cd do
      random_group_data['functions']['additional_insurance'] ? 'LOBTYPE_MEDICAID' : 'LOBTYPE_NOTKNOWN'
    end
    fees { FactoryBot.build(:tas_group_fees_payload) }
 
    initialize_with { { 'group' => attributes.stringify_keys } }
  end
 
  factory :tas_group_fees_payload, class: Hash do
    primary_registration { FactoryBot.build(:tas_group_fee_payload) }
    dependent_registration { FactoryBot.build(:tas_group_fee_payload) }
    initialize_with { attributes.stringify_keys }
  end
 
  factory :tas_group_fee_payload, class: Hash do
    member { '0.00' }
    company { '0.00' }
    initialize_with { attributes.stringify_keys }
  end
end
```
This example describes the converted Json to create group.

To describe JSON objects, you can use methods:
key_value - JSON key - value. Example: "logged_in_member_id": "764"
object - JSON object. Example: 
     
<table>
    
<tr>
<th>JSON object</th>
<th>FactoryBot model</th>
</tr>

<tr>
<td>

```json
"demographic_info": {
    "language_cd": "LANGUAGE_EN",
    "special_needs": "N",
    "gender_cd": "GENDER_FEMALE",
    "dob": "12/12/1995",
    "first_nm": "First5",
    "last_nm": "Last5"
}
```

</td>
<td>

```ruby
demographic_info { FactoryBot.build(:dependent_child_demographic_info, member_data:) }
 
factory :dependent_child_demographic_info, class: Hash do
    transient do
      member_data { '' }
    end
 
    dob { member_data['dob'].strftime('%m/%d/%Y') }
    language_cd { 'LANGUAGE_EN' }
    special_needs { 'N' }
    gender_cd { "GENDER_#{member_data['gender'].upcase}" }
    first_nm { member_data['first_name'] }
    last_nm { member_data['last_name'] }
 
    initialize_with { attributes }
  end
```

</td>
</tr>
</table>

array_of_objects - JSON Array with objects. Example:
<table>
    
<tr>
<th>JSON Array with objects</th>
<th>FactoryBot model</th>
</tr>

<tr>
<td>

```json
"email_addresses": [
    {
        "email_type_cd": "EMAILTYPE_HOME",
        "email_address_confirmation": "member4f02cdcf2a6@mailinator.com",
        "email_address": "member4f02cdcf2a6@mailinator.com"
    }
]
```

</td>
<td>

```ruby
email_addresses { FactoryBot.build(:dependent_child_email_addresses, email_address: member_data['email']) }
 
factory :dependent_child_email_addresses, class: Hash do
    email_type_cd { 'EMAILTYPE_HOME' }
    email_address { '' }
    email_address_confirmation { email_address }
 
    initialize_with { [attributes] }
  end
```

</td>
</tr>
</table>       

array_of_values - JSON Array with values only. Example: 
<table>
    
<tr>
<th>JSON Array</th>
<th>FactoryBot model</th>
</tr>

<tr>
<td>

```json
"requested_dates": [
    "2021-03-22T16:00:00+02:00",
    "2021-03-23T16:30:00+02:00",
    "2021-03-23T15:00:00+02:00"
]
```

</td>
<td>

```ruby
requested_dates do
      [
        (Date.today + 4).to_time.getlocal(TZInfo::Timezone.get(time_zone).current_period.offset.utc_total_offset).strftime('%FT%T%:z'),
        (Date.today + 5).to_time.getlocal(TZInfo::Timezone.get(time_zone).current_period.offset.utc_total_offset).strftime('%FT%T%:z'),
        (Date.today + 6).to_time.getlocal(TZInfo::Timezone.get(time_zone).current_period.offset.utc_total_offset).strftime('%FT%T%:z')
      ]
    end
```

</td>
</tr>
</table>       
     
2. Add function to generate payload and sent request. Example of FactoryBot model usage:    
```ruby
group_payload = FactoryBot.build(:tas_group_payload, random_group_data:)
@tas_endpoints.group_endpoint.new_group(group_payload)
```
3. Using the comment, specify that this endpoint call uses this payload FactoryBot model. Example:  
```ruby
  # @param payload [Hash] (see group_factory.rb)
       def new_group(payload, expected_code = 201)
         LOGGER.info("Creating TAS group with expected code #{expected_code}")
         begin
           post(TAS_V1_GROUPS, payload, expected_code)
         rescue StandardError => error
           raise unless error.message.include?('RecordNotUnique')
         end
       end
```
