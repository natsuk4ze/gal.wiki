# Sample Codes 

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
      return;
    }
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

1. When the button is pressed, it requests access to the gallery app.

   > The results of access requests vary in detailed behavior 
depending on the OS type and version. To learn more, please see 
[Permissions](https://github.com/natsuk4ze/gal/wiki/Permissions).

2. If the request is granted, the image saving process begins
with error handling provided by `try-catch`.

   > Error handling is recommended in the production code 
in case an image format not supported by the OS is passed.
3. If access is denied, a dialog requesting access is displayed.

   > For more user friendliness, you may want to put a button 
that jumps to the app settings using `url_laucher` or something.


# `putImage` vs `putImageBytes`

If there is no particular reason, you should use `putImage`.

The primary advantage of `putImage` is the increased security in file formatting. 
Additionally, in iOS's photo app, playback of `.gif` files is only possible when saved through `putImage`.
While `putImageBytes` can save files as `.gif`, they likely won't play back in the standard photo app, 
possibly due to metadata issues

|             | `putImage` | `putImageBytes` |
|-------------|------------|-----------------|
|  File type  |   same as file extension     | auto-recognition |
|  Meta Data | can pass | can not pass |

