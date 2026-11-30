# AGENTS.md — SQL Proxy

> **This file is the authoritative contract for this repository.**

# Project goals

## The SQL-proxy application comes with two (2) main functions
 1. Log incoming SQL commands from an MS SQLclient  in a log window as well as logging the servers response in the same window.
 2. Pass the incloming request on to a database server, translating each request to the target SQL database server  as well as passing each response back to the client, translating as required.

## Architecture
The application shall be modular and vertically comprices four main components
1. MS SQL server client interface,  including credential and encryption functionality that mimics that of an MSSQL Server 2018 or newer
2. Log handling
3. Tranlation module
4. Endpoint or target server clien

In addition, horisontally, there shall be an MS-SQL server module and an SQLite module that shall be pluggable using a common interface to the client and target sides of the application. Those SQL modules shall be easy to put in a separate library at a later stage. There will be  one GU and one CLI layer.

Each vertical modules, incliding it's UIs shall be self contained and exportable as reusable components. Each module has its own namespace

## Technology stack
Application type: Desktop
Programming language: C++, std 23
Make system: GNU Make with automatic dependency management, debug and release targets asnd support for bear language server integration
GUI: GTK 4.x
Target platform: Linux X86_64

## Unit tests
Each module and it's submodules shall have unit test
## Integration tests
Shall create a QEMU VM that runs the databases

## Project structure
We have the following sub directories
C++: The source directory tree, where directory structure follows the namespace structure
Docs: all documentation where implementation documentation structure follows the source code namespace structure
Tests: Tree structure with everything related to the tests, including documentation. Shall use the same structure as the main project.

# Main Documentation
Shall describe how to use the application, the functionalities, and architecture. Naturally, the documentation need to cover  unit and integration tests as well as the test setups. You must use mermaid diagrams to aid the reades understanding of all aspects of the application.

The main documentation serves the purposes of an implementation requiremts document, verification requirements document

# Project phases
1. Planning phase includes creating the main documentation as well as creating the rest of the phase plan
2. User's plan acceptance that includes question, answers and improvements
3. Create Virtual machine requirements document
4. User's plan acceptance that includes question, answers and improvements
5. To be completed during phase 1.

# Progress
Docuement the progress here
