### Request
```
{
  "slice1.origin":"LHR",
  "slice1.destination":"BCN",
  "slice1.departureDate":"2021-03-23",
  "slice2.origin":"BCN",
  "slice2.destination":"LHR",
  "slice2.departureDate":"2021-03-25",
  "slice2.cabinClass":"economy",
  "adult":"1",
  "child":"2"
}
```
### Curl
```
curl --location --request GET 'http://localhost:8090/air/listings/?slice1.origin=LHR&slice1.destination=BCN&slice1.departureDate=2021-03-23&slice2.origin=BCN&slice2.destination=LHR&slice2.departureDate=2021-03-25&slice2.cabinClass=economy&adult=1&child=2'
```

### Swagger UI
yet to upload