# Known Issues and Workarounds

Our initial release has gone out with a handful of known issues. This page centralizes these known gaps and recommends workarounds.

## Unsupported `google.colab` functionality

There are some `google.colab` libraries and features that do not currently work in VS Code due to their reliance on the Colab Web UI. These are listed below, alongside any known workarounds until we're able to fix them.

### `auth.authenticate_user()`

This currently shows the auth URL in the _QuickPick_ menu at the top of the screen, making it impossible to click on the URL.

The workaround is to use the relevant [Python Cloud Client Library](https://docs.cloud.google.com/python/docs/reference).

### `drive.mount()`

There's no way to mount Google Drive from VS Code today. You can interact with your Drive contents through the [Drive Python API](https://developers.google.com/workspace/drive/api/quickstart/python).

### `files.download()`

You can use a widget to download a file from your runtime, see [this notebook](https://colab.research.google.com/drive/1VXiCVNqE_9bUHnUDIDAt-wEOd_VmlFVq) for an example.

### `files.upload()` and `files.upload_file()`

The [File Upload](https://ipywidgets.readthedocs.io/en/8.1.3/examples/Widget%20List.html#file-upload) IPyWidget can be used to upload your files to the kernel.

### `sheets.InteractiveSheet()`

The Google Sheets module relies on `auth.authenticate_user`. See above. Due to this, there is no known workaround.

### `userdata.get()`

`userdata.get` currently returns an error. The only current workaround is to copy your secret value from the Colab Web UI, and paste it into your notebook.
