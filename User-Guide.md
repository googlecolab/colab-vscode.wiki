# Hello World 🌎

Provision your first server by opening a notebook (`.ipynb`), clicking _Select Kernel_ in the top right and selecting _Colab_.

<img width="800px" alt="selecting a kernel with the Colab option highlighted" src="https://github.com/user-attachments/assets/1c37673c-f5fe-41fa-862e-ccbbe964047b" />

Either _Auto Connect_ to a default Colab server or select _New Colab Server_ to provision a specific machine type.

<img width="800px" alt="the Colab options when selecting a kernel" src="https://github.com/user-attachments/assets/8a5ed28f-783a-4f9f-80b7-37f8ee047ec5" />

When prompted to _sign in using Google_, select _Allow_. You may be prompted to allow VS Code to open external links. Once you consent, your browser will open and you can select the account you wish to use and complete the OAuth sign-in flow.

<img width="800px" alt="the Google OAuth consent screen where a user can select the account they want to sign in with and continue" src="https://github.com/user-attachments/assets/9b45b91d-0adb-405c-9bd6-7822b39ad5b8" />

Upon signing in, you should be automatically redirected back to VS Code. Depending on whether you have previously allowed your browser and VS Code to open links, you may be prompted before automatic redirection.

Once signed in, select the kernel you'd like to connect to. 

<img width="800px" alt="select the Colab kernel to connect to" src="https://github.com/user-attachments/assets/4f9c9a2d-6e5c-4174-86a7-4f6efc620fac" />

Write some code!

<img width="800px" alt="a successfully executed cell in a Jupyter notebook connected to a Colab server" src="https://github.com/user-attachments/assets/0de0530a-f5e8-418a-9843-1ac2c883b7e1" />

# Managing servers

## Removing a server

A server can be removed by either:

- Opening the command palette (`[Ctrl|Cmd]+Shift+P`) and invoking the `Colab: Remove Server` command, or
- Clicking the _Colab_ button at the top of the notebook and selecting _Remove Server_.

## Provisioning a new server

Decided you want a different machine type? Doing work in parallel across notebooks? A new server can be provisioned by following the same steps detailed above (in the _Hello World 🌎_ section) and selecting the _New Colab Server_ option.

# Monitoring usage

## Status Bar

Once you signed in with Colab, you will see a Colab icon at the bottom right of your VS Code status bar with your current consumption rate:

<img width="1728" height="38" alt="ColabStatusBar" src="https://github.com/user-attachments/assets/b5de98fe-f72f-4ba8-a2c0-1f2bc839fc6f" />

On hover, you can see more details about your current usage based on your Colab subscription.

## Activity Bar

See [Resource Monitor](#resource-monitor) in the _Experimental Features_ section.

# Working with files

## Activity Bar

Colab exposes an activity bar entry (the left panel, by default). Here in the _Contents_ view, you can view Colab servers and interact with their `/content` directories right in VS Code.

## Uploading Files to Colab Servers

Once you've connected to a Colab server, you can right click files and folders in your VS Code _Explorer view_ (or multi-selections of them) then select _Upload to Colab_.

If you only have one server assigned, your upload will begin immediately. If you have multiple servers, select the server you'd like to upload to.

The notification should communicate the outcome, but you can always manually peruse the Colab server's filesystem (e.g. `!ls /content`).

https://github.com/user-attachments/assets/5440196d-ac36-4e03-83b7-750adc461b19

## Mounting Google Drive

To get started, you can either:

- Open the command palette (`[Ctrl|Cmd]+Shift+P`) and invoke the `Colab: Mount Google Drive to Server...` command, or
- Click the _Colab_ button at the top of the notebook and select _Mount Google Drive to Server_.

This will append a new cell to the active notebook with the snippet to kick-off Drive mounting:

[Drive mounting demo](https://github.com/user-attachments/assets/53768285-d174-4ed9-a23d-4e720505e3d7)

# Coming from Colab on the web?

Are you coming from using Colab on the web? Learn about some of the differences and parallels between Colab on the web and Colab in VS Code.

## Runtimes, servers, kernels and sessions

When you go to https://colab.research.google.com/, you write some code, click ▶ and it auto-magically works! For a majority of Colab users, that simplicity is exactly what they want and love. This _auto-magical_ executor of code is referred to as a _Runtime_ in Colab on the web. In order to best understand how Colab's exposed in VS Code, the following terms are defined:

- A _Jupyter Server_: this core backend application that orchestrates the entire notebook experience. The intermediary between the notebook frontend (e.g. the Colab website or the VS Code notebook) and the computation engine (kernels).
- A _Kernel_: the computation engine that executes notebook code. When you click ▶ on a cell, that code is sent to a kernel which returns the output back to the server to be displayed in the notebook. Kernels are language specific (e.g. Python, Julia or R).
- A _Session_: links a specific notebook to a specific kernel instance.

**Analogy**: A restaurant manager (_server_) takes orders from waiters (_notebook_), delegates to the chefs (_kernels_) that read orders from an order ticket (_session_) and ensures the food gets back to the customer.

In Colab on the web, that simple _runtime_ is actually a connection from your browser, to a single kernel session. In VS Code, you have the power to connect to exactly _what_ you want.

# Experimental Features

Okay being on the bleeding edge and using some features which may be a bit rough around the edges? Read on!

Experimental features can be enabled in settings. After toggling, you may need to reload VS Code for it to take effect.

<img width="800" alt="Image" src="https://github.com/user-attachments/assets/602a1769-c6df-4c83-b8d2-b3704bb3b3f1" />

Please search for existing issues before filing a new one, especially for experimental features.

## Server Mounting

With the experimental _Server Mounting_ feature enabled, once you've created a Colab server you can mount it through:

- The command palette: `[Ctrl|Cmd]+Shift+P > Colab: Mount Server To Workspace...`.
- The notebook toolbar (_Colab_ button in notebooks) > _Mount Server To Workspace_.

With the server mounted, you can view, create, edit, and delete files right in VS Code. Currently, file modifications outside of VS Code aren't picked up but can be by hitting the refresh icon at the top of the _Workspace_ toolbar.

https://github.com/user-attachments/assets/e7824d91-6991-4cf4-b1be-67c4f231cc5f

## Colab Terminal

With the experimental _Terminal_ feature enabled, you may now open a terminal connected to your Colab runtime in 2 ways:

- Open the command palette (`[Ctrl|Cmd]+Shift+P`) and invoke the `Colab: Open Terminal` command.
- Click the _Colab_ button at the top of the notebook and select _Open Terminal_.

[Colab terminal demo.webm](https://github.com/user-attachments/assets/976722bd-a942-4e45-a8ed-002760bd1cf5)

## Resource Monitor

With the experimental _Activity Bar Resource View_ feature enabled, you may monitor your Colab server resources (RAM, Disk, GPU) in the existing _Colab_ activity bar.

<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/078b6699-aff3-4e88-9db3-62b71508e286" />

# Changing Log Verbosity

Often useful when debugging issues with the team, you can change the log verbosity by modifying the `Colab > Logging: Level` setting.

<img alt="Colab logging setting" src="https://github.com/user-attachments/assets/67a4111a-29c2-4aae-9dfc-d71ce0850de1" />
