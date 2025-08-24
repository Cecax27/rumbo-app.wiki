# Table in Supabase

Table `reports`

| Campo       | Tipo      | Descripción                |
|-------------|-----------|----------------------------|
| id          | uuid      | Identificador único        |
| user_id     | uuid      | Relación con auth.users    |
| created_at  | timestamp | Fecha automática           |
| device_info | json      | Info del dispositivo       |
| app_version | text      | Versión de la app          |
| message     | text      | Texto del reporte          |

## How to insert

```
const { data, error } = await supabase
  .from('reports')
  .insert([
    { some_column: 'someValue', other_column: 'otherValue' },
  ])
  .select()
 ```

# App version

* Update the app version in **app.json** each build.
* To get the version in javascript:
```    
import DeviceInfo from 'react-native-device-info';
    const version = DeviceInfo.getVersion(); // "1.1.0"
    const build = DeviceInfo.getBuildNumber(); // "2"
```

# Device info

* OS and version
DeviceInfo.getSystemName() → "Android" / "iOS".
DeviceInfo.getSystemVersion() → "14.4".

* Device model
DeviceInfo.getModel() → "iPhone 13" / "Pixel 7".

* Manufacter
DeviceInfo.getBrand() → "Apple" / "Samsung".

* App info
DeviceInfo.getBuildNumber() → build interno.

* Region and language
DeviceInfo.getDeviceLocale() → "es-MX".
DeviceInfo.getDeviceCountry() → "MX".

## Device info JSON

```
{
  "os": "Android",
  "os_version": "14",
  "brand": "Samsung",
  "model": "Galaxy S22",
  "locale": "es-MX",
  "country": "MX",
  "build_number": "12",
}
```