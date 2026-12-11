# Development Guide

This is a Python GTK3 music player which uses the Python GTK+ 3 bindings. Music is
streamed from a remote Eutrpe server via HTTP.

## Source Files

The program's source files are in the `src/` directory.

## UI Files

Glade is used for creating GTK widgets. They are stored as `.ui` files in the `src/ui/`
directory.

## GTK Widgets

Every GTK widget consiste of two files - one `.ui` file and a corresponding `.py` file.
The widget Python files are stored in the `src/widgets/` directory.

The UI XML is loaded via the GTK's `Gtk.Template` mechanism inside of the widget's `.py`
file.

## Debug Logging

One would want to set the environment variable `G_MESSAGES_DEBUG=euterpe-gtk` to get
the debug messages from the program. They do help during development a lot!
