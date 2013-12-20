## Code formatting

We use auto formatting of Eclipse's save actions as this is the most comfortable way to avoid any merge conflicts due to formatting.

The formatting settings are not final yet but here is what I suggest to change - using the default additional actions as basis:

* Organize imports: Yes
* Additional actions: Yes

#### Additional actions
* Code Style
  * Control statements
     * Use blocks in if/while/for/do statements: Always
     * convert for loops to enhanced: Yes
  * Expressions
     * Use parentheses in expressions: Always
  * Variable declarations
     * Use modifier 'final' where possible: No
* Member Accesses
  * Non static accesses: both Always
* Unnecessary Code
  * Unused Code
     * Removed unused imports: Yes

## naming

Names/identifies/files are written in lowerCamelCase. This means the first letter is lowercase, and every letter that starts a new word is upper case. There are no spaces or hypens seperating words. For exmample: "Requirements Band" become `requirementBand`. All the following names are wrong: `RequirementsBand`, `requirementsband`, `requirements band`, `requirements_band`, `requirement-bands`.

Abbreviations are treated normal words. Meaning `myHtmlParser` is right, wrong would be: `myHTMLParser`.

## Class names, Interfaces and Inheritance
Classes always start with a capital letter. Subclasses always take the name of their superclass as suffix. Eg:
* Baseclass: `class Band {};`
* Subclass: `class MetalBand extending Band {};`
* Subclass: `class HeavyMetalBand extending MetalBand {};`
* Interfaces: Usually end on `able`

## newline at eof

Every file that contains text (`.txt`, `.md`, XML, ...) should end with a newline at the end of file.

This is neccessary in order to proberly use files from the console.

This is how a file with newline at eof is displayed:

    $ cat helloWorld.txt
    Hello, World!
    $ exit

This is how a file without newline at eof is displayed:

    $ cat helloWorld.txt
    Hello, World!$ exit

Most Linux commands / file editors automatically add newlines at end of files. The online git wiki editor however does not.