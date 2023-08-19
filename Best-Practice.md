# Use `try-catch`

Use `try-catch` in production code. `Gal` `throw`s a `GalException` if an error occurs 
while saving media. With `GalException.type.message` you can get a message like "Not enough space for storage." for each type.

```dart
try {
  final path = await getFilePath('assets/done.jpg');
  await Gal.putImage(path, album: album);
} on GalException catch (e) {
  log(e.type.message);
}
```


# `putImage` vs `putImageBytes`

If there is no particular reason, you should use `putImage`.

The primary advantage of `putImage` is file extension is to be taken over from the filename. Conversely, with `putImageBytes`, this is determined automatically and may result in unintended behavior with minor devices and extensions.

