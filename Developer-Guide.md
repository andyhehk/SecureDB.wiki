## Setup
Get the latest version of BigFrame.

    $ git clone https://github.com/andyhehk/SecureDB

## Eclipse
We use a combination of vim and Idea to develop SDB. It is often handy to use IDEA when you need to cross-reference a lot to understand the code or to run the debugger. 

1. Download IDEA (IDEA IDE for Java Developers) from https://www.jetbrains.com/idea/

Then import the project to IDEA.

## Build
To build BigFrame from source, execute the the command
    
    mvn package

Add the option -DskipTests if there are tests failed. 