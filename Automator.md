# Working with OSX Automator

Based on: https://stackoverflow.com/a/36726405

1. Open Automator and choose Service as the type
1. Add a "Run Shell Script" action by dragging it to the right pane 
1. Add script:

    `open "https://csirtg.io/search?q=$(ruby -rcgi -e 'print CGI.escape $<.read.chomp')"`

1. Save the service as "CSIRTG Search"
1. Activate the service in System Preferences and optionally assign a keyboard shortcut. Once activated, "CSIRTG Search" will appear in the context menu