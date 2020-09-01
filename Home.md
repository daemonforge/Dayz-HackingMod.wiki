# Welcome to the Dayz-HackingMod wiki!

## How to Hack


## Config File
```json
{
    "ConfigVersion": "1",
    "Notification": 2,
    "HackableItems": [
        {
            "Type": "tent",
            "StartTime": 45,
            "HackingTime": 600,
            "Batteries": 1,
            "TabletDamage": 15,
            "ChanceOfInterrupt": 0.01
        },
        {
            "Type": "fence",
            "StartTime": 60,
            "HackingTime": 600,
            "Batteries": 2,
            "TabletDamage": 15,
            "ChanceOfInterrupt": 0.01
        },
        {
            "Type": "bbp_t1",
            "StartTime": 60,
            "HackingTime": 900,
            "Batteries": 2,
            "TabletDamage": 15,
            "ChanceOfInterrupt": 0.01
        },
        {
            "Type": "bbp_t2",
            "StartTime": 90,
            "HackingTime": 1200,
            "Batteries": 3,
            "TabletDamage": 15,
            "ChanceOfInterrupt": 0.01
        },
        {
            "Type": "bbp_t3",
            "StartTime": 120,
            "HackingTime": 1800,
            "Batteries": 5,
            "TabletDamage": 15,
            "ChanceOfInterrupt": 0.01
        }
    ],
    "ScriptLogging": 0
}
```

## Types.xml
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<types>
    <type name="DecoderTablet">
        <nominal>8</nominal>
        <lifetime>10800</lifetime>
        <restock>3600</restock>
        <min>3</min>
        <quantmin>-1</quantmin>
        <quantmax>-1</quantmax>
        <cost>100</cost>
        <flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
        <category name="tools"/>
        <usage name="Military"/>
        <usage name="Town"/>
        <usage name="Village"/>
        <usage name="Police"/>
    </type>
    <type name="TabletBattery">
        <nominal>25</nominal>
        <lifetime>10800</lifetime>
        <restock>3600</restock>
        <min>10</min>
        <quantmin>-1</quantmin>
        <quantmax>-1</quantmax>
        <cost>100</cost>
        <flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
        <category name="tools"/>
        <tag name="shelves"/>
        <usage name="Town"/>
        <usage name="Village"/>
        <usage name="Police"/>
    </type>
</types>
```