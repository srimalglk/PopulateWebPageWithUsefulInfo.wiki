#CuRL

Following curl request worked

curl -X GET --header "Accept: application/json" --header "X-AUTH-TOKEN: 6c2d5e8d43f3f565b2aed443e993ad7e" "https://duedil.io/v4/company/gb/07812420/addresses.json"

Issue was the quotes replaced ' with "

#POSTMAN

No luck yet have contacted DueDil integration contact