## Every day

- [ ] Do 10 min touch typing drill
- [ ] Do my tasks
- [ ] Learn new Vim trick
- [ ] Fill my Hrono
- [ ] Do regular breaks

## When task is done

- [ ] Ensure all unit tests pass
- [ ] Check the code with `pyflakes` (`,ch` in Vim for single file)
- [ ] Check if the code follows the style guides (see style guides below)
- [ ] Check the code quality (see the checklist below)
- [ ] Commit with meaningful commit message
- [ ] Push

##### Style guides

- http://pep8.org/
- http://docs.python-guide.org/en/latest/writing/style/
- http://python.net/~goodger/projects/pycon/2007/idiomatic/handout.html

## Code quality

### Class quality

#### Abstraction

- [ ] Does the class have a central purpose?
- [ ] Is the class well named, and does its name describe its central purpose?
- [ ] Does the class's interface present a consistent abstraction?
- [ ] Does the class's interface make obvious how you should use the class?
- [ ] Is the class's interface abstract enough that you don't have to think about how its services are implemented? Can you treat the class as a black box?
- [ ] Are the class's services complete enough that other classes don't have to meddle with its internal data?
- [ ] Has unrelated information been moved out of the class?
- [ ] Have you thought about subdividing the class into component classes, and have you subdivided it as much as you can?

#### Encapsulation

- [ ] Does the class avoid making assumptions about its users, including its derived classes?
- [ ] Is the class independent of other classes? Is it loosely coupled?

#### Inheritance

- [ ] Is inheritance used only to model "is a" relationships—that is, do derived classes adhere to the Liskov Substitution Principle?
- [ ] Does the class documentation describe the inheritance strategy?
- [ ] Do derived classes avoid "overriding" non-overridable routines?
- [ ] Are common interfaces, data, and behavior as high as possible in the inheritance tree?
- [ ] Are inheritance trees fairly shallow?

#### Other Implementation Issues

- [ ] Does the class contain about seven data members or fewer?
- [ ] Does the class minimize direct and indirect routine calls to other classes?
- [ ] Does the class collaborate with other classes only to the extent absolutely necessary?
- [ ] Is all member data initialized in the constructor?

### High-Quality Routines

#### Big-Picture Issues

- [ ] Is the reason for creating the routine sufficient?
- [ ] Have all parts of the routine that would benefit from being put into routines of their own been put into routines of their own?
- [ ] Is the routine's name a strong, clear verb-plus-object name for a procedure or a description of the return value for a function?
- [ ] Does the routine's name describe everything the routine does?
- [ ] Have you established naming conventions for common operations?
- [ ] Does the routine have strong, functional cohesion—doing one and only one thing and doing it well?
- [ ] Do the routines have loose coupling - are the routine's connections to other routines small, intimate, visible, and flexible?
- [ ] Is the length of the routine determined naturally by its function and logic, rather than by an artificial coding standard?

#### Parameter-Passing Issues

- [ ] Does the routine's parameter list, taken as a whole, present a consistent interface abstraction?
- [ ] Are the routine's parameters in a sensible order, including matching the order of parameters in similar routines?
- [ ] Are interface assumptions documented?
- [ ] Does the routine have seven or fewer parameters?
- [ ] Is each input parameter used?
- [ ] Is each output parameter used?
- [ ] Does the routine avoid using input parameters as working variables?
- [ ] If the routine is a function, does it return a valid value under all possible circumstances?

### General Considerations In Using Data

#### Initializing Variables

- [ ] Does each routine check input parameters for validity?
- [ ] Does the code declare variables close to where they're first used?
- [ ] Are counters and accumulators initialized properly and, if necessary, reinitialized each time they are used?
- [ ] Are variables reinitialized properly in code that's executed repeatedly?

#### Other General Issues in Using Data

- [ ] Do all variables have the smallest scope possible?
- [ ] Are references to variables as close together as possible, both from each reference to a variable to the next reference and in total live time?
- [ ] Are all the declared variables being used?
- [ ] Does each variable have one and only one purpose?
- [ ] Is each variable's meaning explicit, with no hidden meanings?

