This handout provides all the code for the `cqueue.h` file except the value
of one constant and the `test.cpp` file except the implementation of the 
add, delete and show functions. As explained in the assignment, your job is to
complete those two files and write the `cqueue.cpp` file. Finally, this
handout provides sample output.

### cqueue.h
```cpp
const int MAX = ??;  //To do: determine appropriate number

struct Passenger {
    char name[80];
};

class CQueue {
public:
    CQueue();
    bool IsEmpty(void);
    bool IsFull(void);
    void Enqueue(Passenger);
    Passenger Front(void);
    void Dequeue(void);

private:
    int front;
    int rear;
    Passenger passengers[MAX];
};
```

### test.cpp
```cpp
#include <iostream>
#include <string>
#include "cqueue.hpp"

using namespace std;

enum choice {
    BOOKED,
    WAITING
};

const int LINES = 2;

int showMenu();

void addPassenger(CQueue*);

void deletePassenger(CQueue*);

void showPassengers(CQueue*);

int main() {
    CQueue qPassengers[LINES];
    int x;

    do {
        x = showMenu();

        switch (x) {
            case 1:
                addPassenger(qPassengers);
                break;
            case 2:
                deletePassenger(qPassengers);
                break;
            case 3:
                showPassengers(qPassengers);
                break;
        }
    } while (x != 4);

    return 0;
}

int showMenu() {
    int select;

    cout << "Menu\n";
    cout << "========\n";
    cout << "1. Add Passenger\n";
    cout << "2. Delete Passenger\n";
    cout << "3. Show Passengers\n";
    cout << "4. Exit\n";
    cout << "Enter choice: ";
    cin >> select;

    return select;
}

 // To do: implement addPassenger, deletePassenger and showPassengers
```

### Sample Output
```
 Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 3
No passengers
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 2
No passengers to delete
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 1
Enter name: Jeff
Booking Jeff on flight
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 3
Booked Passengers
=================
Jeff
No passengers on waiting list
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 1
Enter name: Mikhail
Booking Mikhail on flight
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 1
Enter name: Ivan
Booking Ivan on flight
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 3
Booked Passengers
=================
Jeff
Mikhail
Ivan
No passengers on waiting list
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 1
Enter name: Waiter
Sorry. Plane fully booked. Adding Waiter to waiting list
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 3
Booked Passengers
=================
Jeff
Mikhail
Ivan
Waiting list
=================
Waiter
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 2
Removing Jeff from booked passengers
Adding Waiter from waiting list
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 3
Booked Passengers
=================
Mikhail
Ivan
Waiter
No passengers on waiting list
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 1
Enter name: Fred
Sorry. Plane fully booked. Adding Fred to waiting list
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 1
Enter name: Dead
Sorry. Plane fully booked. Adding Dead to waiting list
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 1
Enter name: Foodita
Sorry. Plane fully booked. Adding Foodita to waiting list
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 3
Booked Passengers
=================
Mikhail
Ivan
Waiter
Waiting list
=================
Fred
Dead
Foodita
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice: 1
Sorry. Plane and waiting list fully booked. Try later
```

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit

Enter choice: 4
Press any key to continue
```