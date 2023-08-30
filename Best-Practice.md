# Use `try-catch`

Use `try-catch` in production code. `Gal` `throw`s a `GalException` if an error occurs 
while saving media. You can get a message for each type with `GalException.type.message`.

```dart
try {
  await Gal.putImage($path);
} on GalException catch (e) {
  log(e.type.message);
}

enum GalExceptionType {
  accessDenied,
  notEnoughSpace,
  notSupportedFormat,
  unexpected;

  String get message => switch (this) {
        accessDenied => 'You do not have permission to access the gallery app.',
        notEnoughSpace => 'Not enough space for storage.',
        notSupportedFormat => 'Unsupported file formats.',
        unexpected => 'An unexpected error has occurred.',
      };
}
```


# `putImage` vs `putImageBytes`

If there is no particular reason, you should use `putImage`.

The primary advantage of `putImage` is file extension is to be taken over from the filename. Conversely, with `putImageBytes`, this is determined automatically and may result in unintended behavior with minor devices and extensions.

|  **Feature**  |                 putImage                   |           putImageBytes           |
|---------------|--------------------------------------------|-----------------------------------|
| **File Name** | Same as input (requires extension e.g .jpg)| andorid:"image" ios:"IMG" + $detectedExtension |
| **File Type** |               Same as input                |          Auto detect           |
