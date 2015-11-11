# @ServiceMethod Annotation
ServiceMethod marks the annotated method could be invoked by metaworks framework and will enables the method can be invoked by web UI interface.

## Options

* **callByContent** is option whether the method call sends all the object contents from the client (browser) to the server. default is false for performance.
* **target** is where the return value goes. 
* **needToConfirm** marks whether user need to confirm to commit this method by dialog Yes Or No.
* **keyBinding** you can give some shortcut key mapping for this method. e.g. keyBinding="Enter"
* **mouseBinding** 
