# SJSU-Dev2 Updates Nov 20th 2018

Hello everyone,

Sorry that this slack workspace has been quite quiet for these past few weeks.
I want to give monthly updates with the progress of SJSU-Dev2. 

Help Wanted
============
I need people to help document the code as well as add coding examples for newbies in CmpE30. If you are interested in this, please reply to the thread I started in the documentation channel.

UPDATES
=======

Moved all drivers implementations to header-only
--------------------------------------------
In an effort to keep the number of files down, whilst still seperating them out into meaniful modules and keeping the implementation close to the APIs, all .cc file implementations, except for some exceptions have been moved to their header files.

Prefered method to halt the CPU
---------------------------------
Rather than using a `while(true) { continue; }` use `Halt()` which can be found in `L2/macros.hpp`. Halt has the attribute `always_inline` which causes the compiler to convert this call to a single 16-bit arm THUMB instruction, to loop in place.

Object Oriented Task Scheduler + Tasks has been added
-------------------------------------------------------
The preferred method of creating tasks for FreeRTOS for internal libraries will be to use a Task object. The task objects utilize static memory and does not need to allocate memory on heap, keeping the heap available to our developers. The size of the memory used up is also known at compile time.

Task objects must have static storage: declared static as apart of a class, function or is declared global. Cannot be declared on the stack.

Continous Integration System: Added auto generated documentation
------------------------------------------------------------------=
Now, everytime we update master, the code and its comments will be evaluated and documentation with a clean bootstrap UI will be generated. 

See it here: https://kammce.github.io/SJSU-Dev2/documentation/api/html/

Still missing cover page for the documentation. Yet ot be linked to the README.md 

Hardware Abstration Layer: Buzzer Added
-----------------------------------------
The buzzer driver and its unit tests have been added to the project.
Example project in review Pull Request: https://github.com/kammce/SJSU-Dev2/pull/247

Hardware Abstration Layer: APDS9960 gesture sensor Added
----------------------------------------------------------
The gesture sensor code added to project.
Example project in review Pull Request: https://github.com/kammce/SJSU-Dev2/pull/252

Application Layer: Command Line Added
--------------------------------------
A commandline library for creating commands and adding to the commandline using the 3P microrl library has been added. Adding commands is super easy.

```
int HelloWorldFunction(int argc, const char * const argv[])
{
  printf("Hello World\n");
  return 0;
}
Command hello_world_command("hello", "I say Hello World!", HelloWorldFunction);

// I only want to hold a list of 16 commands
CommandList<16> command_list; 
// Pass command_list to command line
CommandLine<command_list> command_line;

// ... somewhere in main 
// Add a command to command line
command_line.AddCommand(&hello_world_command); 
```

Third Party library Additions
------------------------------
Added the Embedded Template Library (ETL) which has versions of the standard library objects that are optimized for embedded systems, for example, a `etl::vector<int, kMaxSize>` with a max size limit and is not dynamically created. 

Always It is prefered to use the `etl` library when ever possible. Rather than creating an C style array and doing error checking, us a `etl::vector` since it will do the error checking for you.