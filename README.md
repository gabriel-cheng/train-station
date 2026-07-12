# Train Station

> The Train Station project aims to practice databases connections and SQL query best practices.

## 🛢️ Database ERD
![Tela do sistema](./documents/train-station-der.png)

## 🔑 Endpoints

• To access ```station```, ex:
```
• Endpoint: http://localhost:8080/station

• Methods: [GET, POST, PUT, DELETE]

• POST/PUT body request example:
{
    "name": "South Station",
    "address_id": 1
}
```

• To access ```address```, ex:
```
• Endpoint: http://localhost:8080/address

• Methods: [GET, POST, PUT, DELETE]

• POST/PUT body request example:
{
    "street_name": "Atlantic Ave",
    "street_type": "Avenue",
    "street_number": "140",
    "complement": "",
    "city": "Boston",
    "state_province": "Massachusetts",
    "postal_code": "02110",
    "country_code": "US"
}
```

• To access ```trip```, ex:
```
• Endpoint: http://localhost:8080/trip

• Methods: [GET, POST, PUT, DELETE]

• POST/PUT body request example:
{
	"rider_id": "drink_code",
	"origin_station_id": 1,
	"destination_station_id": 2,
	"trip_date": "2026-07-12"
}
```

• To access ```rider```, ex:
```
• Endpoint: http://localhost:8080/rider

• Methods: [GET, POST, PUT, DELETE]

• POST/PUT body request example:
{
    "name": "John Doe",
    "birth_date": "1992-08-15",
    "document_number": "D483921756"
}
```