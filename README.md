# PROJ4DART

> Proj4dart is a Dart library to transform point coordinates from one coordinate system to another, including datum transformations (Dart version of [proj4js/proj4js](https://github.com/proj4js/proj4js)).

[flutter_map](https://pub.dev/packages/flutter_map) uses Proj4dart to support custom coordinate reference systems (CRSs).

## Installing

Use the Dart CLI to add Proj4dart to `pubspec.yaml`.

```sh
dart pub add proj4dart
```

In a Flutter project, use the Flutter CLI.

```sh
flutter pub add proj4dart
```

## Quick start

Transform a WGS 84 point (`EPSG:4326`) to Web Mercator (`EPSG:3857`). The input uses `x` for longitude and `y` for latitude in degrees. The result is in metres.

```dart
import 'package:proj4dart/proj4dart.dart';

void main() {
  final wgs84 = Projection.get('EPSG:4326')!;
  final webMercator = Projection.get('EPSG:3857')!;
  final point = Point(x: 17.8881, y: 46.8923);

  final projected = wgs84.transform(webMercator, point);
  print(projected.toArray()); // [1991294.183259157, 5924512.374958197]
}
```

## Using

### Predefined Projection

There are 3 predefined Projections and 5 aliases by default:

- [EPSG:4326](https://epsg.io/4326), which has the following alias:
  - WGS84
- [EPSG:4269](https://epsg.io/4269)
- [EPSG:3857](https://epsg.io/3857), which has the following aliases:
  - EPSG:3785
  - GOOGLE
  - EPSG:900913
  - EPSG:102113

If you wish to use one of the predefined ones use `Named Projection` which has the following signature:

```dart
final projection = Projection.get('EPSG:4326')!;
```

### User-defined Projection

Proj4dart accepts PROJ strings, OGC WKT definitions, and ESRI WKT definitions. You can find definitions on [epsg.io](https://epsg.io).

The examples below define HD72 / EOV ([EPSG:23700](https://epsg.io/23700)).

Use `Projection.parse(definition)` to create a projection. To register it for later lookup with `Projection.get`, use `Projection.add('EPSG:23700', definition)`.

#### With Proj4 string definition

```dart
const definition =
    '+proj=somerc +lat_0=47.14439372222222 +lon_0=19.04857177777778 '
    '+k_0=0.99993 +x_0=650000 +y_0=200000 +ellps=GRS67 '
    '+towgs84=52.17,-71.82,-14.9,0,0,0,0 +units=m +no_defs';
```

[Full PROJ string example](example/proj4dart_example.dart)

#### With OGC WKT definition

```dart
const definition =
    'PROJCS["HD72 / EOV",'
    'GEOGCS["HD72",DATUM["Hungarian_Datum_1972",'
    'SPHEROID["GRS 1967",6378160,298.247167427,AUTHORITY["EPSG","7036"]],'
    'TOWGS84[52.17,-71.82,-14.9,0,0,0,0],AUTHORITY["EPSG","6237"]],'
    'PRIMEM["Greenwich",0,AUTHORITY["EPSG","8901"]],'
    'UNIT["degree",0.0174532925199433,AUTHORITY["EPSG","9122"]],'
    'AUTHORITY["EPSG","4237"]],'
    'PROJECTION["Hotine_Oblique_Mercator_Azimuth_Center"],'
    'PARAMETER["latitude_of_center",47.14439372222222],'
    'PARAMETER["longitude_of_center",19.04857177777778],'
    'PARAMETER["azimuth",90],'
    'PARAMETER["rectified_grid_angle",90],'
    'PARAMETER["scale_factor",0.99993],'
    'PARAMETER["false_easting",650000],'
    'PARAMETER["false_northing",200000],'
    'UNIT["metre",1,AUTHORITY["EPSG","9001"]],'
    'AXIS["Y",EAST],'
    'AXIS["X",NORTH],AUTHORITY["EPSG","23700"]]';
```

[Full OGC WKT example](example/proj4dart_ogc_wkt_example.dart)

#### With ESRI WKT definition

```dart
const definition =
    'PROJCS["HD72_EOV",'
    'GEOGCS["GCS_HD72",DATUM["D_Hungarian_1972",'
    'SPHEROID["GRS_1967",6378160,298.247167427]],'
    'PRIMEM["Greenwich",0],'
    'UNIT["Degree",0.017453292519943295]],'
    'PROJECTION["Hotine_Oblique_Mercator_Azimuth_Center"],'
    'PARAMETER["latitude_of_center",47.14439372222222],'
    'PARAMETER["longitude_of_center",19.04857177777778],'
    'PARAMETER["azimuth",90],'
    'PARAMETER["scale_factor",0.99993],'
    'PARAMETER["false_easting",650000],'
    'PARAMETER["false_northing",200000],'
    'UNIT["Meter",1]]';
```

[Full ESRI WKT example](example/proj4dart_esri_wkt_example.dart)

#### Grid Based Datum Adjustments

To use `+nadgrids=` in a proj definition, first read your NTv2 `.gsb` file into an `Uint8List`, then pass to `Projection.nadgrid`. E.g:

Dart:
```dart
final bytes = await File('assets/my_grid.gsb').readAsBytes();

Projection.nadgrid('key', bytes);
```

Flutter:
```dart
import 'package:flutter/services.dart' show rootBundle;
final bytes = (await rootBundle.load(fileName)).buffer.asUint8List();

Projection.nadgrid('key', bytes);
```

then use the given key in your definition, e.g. `+nadgrids=@key,null`. See [Proj4 General Parameters](https://proj.maptools.org/gen_parms.html).

Nadgrid example:

```dart
import 'package:flutter/services.dart' show rootBundle;

final bytes = (await rootBundle.load('assets/nzgd2kgrid0005.gsb')).buffer.asUint8List();
Projection.nadgrid('nzgd2kgrid0005.gsb', bytes);

const definition =
    '+proj=longlat +datum=nzgd49 '
    '+towgs84=59.47,-5.04,187.44,0.47,-0.1,1.024,-4.5993 '
    '+nadgrids=nzgd2kgrid0005.gsb +no_defs';
final projection = Projection.add('EPSG:4272', definition);
```

For full example visit [example/proj4dart_shift_grid_example.dart](example/proj4dart_shift_grid_example.dart)

### Transform between Projections

Use one of the definitions above to transform a WGS 84 point to `EPSG:23700` and back.

```dart
final source = Projection.get('EPSG:4326')!;
final target = Projection.parse(definition);
final point = Point(x: 17.888058560281515, y: 46.89226406700879);

final projected = source.transform(target, point);
final roundTrip = target.transform(source, projected);

// With the PROJ string definition:
print(projected.toArray()); // [561651.8408065987, 172658.61998377228]
print(roundTrip.toArray()); // [17.888058565574845, 46.89226406698969]
```

### Transform between Projections using ProjectionTuple

With the same projections and point, `ProjectionTuple` provides `forward` and `inverse` methods.

```dart
final tuple = ProjectionTuple(fromProj: source, toProj: target);
final forward = tuple.forward(point);
final inverse = tuple.inverse(forward);
```

## Validation

The test suite uses **8,411 PROJ strings**, **5,642 OGC WKT definitions**, and **7,426 ESRI WKT definitions**. Forward and inverse transformations are compared with reference results generated by proj4js.

The detailed results include average differences by projection and a sample comparison with PostGIS. [Validation results](doc/validation.md)

## Authors

Proj4dart was ported from [proj4js](https://github.com/proj4js/proj4js) by [Márton Matuz (@maRci002)](https://github.com/maRci002) and [Gergely Padányi-Gulyás (@fegyi001)](https://github.com/fegyi001).
