Genghis Khent was an environmentalist... sort of. He liked tree ... binary
search trees, that is. Lacking imagination (or a life), he decided that
Assignment #5 would concern the same bribe program as
[Assignment #4](Assignment-4), but with one difference: Assignment #5 would use
a binary search tree.

The application will look the same to the user as the application you created
for [Assignment #4](Assignment-4), and have the same sample output, with one
exception. In [Assignment #4](Assignment-4), if if the user entered a bribe
amount that someone already in the list paid, then you "broke the tie" by
"first come, first served." However, binary search trees cannot contain
duplicate values. Therefore, in this assignment, if the user enters a bribe
amount that someone already in the list paid, then you will not add a new person
to the list. Instead, you just will advise the user that this bribe amount has
already been paid, after which the application continues by displaying the menu
to add, view or exit.

You will be creating a multi-file project with the following three files:

| File Name  | Purpose                                    |
|------------|--------------------------------------------|
| `tree.h`   | Header file for the `CTree` class.         |
| `tree.cpp` | Implementation file for the `CTree` class. |
| `test.cpp` | Driver file.                               |

As with [Assignment #4](Assignment-4), once again you are the beneficiary of
Genghis Khent's mercy; you have been given all the code except for the
implementation of the `CTree` class. The code for the driver file is given
below. The accompanying [Module](Module-6-—-Binary-Search-Tree) gives you all
the member variables and functions of the `CTree` class and the member variables
and constructor of the `PersonRec` structure, so writing the `tree.h` file
should be a no-brainer. Your task is to implement, in `tree.cpp`, the `CTree`
member functions. There also is a PowerPoint presentation on recursion that you
can
[download](https://www.genghiskhent.com/jak/836/downloads/Recursion%20Presentation.zip).

**NOTE**: As with [Assignment #4](Assignment-4), you do **not** need to do any
error checking to determine if the user typed in a legal menu choice (1, 2, or
3), a name, or a positive whole number for a bribe.

Same rules as before for turning in your assignment, late assignments, doing
your own work, etc.

### Code for test.cpp
```cpp
#include <cstdlib>
#include <iostream>

#include "tree.h"

using namespace std;

int displayMenu();

void processChoice(int, CTree&);

int main() {
    int num;
    CTree ct;

    do {
        num = displayMenu();
        if (num != 3) {
            processChoice(num, ct);
        }
    } while (num != 3);

    return 0;
}

int displayMenu() {
    int choice;

    cout << "\nMenu\n";
    cout << "==============================\n\n";
    cout << "1. Add student to waiting list\n";
    cout << "2. View waiting list\n";
    cout << "3. Exit program\n\n";
    cout << "Please enter choice: ";
    cin >> choice;

    return choice;
}

void processChoice(int choice, CTree& myTree) {
    switch (choice) {
        case 1:
            myTree.Add();
            break;
        case 2:
            myTree.View();
            break;
    }
}
```
