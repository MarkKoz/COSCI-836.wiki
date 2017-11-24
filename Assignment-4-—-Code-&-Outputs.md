This handout provides:
1. All the code for the `personlist.h` file except for any private member
functions you decide to add.
2. The `test.cpp` file.
3. Sample output.

As explained in the assignment, your job is to complete the `personlist.h` file
with any private member functions you decide to add and to write the
`personlist.cpp` file.

### personlist.h
```cpp
#ifndef PERSON_H
#define PERSON_H

struct PersonRec;

class PersonList {
public:
    PersonList();
    ~PersonList();
    void ViewList();
    void AddToList ();

private:
    PersonRec* head;

    /*
     * Insert here other private member functions as you see the need for them.
     * However, you cannot add any additional member variables or public
     * member functions than the four listed above.
     */
};

#endif
```

### test.cpp
```cpp
#include <iostream>

#include "personlist.h"

using namespace std;

int displayMenu (void);
void processChoice(int, PersonList&);

int main () {
    int num;
    PersonList myList;

    do {
        num = displayMenu();

        if (num != 3) {
            processChoice(num, myList);
        }
    } while (num != 3);

    return 0;
}

int displayMenu (void) {
    int choice;

    cout << "\nMenu\n";
    cout << "==============================\n\n";
    cout << "1. Add student to waiting list\n";
    cout << "2. View waiting list\n";
    cout << "3. Exit program\n\n";
    cout << "Please enter choice: ";

    cin >> choice;
    cin.ignore();

    return choice;
}

void processChoice(int choice, PersonList& p) {
    switch (choice) {
        case 1:
            p.AddToList();
            break;
        case 2:
            p.ViewList();
            break;
    }
}
```

### Sample Output
```
Menu
==============================

1. Add student to waiting list
2. View waiting list
3. Exit program

Please enter choice: 2

List is empty
```

```
Menu
==============================

1. Add student to waiting list
2. View waiting list
3. Exit program

Please enter choice: 1
Enter the person's name: Terry Two
Enter the person's contribution: 2
```

```
Menu
==============================

1. Add student to waiting list
2. View waiting list
3. Exit program

Please enter choice: 2

# Name Contribution
=======================================

1 Terry Two $2
```

```
Menu
==============================

1. Add student to waiting list
2. View waiting list
3. Exit program

Please enter choice: 1
Enter the person's name: Oswald One
Enter the person's contribution: 1
```

```
Menu
==============================

1. Add student to waiting list
2. View waiting list
3. Exit program

Please enter choice: 2

# Name Contribution
=======================================

1 Terry Two $2
2 Oswald One $1
```

```
Menu
==============================

1. Add student to waiting list
2. View waiting list
3. Exit program

Please enter choice: 1
Enter the person's name: Fred Four
Enter the person's contribution: 4
```

```
Menu
==============================

1. Add student to waiting list
2. View waiting list
3. Exit program

Please enter choice: 2

# Name Contribution
=======================================

1 Fred Four $4
2 Terry Two $2
3 Oswald One $1
```

```
Menu
==============================

1. Add student to waiting list
2. View waiting list
3. Exit program

Please enter choice: 1
Enter the person's name: Too Late
Enter the person's contribution: 2
```

```
Menu
==============================

1. Add student to waiting list
2. View waiting list
3. Exit program

Please enter choice: 2

# Name Contribution
=======================================

1 Fred Four $4
2 Terry Two $2
3 Too Late $2
4 Oswald One $1
```

```
Menu
==============================

1. Add student to waiting list
2. View waiting list
3. Exit program

Please enter choice: 3
Press any key to continue