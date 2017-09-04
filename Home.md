# Assignment 1
### Introduction
    Abandon all hope, ye who enter here.

History tells us these words were
inscribed above the entrance to the Data Structures class at ancient Val E
Community College, where an evil computer science instructor named Genghis Khent
delighted in tormenting his Data Structures students with apparently unsolvable
questions on data structures.

Genghis Khent's social life was typical for a computer programmer; non-existent.
He wanted a date. Since a C++ class can represent anything in the real world, he
ordered one of his favorite sources of free C++ programming labor, his CSIT 836
students, to write a class to represent a date. Unfortunately for Genghis Khent
and his social life, his students misunderstood, and wrote a class that
represented a calendar date.

Unfortunately for you, history has repeated itself. A descendant of Genghis
Khent teaches at Valley College in the CSIT program.  You do not know the
identity of this descendant because the descendant has cleverly changed his last
name just enough to hide his ancestry, but soon (like now) you will have to
write the same program.

### Date Class Member Variables
The following table identifies and describes the purpose of each `Date` class
member variable:

| Name    | Data Type | Description                                                   |
|---------|-----------|---------------------------------------------------------------|
| `month` | `int`     | Number corresponding to month of year (e.g., `1`-`12`).       |
| `day`   | `int`     | Number corresponding to day of month (e.g, `1` to `28`-`31`). |
| `year`  | `int`     | Number corresponding to year.                                 |

All of these class member variables are `private`. You cannot add to or
otherwise change these class member variables.

### Date Class Member Functions
The following table identifies and describes the purpose of each `Date` class
member function:

| Name        | Return Value | Parameters | Purpose                                                                                                                                               |
|-------------|--------------|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `setDate`   | `void`       | 3 `int`s   | Assigns the value of each parameter to the `month`, `date`, and `year` member variables respectively unless the date is not valid (see next section). |
| `printDate` | `void`       |            | Outputs the date in the format _month/day/year_, such as `9/2/2008`.                                                                                  |

### Driver File
The code for the driver file is given below except of the last two statements.
You need to call `setDate` and `printDate`, but you are not told exactly how.
You can't change the code for the driver file except for properly calling
`setDate` and `printDate` in the last two statements.

```cpp
#include <iostream>

#include "date.h"

using namespace std;

int main() {
    Date d1;
    int m, d, y;

    cout << "Enter month, day and year separated by spaces: ";
    cin >> m >> d >> y;

    // call setDate
    // call printDate

    return 0;
}
```

### What the Program Does
The user is prompted to enter a month, day and year. If the date is valid, then
the `setDate` member function assigns the month, day and year inputs to the
`Date` instance. If the date is not valid, then the values `9`, `2` and `2008`
are assigned respectively to the `month`, `day` and `year` member variables of
the `Date` instance. The printDate function then outputs the `Date` instance in
the format _month/day/year_.

A date is valid if:
* The month is between `1` and `12`.
* The day is between `1` and `31`. Yes, I know, for some months the maximum
number of days may be less than `31` (between `28` and `30`), but at LAVC, our
philosophy is "close enough for government work."
* The year is between `1900` and `2008`.

### Sample Runs
#### Sample #1 - Valid Date
```
Enter month, day and year separated by spaces: 9 17 1921
9/17/1921
```

#### Sample #2 - Invalid Date (Default date printed)
```
Enter month, day and year separated by spaces: 13 1 2000
9/2/2008
```

### Multiple Files
Use multiple files, separating the class declaration, class implementation and
driver into separate files, as in Module #2. Thus, your project will have three
files, `date.h` (the declaration file for the `Date` class), `date.cpp` (the
implementation file for the Date class) and `test.cpp` (the _driver_ file which
tests the class). All class members (variables and functions) must be `private`
unless they need to be `public`.

### What You Turn In
Turn in to CANVAS a `ZIP` file of `date.h`, `date.cpp`, and `test.cpp`. I do
**not** need or want the other files that Visual C++ generates—just the code
you wrote—as I can just include your files in a project I create. You also
may include in your zip file a `pleaformercy.txt` file with any comments or
message you want to give to me.

### Need Help?
You bet you do! You're a student of Genghis Khent—err, Jeff Kent. Forget you
heard that.

You'll find under _Modules_ on the class' CANVAS website
[Introduction to Classes](http://localhost:63342/Assignment_1/handouts/classes.html)
and [Creating a Multi-File Project](http://localhost:63342/Assignment_1/handouts/multifile.html).
They should help you a lot. Please also review the sections of CSIT 839 textbook
referenced in those modules and Chapter 2 of the textbook.

You also can post questions (or help others who post questions) in the
discussion forum on this class' CANVAS website. Remember, you can post a few
lines of code to provide context to your question, but please don't post all
your code.
