 Let's see this [code in example](https://github.com/natsuk4ze/gal/blob/main/example/lib/main.dart#L46-L76).

```dart
_Button(
  onPressed: () async {
    final requestGranted = await Gal.requestAccess();
    if (requestGranted) {
      final path = await getFilePath('assets/done.jpg');
      try {
        await Gal.putImage(path);
      } on GalException catch (e) {
        log(e.toString());
      }
    }
    // ignore: use_build_context_synchronously
    if (!context.mounted) return;
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: const Text("Unable to save"),
        content: const Text(
            "Please allow access to the Photos app."),
        actions: [
          TextButton(
            child: const Text("OK"),
            onPressed: () => Navigator.pop(context),
          ),
        ],
      ),
    );
  },
  label: 'Best Practice',
  icon: Icons.done,
),
```

Here is an explanation of what we are doing here.

1. When the button is pressed, it requests access to the gallery application.

   > In this case, `Android (>=29,<23)` always returns `true` because 
writing to the gallery app is allowed by default, otherwise a `native dialog` 
is displayed for each request until the user allows it. 
`iOS` displays the `native dialog` only once the first time, and 
If the user is denied, `false` is always returned until 
the setting is changed by the user.

2. If the request is granted, the image saving process begins
with error handling provided by `try-catch`.

   > Error handling is recommended in the production code 
in case an image format not supported by the OS is passed.
3. If access is denied, a dialog requesting access is displayed.

   > For more user friendliness, you may want to put a button 
that jumps to the app settings using `url_laucher` or something similar.
