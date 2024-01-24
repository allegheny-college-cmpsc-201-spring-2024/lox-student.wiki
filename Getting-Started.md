![CMPSC 201 - Course Banner](https://github.com/allegheny-college-cmpsc-201-spring-2024/lox/assets/1552764/0d19b10c-887f-4d84-b490-df79bebca386)

# `CMPSC 201`: Programming Languages 

This wiki describes the toolchain necessary to run the implementation of the Lox programming language interpreter collected for use with the Spring 2024 iteration of [Allegheny College's CMPSC 201: Programming Languages course](https://github.com/allegheny-college-cmpsc-201-spring-2024/). It is taken from Robert Nystrom's book [_Crafting Interpreters_](https://craftinginterpreters.com/contents.html).

## Dependencies

This repository contains the Java interpreter implementation of the Lox programming language, or `jlox`. To compile and run the code supplied, this repository uses:

* Java JDK/JRE
* Apache Maven
* Microsoft VSCode

Along with downloading and installing each component piecemeal, VSCode's Marketplace features plugins that accommodate both the Java runtime and Maven integration. After installing VSCode, if not already installed:

* Download the appropriate Java resources from the [VSCode "Java in Visual Studio Code" guide](https://code.visualstudio.com/docs/languages/java), namely:
  * The [Microsoft Build of OpenJDK](https://www.microsoft.com/openjdk)
* The [VSCode Extension Pack for Java](https://code.visualstudio.com/docs/java/java-build) which features the Maven build platform
* Install Apache Maven according to relevant OS instructions below

#### Note for Linux distribution users

Your lives are a bit easier. To download and install the necessary Java development kit and runtime, use the following commands (if using a Debian-derived distribution such as Ubuntu):

* `apt-get install default-jdk`
* `apt-get install default-jre`

### Installing Apache Maven

#### Windows

* Download the [latest `zip` archive of Apache Maven](https://dlcdn.apache.org/maven/maven-3/3.9.6/binaries/apache-maven-3.9.6-bin.zip)
* Create a folder in your `C:` drive partition at `C:\maven`
* Extract the contents of the `zip` file to the `C:\maven` directory

#### Mac OSX

* Use `brew` to install the latest version of Apache Maven: `brew install maven`

#### Debian-based Linux distributions

* Use `apt-get` to install the latest version of Apache Maven: `apt-get install maven`