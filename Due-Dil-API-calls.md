
#Company name Search
https://duedil.io/v4/company/{countryCode}/{companyId}/telephone-numbers.{format}

POST
https://duedil.io/v4/search/companies.json

{
"criteria": {
"name": "Syngco",
"countryCodes": {
"values": [
"gb"
],
"mode": "any"
}
}
}

#Company Telephone Numbers
https://duedil.io/v4/company/{countryCode}/{companyId}/telephone-numbers.{format}

GET
https://duedil.io/v4/company/gb/06999618/telephone-numbers.json
{
"countryCode": "GB",
"companyId": "06999618",
"pagination": {
"offset": 0,
"limit": 10,
"total": 2
}
}

Company Industry

https://duedil.io/v4/company/{countryCode}/{companyId}/industries.{format}

GET
https://duedil.io/v4/company/gb/06999618/industries.json
{
"countryCode": "GB",
"companyId": "05236274",
"pagination": {
"offset": 0,
"limit": 10,
"total": 4
}
}