Our initial release has gone out with a handful of known issues. This page centralizes these known gaps and recommends workarounds.

# Unsupported `google.colab` functionality

There are some `google.colab` libraries and features that do not currently work in VS Code due to their reliance on the Colab Web UI. These are listed below, alongside any known workarounds until we're able to fix them.

## `auth.authenticate_user()`

This currently shows the auth URL in the _QuickPick_ menu at the top of the screen, making it impossible to click on the URL.

The workaround is to use the relevant [Python Cloud Client Library](https://docs.cloud.google.com/python/docs/reference).

## `drive.mount()`

An experimental feature is recently launched in v0.2.0 to support `drive.mount()`. See this [page](https://github.com/googlecolab/colab-vscode/wiki/User-Guide#drive-mounting) for how to enable and use this feature.

Alternatively, you can interact with your Drive contents through the [Drive Python API](https://developers.google.com/workspace/drive/api/quickstart/python).

## `files.download()`

You can use a widget to download a file from your runtime, see [this notebook](https://colab.research.google.com/drive/1VXiCVNqE_9bUHnUDIDAt-wEOd_VmlFVq) for an example.

## `files.upload()` and `files.upload_file()`

The [File Upload](https://ipywidgets.readthedocs.io/en/8.1.3/examples/Widget%20List.html#file-upload) IPyWidget can be used to upload your files to the kernel.

## `sheets.InteractiveSheet()`

The Google Sheets module relies on `auth.authenticate_user`. See above. Due to this, there is no known workaround.

## `userdata.get()`

`userdata.get` currently returns an error. The only current workaround is to go to the Colab Web UI and copy the secret value there.

To make the secret value available to your code without putting it into the actual notebook, you can use an ipywidget text input to store the value in an environment variable, like the following:

```python
import ipywidgets as widgets
from IPython.display import display, clear_output
import os

def input_secret(secret_name):
  def handle_submit(sender):
      user_value = sender.value
      os.environ[secret_name] = user_value
      print(f"Environment variable {secret_name} set")
      with output_area:
          clear_output()

  # Create a text input widget
  text_input = widgets.Text(
      value='',
      placeholder=f'Value for {secret_name}',
      description=f'Secret Value',
      disabled=False
  )

  # Create an output widget to control clearing
  output_area = widgets.Output()

  # Link the submit event to the handler function
  text_input.on_submit(handle_submit)

  # Display the widget inside the output area, then display the output area
  with output_area:
      display(text_input)
  display(output_area)

input_secret("GEMINI_API_KEY")
```

## Plotly doesn't render

See [#339](https://github.com/googlecolab/colab-vscode/issues/339) for full context. Currently, Plotly plots don't render. This is because the Plotly library looks for the `google.colab` module in the Python environment and sets `default_renderer` to `"colab"` when it's not already set ([source](https://github.com/plotly/plotly.py/blob/f4236c224d4d17c626d63bdce5e84d38be848a60/plotly/io/_renderers.py#L495)).

The workaround is to set `pio.renderers.default = "vscode"`.