### Naming Variables

#### General Naming Considerations

- [ ] Does the name fully and accurately describe what the variable represents?
- [ ] Does the name refer to the real-world problem rather than to the programming-language solution?
- [ ] Is the name long enough that you don't have to puzzle it out?
- [ ] Are computed-value qualifiers, if any, at the end of the name?
- [ ] Does the name use Count or Index instead of Num?

#### Naming Specific Kinds of Data

- [ ] Are loop index names meaningful (something other than i, j, or k if the loop is more than one or two lines long or is nested)?
- [ ] Have all "temporary" variables been renamed to something more meaningful?
- [ ] Are boolean variables named so that their meanings when they're true are clear?
- [ ] Are named constants named for the abstract entities they represent rather than the numbers they refer to?

#### Short Names

- [ ] Does the code use long names (unless it's necessary to use short ones)?
- [ ] Does the code avoid abbreviations that save only one character?
- [ ] Are the names pronounceable?
- [ ] Are names that could be misread or mispronounced avoided?

#### Common Naming Problems: Have You Avoided...

- [ ] ...names that are misleading?
- [ ] ...names with similar meanings?
- [ ] ...names that are different by only one or two characters?
- [ ] ...names that sound similar?
- [ ] ...names that use numerals?
- [ ] ...names intentionally misspelled to make them shorter?
- [ ] ...names that are commonly misspelled in English?
- [ ] ...names that conflict with standard library routine names or with predefined variable names?
- [ ] ...totally arbitrary names?
- [ ] ...hard-to-read characters?

### Fundamental Data

#### Numbers in General

- [ ] Does the code avoid magic numbers?
- [ ] Does the code anticipate divide-by-zero errors?
- [ ] If variables with two different types are used in the same expression, will the expression be evaluated as you intend it to be?
- [ ] Does the code avoid mixed-type comparisons?

#### Integers

- [ ] Do expressions that use integer division work the way they're meant to?

#### Floating-Point Numbers

- [ ] Does the code avoid additions and subtractions on numbers with greatly different magnitudes?
- [ ] Does the code systematically prevent rounding errors?
- [ ] Does the code avoid comparing floating-point numbers for equality?

#### Characters and Strings

- [ ] Does the code avoid magic characters and strings?

#### Boolean Variables

- [ ] Does the program use additional boolean variables to document conditional tests?
- [ ] Does the program use additional boolean variables to simplify conditional tests?

#### Named Constants

- [ ] Does the program use named constants for data declarations and loop limits rather than magic numbers?
- [ ] Have named constants been used consistently—not used as named constants in some places and as literals in others?

#### Arrays

- [ ] Are all array indexes within the bounds of the array?
- [ ] Are array references free of off-by-one errors?
- [ ] Are all subscripts on multidimensional arrays in the correct order?
- [ ] In nested loops, is the correct variable used as the array subscript, avoiding loop-index cross-talk?

### Organizing Straight-Line Code

- [ ] Does the code make dependencies among statements obvious?
- [ ] Do the names of routines make dependencies obvious?
- [ ] Do parameters to routines make dependencies obvious?
- [ ] Do comments describe any dependencies that would otherwise be unclear?
- [ ] Have housekeeping variables been used to check for sequential dependencies in critical sections of code?
- [ ] Does the code read from top to bottom?
- [ ] Are related statements grouped together?
- [ ] Have relatively independent groups of statements been moved into their own routines?

### Using Conditionals

#### if-then Statements

 - [ ] Is the nominal path through the code clear?
 - [ ] Do if-then tests branch correctly on equality?
 - [ ] Is the else clause present and documented?
 - [ ] Is the else clause correct?
 - [ ] Are the if and else clauses used correctly—not reversed?
 - [ ] Does the normal case follow the if rather than the else?  if-then-else-if Chains
 - [ ] Are complicated tests encapsulated in boolean function calls?
 - [ ] Are the most common cases tested first?
 - [ ] Are all cases covered?
 - [ ] Is the if-then-else-if chain the best implementation—better than a case statement?

### Loops

#### Entering the Loop

- [ ] Is the loop entered from the top?
- [ ] Is initialization code directly before the loop?
- [ ] If the loop is an infinite loop or an event loop, is it constructed cleanly rather than using a kludge such as for i = 1 to 9999?

#### Inside the Loop

- [ ] Does the loop body have something in it? Is it nonempty?
- [ ] Are housekeeping chores grouped, at either the beginning or the end of the loop?
- [ ] Does the loop perform one and only one function, as a well-defined routine does?
- [ ] Is the loop short enough to view all at once?
- [ ] Is the loop nested to three levels or less?
- [ ] Have long loop contents been moved into their own routine?
- [ ] If the loop is long, is it especially clear?

#### Loop Indexes

- [ ] If the loop is a for loop, does the code inside it avoid monkeying with the loop index?
- [ ] Is a variable used to save important loop-index values rather than using the loop index outside the loop?
- [ ] Is the loop index an ordinal type or an enumerated type—not floating-point?
- [ ] Does the loop index have a meaningful name?
- [ ] Does the loop avoid index cross-talk?

#### Exiting the Loop

- [ ] Does the loop end under all possible conditions?
- [ ] Does the loop use safety counters—if you've instituted a safety-counter standard?
- [ ] Is the loop's termination condition obvious?
- [ ] If break or continue are used, are they correct?

### Layout

#### General

- [ ] Is formatting done primarily to illuminate the logical structure of the code?
- [ ] Can the formatting scheme be used consistently?
- [ ] Does the formatting scheme result in code that's easy to maintain?
- [ ] Does the formatting scheme improve code readability?

#### Control Structures

- [ ] Are sequential blocks separated from each other with blank lines?
- [ ] Are complicated expressions formatted for readability?

#### Individual Statements

- [ ] Do incomplete statements end the line in a way that's obviously incorrect?
- [ ] Are continuation lines indented the standard indentation amount?
- [ ] Does each line contain at most one statement?
- [ ] Is each statement written without side effects?
- [ ] Is there at most one data declaration per line?

#### Routines

- [ ] Are the arguments to each routine formatted so that each argument is easy to read, modify, and comment?
- [ ] Are blank lines used to separate parts of a routine?

#### Classes, Files and Programs

- [ ] Is there a one-to-one relationship between classes and files for most classes and files?
- [ ] If a file does contain multiple classes, are all the routines in each class grouped together and is each class clearly identified?

### Good Commenting Technique

#### General

- [ ] Can someone pick up the code and immediately start to understand it?
- [ ] Do comments explain the code's intent or summarize what the code does, rather than just repeating the code?
- [ ] Has tricky code been rewritten rather than commented?
- [ ] Are comments up to date?
- [ ] Are comments clear and correct?
- [ ] Does the commenting style allow comments to be easily modified?

#### Statements and Paragraphs

- [ ] Does the code avoid endline comments?
- [ ] Do comments focus on why rather than how?
- [ ] Do comments prepare the reader for the code to follow?
- [ ] Does every comment count? Have redundant, extraneous, and self-indulgent comments been removed or improved?
- [ ] Are surprises documented?
- [ ] Have abbreviations been avoided?
- [ ] Is the distinction between major and minor comments clear?
- [ ] Is code that works around an error or undocumented feature commented?

#### Data Declarations

- [ ] Are units on data declarations commented?
- [ ] Are the ranges of values on numeric data commented?
- [ ] Are coded meanings commented?
- [ ] Are limitations on input data commented?
- [ ] Are magic numbers replaced with named constants or variables rather than just documented?

#### Control Structures

- [ ] Are the ends of long or complex control structures commented or, when possible, simplified so that they don't need comments?

#### Routines

- [ ] Is the purpose of each routine commented?
- [ ] Are other facts about each routine given in comments, when relevant, including input and output data, interface assumptions, limitations, error corrections, global effects, and sources of algorithms?

#### Files, Classes, and Programs

- [ ] Does the program have a short document, such as that described in the Book Paradigm, that gives an overall view of how the program is organized?
