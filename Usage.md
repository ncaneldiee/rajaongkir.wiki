## Initialization

- Default account type is starter

```php
use Ncaneldiee\Rajaongkir;

$rajaongkir = new Rajaongkir\Domestic(YOUR_API_KEY);
```
- You can define your account type with constant `Rajaongkir\Domestic::ACCOUNT_STARTER`, `Rajaongkir\Domestic::ACCOUNT_BASIC`, or `Rajaongkir\Domestic::ACCOUNT_PRO`

```php
use Ncaneldiee\Rajaongkir;

$rajaongkir = new Rajaongkir\Domestic(YOUR_API_KEY, Rajaongkir\Domestic::ACCOUNT_PRO);
```

Tips : use `$rajaongkir->account();` to check your account type

## Province

- Get all province

```php
$rajaongkir->province();
```

- Get province detail based on province id

```php
$rajaongkir->province($id);
```

## City

- Get all city

```php
$rajaongkir->city();
```

- Get all city in a province based on province id

```php
$rajaongkir->city($province);
```

- Get city detail in a province based on province id and city id

```php
$rajaongkir->city($province, $id);
```

## Subdistrict

- Get all subdistrict in a city based on city id

```php
$rajaongkir->subdistrict($city);
```

- Get subdistrict detail in a city based on city id and subdistrict id

```php
$rajaongkir->subdistrict($city, $id);
```

## Courier

- Get all courier

```php
$rajaongkir->courier();
```

- Get all courier with account type support

```php
$rajaongkir->courier('all');
```

- Get courier detail based on courier code

```php
$rajaongkir->courier('courier-code');
```

## Cost

- Get cost based on actual weight

```php
$rajaongkir->cost($origin, $destination, $weight, $courier);
```

Note : `weight` in gram (gr) not kilogram (kg)

- Get cost based on volumetric weight

```php
$rajaongkir->cost($origin, $destination, [
    'length' => $length,
    'width' => $width,
    'height' => $height
], $courier);
```

Note : `length`, `width`, and `height` in centimeter (cm)

- Get cost based on actual or volumetric weight (used actual weight if defined weight greater than volumetric weight)

```php
$rajaongkir->cost($origin, $destination, [
    'weight' => $weight,
    'length' => $length,
    'width' => $width,
    'height' => $height
], $courier);
```

In pro account you can use specific `origin` or `destination` type, like `city` to `city`, `city` to `subdistrict`, or `subdistrict` to `subdistrict`

```php
$rajaongkir->cost(['city' => $city], ['subdistrict' => $subdistrict], $weight, $courier);
```

And you can also combine multiple `courier` with `:` (colon) in a single request

```php
$rajaongkir->cost(['city' => $city], ['subdistrict' => $subdistrict], $weight, 'courier-a:courier-b:courier-c');
```

Note : multiple `courier` in a single request is not available in starter account

## Waybill

- Get Waybill based on waybill id and courier

```php
$rajaongkir->waybill($id, $courier);
```

## International

- Initialization

```php
use Ncaneldiee\Rajaongkir;

$rajaongkirinterntional = new Rajaongkir\International(YOUR_API_KEY);
```

Note : default account type for international shipping is basic

- Get a list or detail of the origin city that support international shipping

```php
$rajaongkirinterntional->origin();

$rajaongkirinterntional->origin($province);

$rajaongkirinterntional->origin($province, $id);
```

- Get a list or detail of the destination country

```php
$rajaongkirinterntional->destination();

$rajaongkirinterntional->destination($id);
```

- Get international cost

```php
$rajaongkirinterntional->cost($origin, $destination, $shipment, $courier);
```

Note : method `cost` in `Rajaongkir\International` have same ability with method `cost` in `Rajaongkir\Domestic` except using  specific `origin` or `destination` type

Tips : use `$rajaongkir->currency();` to rupiah exchange rate