![](https://sackerud.visualstudio.com/_apis/public/build/definitions/575e1658-666f-41b6-8054-c1a6aa17542b/1/badge)

This is an attempt to create a decent implementation of the [tail command in *nix](http://www.gnu.org/software/coreutils/manual/html_node/tail-invocation.html) in Windows. [Tail for Win32](http://tailforwin32.sourceforge.net/) is a very handy application for tailing files in Windows but it lacks search capabilities and tailing other stuff than local files.

The aim of this project is to enable tailing files at the local file system, files on an FTP server, tables in a database, files in DropBox, etc. And of course, the tailed content should be be searchable!

Feel free to contribute. We already have a console application that works but we really need a proper UI in UWP (or any other UI:s such as a web client pimped with [SignalR](http://signalr.net/)).
