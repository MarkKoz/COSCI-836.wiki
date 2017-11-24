The evil computer science instructor, Genghis Khent, at ancient Val E College,
decided that, in view of impending budget cuts, he should supplement his income.
Therefore, he started an airline, _GenghisAir_, whose slogan was:

    Flying with us is a religious experience

(the passengers tended to pray a lot).

GenghisAir had only one plane with only 3 seats for passengers. Genghis Khent
needed a computer program to book passengers, or if the plane was fully booked,
to add customers to a waiting list (also 3 long). Genghis Khent enlisted one of
his favorite sources of free programming labor, his hapless Data Structures
students, to write this program.

According to legend, a direct descendant of Genghis Khent teaches at this
college and intends to continue in the footsteps of his ancestor. You do not
know the identity of this descendant because the descendant has cleverly changed
his last name just enough to hide his ancestry, but soon (like now) you will
have to write the same program.

### Program Description
Your program will display (see the
[sample output](Assignment-3-—-Code-&-Outputs#sample-output)) the following
menu at startup and will continue to do so, after it executes the user's choice
to add, delete or show passengers, until the user chooses exit, which of course
exits the program.

```
Menu
========
1. Add Passenger
2. Delete Passenger
3. Show Passengers
4. Exit
Enter choice:
```

The program maintains two lists, which as explained below are both queues. The
first is for booked passengers. Since the plane has only 3 seats for passengers,
only 3 passengers can be on this list. The second is the waiting list.
GenghisAir's policy is not to have more than 3 customers on the waiting list;
anyone else is told to try again later.

### Adding
You add a customer to the list of booked passengers unless that list is full
(3 booked passengers). If it is, then you add the customer to the waiting list
unless that list also is full (maximum size of waiting list is 3). If so, you
tell the customer sorry, try again later. Each passenger is added in order.

### Deleting
If there are any booked passengers, then you delete the first passenger on that
list. Next, if there are any customers on the waiting list, you add the first
customer on the waiting list to the list of booked passengers, and of course
take that customer off the waiting list.

If there are no booked passengers, then there is no one to delete (if there are
no booked passengers there can't be any customers on the waiting list).

### Showing a Passenger
See the [sample output](Assignment-3-—-Code-&-Outputs#sample-output). If there
are any booked passengers, then you list them in order. You then list in order
any customers on the waiting list unless there are none, in which case you
advise there is no one on the waiting list.

If there are no booked passengers, then there is no one to show (if there are no
booked passengers there can't be any customers on the waiting list), so you
advise there are no booked passengers.

### Queue Class
Both the booked passenger list and the waiting list are queues. Since deletions
are permitted, each queue will be implemented by a circular or ring queue. This
concept is explained in the book and in Module #4 ([Queue](Module-4-—-Queue)).

You will write the queue as a class. Module #4 ([Queue](Module-4-—-Queue))
explains the member variables and member functions, including a constructor.

### Files
The class will be written using header and implementation files.  Your program
also will include a driver file, so your multi-file project will have these
three files and no others:

| File Name    | Purpose                       |
|--------------|-------------------------------|
| `cqueue.h`   | Header file for queue         |
| `cqueue.cpp` | Implementation file for queue |
| `test.cpp`   | Driver file                   |

### Your Job
The [code/output handout](Assignment-3-—-Code-&-Outputs) provides all the code
for the `cqueue.h` file (except the value of one constant) and the `test.cpp`
file except the implementation of the add, delete and show functions. Your job
is to complete those two files and write the `cqueue.cpp` file.

### What You Turn In
Turn in to CANVAS a `ZIP` file of `cqueue.h`, `cqueue.cpp`, and `test.cpp`. I do
**not** need or want the other files that Visual C++ generates—just the code
you wrote—as I can just include your files in a project I create. You also may
include in your `ZIP` file a `pleaformercy.txt` file with any comments or 
message you want to give to me.

### Need Help?
You bet you do! You're a student of Genghis Khent—err, Jeff Kent. Forget you
heard that.

You'll find under _Modules_ on the class' CANVAS website Module #4
([Queue](Module-4-—-Queue)). Please also review Section 5.3 of the textbook.

You also can post in the discussion forum on the class' CANVAS website.
Remember, you can post a few lines of code to provide context to your question,
but please don't post all your code.