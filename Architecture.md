# Overview

The SecureDrop Client is a GUI-based application for interacting with SecureDrop sources and their submissions on Qubes. It runs in a non-networked AppVM and launches other AppVMs as needed in order to view, process, manipulate, and export files from sources. 


# Inter-VM communication

It uses the securedrop-sdk, which is an API client written in Python for the SecureDrop journalist API. securedrop-sdk can be used to send HTTP requests/responses directly, or by proxying those requests through a networked AppVM. 
 
```
sd-svs AppVM <- RPC (via qrexec) -> securedrop-proxy in sd-proxy AppVM
```

# Code Structure

#### Entry point
  * `app.py`: configures and starts the SecureDrop Client application

#### Models
  * `db.py`: contains our database models

#### View
  * `main.py`: contains the `QMainWindow` class, which sets up the main application layout and connects other application widgets to the Controller
  * `widgets.py`: contains all application widgets except for `QMainWindow`

#### Controller
  * `logic.py`: contains the `Controller` class, which syncs the client with the server, creates and enqueues jobs on behalf of the user, and sends Qt signals to the GUI

#### Database and file storage
  * `storage.py`: contains functions that perform operations on the local database and filesystem

#### Queue
  * `queue.py`: contains the `RunnableQueue` class, a wrapper around Python's priority queue, and the `ApiJobQueue` class, a queue manager that manages two `RunnableQueue`s on separate threads: one for downloading file submissions and one for everything else

#### Jobs
  * `base.py`: contains job interfaces that provide exception handling and a way to signal back to the controller whether or not a job was successful


# Synchronizing state with the SecureDrop server

There is consistent ordering, set by the arrival of messages on the SecureDrop server, and clients synchronize to this.


# Notes and other docs

* [API Queue (DRAFT)](https://docs.google.com/document/d/1oiJdP5uvDEBrR6KyxTfR04NG0M0gW-GPoeKF9hJD4nA/edit)