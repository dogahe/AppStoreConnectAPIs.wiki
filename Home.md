# Editing App Store Connect APIs

### Get App Information
`curl -v -H 'Authorization: Bearer YOUR_TOKEN' "https://api.appstoreconnect.apple.com/v1/apps?filter[id]=YOUR_APP_ID"`

### Get App Price
`curl -v -H 'Authorization: Bearer YOUR_TOKEN' "https://api.appstoreconnect.apple.com/v1/apps/YOUR_APP_ID/prices?include=priceTier"`

### Change App Price
`PATCH https://api.appstoreconnect.apple.com/v1/apps/YOUR_APP_ID`

`Authorization: Bearer YOUR_TOKEN`

Body:

```
{
    "data": {
        "type": "apps",
        "id": "YOUR_APP_ID",
        "relationships": {
            "prices": {
                "data": [
                    { "type": "appPrices", "id": "${new-price-1}" }
                ]
            }
        }
    },
    "included": [{
        "id": "${new-price-1}",
        "type":"appPrices",
        "relationships": {
            "priceTier": {
                "data":{ "type": "priceTiers", "id": "5"}
            }
        }
    }]
}
```

### References
* WWDC Video: https://developer.apple.com/videos/play/wwdc2020/10004/
* Apple Developer Documentation: https://developer.apple.com/documentation/appstoreconnectapi/modify_an_app
