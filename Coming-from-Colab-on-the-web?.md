# Overview

Are you coming from using Colab on the web? This page outlines some of the differences and parallels between the Colab website and using Colab in VS Code.

# Runtimes, servers, kernels and sessions

When you go to https://colab.research.google.com/, you write some code, click ▶ and it auto-magically works! For a majority of Colab users, that simplicity is exactly what they want and love. This _auto-magical_ executor of code is referred to as a _Runtime_ in Colab on the web. In order to best understand how Colab's exposed in VS Code, the following terms are defined:

- A _Jupyter Server_: this core backend application that orchestrates the entire notebook experience. The intermediary between the notebook frontend (e.g. the Colab website or the VS Code notebook) and the computation engine (kernels).
- A _Kernel_: the computation engine that executes notebook code. When you click ▶ on a cell, that code is sent to a kernel which returns the output back to the server to be displayed in the notebook. Kernels are language specific (e.g. Python, Julia or R).
- A _Session_: links a specific notebook to a specific kernel instance.

**Analogy**: A restaurant manager (_server_) takes orders from waiters (_notebook_), delegates to the chefs (_kernels_) that read orders from an order ticket (_session_) and ensures the food gets back to the customer.

In Colab on the web, that simple _runtime_ is actually a connection from your browser, to a single kernel session. In VS Code, you have the power to connect to exactly _what_ you want. That could mean:

- TODO

