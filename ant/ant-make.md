Util Task module
================

defined task macro for make

Basic Information
-----------------

* __file__ : ant-make.xml

-------------------------------------------------------------------------------


Macro
-----

### macro-make

call command `make`, reference to [exec task][ant-task-exec]

attribute   | default value     | description
---------   | -------------     | -----------
basedir     | `${basedir}`      |
makefile    | Makefile          |
target      |                   |
failonerror | true              |

element     | implicit  | optional  | description
-------     | --------  | --------  | -----------
custom      | true      | true      | task `exec` nest element before target

-------------------------------------------------------------------------------

See Also
--------

Bug Note
--------

[ant-task-exec]: http://ant.apache.org/manual/Tasks/exec.html