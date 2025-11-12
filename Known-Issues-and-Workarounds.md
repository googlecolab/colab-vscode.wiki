# Known Issues and Workarounds

There are some `google.colab` libraries and features that do not currently work in VS Code due to their reliance on the Colab Web UI. This tracks these issues, as well as any known workarounds until a fix is out.

## `auth.authenticate_user()`
This currently shows the auth URL in the QuickPick menu at the top of the screen, making it impossible to click on the URL. There is no known workaround.

## `drive.mount()`
There’s no way to mount Google Drive from VSCode today. You can interact with your Drive contents through the [Drive Python API](https://developers.google.com/workspace/drive/api/quickstart/python).

## `files.download()`
You can use a widget to download a file from your runtime - see [this notebook](https://colab.research.google.com/drive/1VXiCVNqE_9bUHnUDIDAt-wEOd_VmlFVq) as an example.

## `files.upload()` and `files.upload_file()`
The [File Upload](https://ipywidgets.readthedocs.io/en/8.1.3/examples/Widget%20List.html#file-upload) IPyWidget can be used to upload your files to the kernel.

## `sheets.InteractiveSheet()`
The Google Sheets module relies on auth.authenticate_user, which is not supported in the extension nor does it have a known workaround.

## `userdata.get()`
userdata.get does not currently work in VSCode, and will return an error. The only current workaround is to copy your secret value from the Colab Web UI, and paste it into your notebook.
