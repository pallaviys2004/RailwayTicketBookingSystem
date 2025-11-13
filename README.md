==========================================
          RAILWAY TICKET BOOKING SYSTEM
==========================================

PROJECT OVERVIEW:
-----------------
The Railway Ticket Booking System is a simple C-based console application designed to manage train ticket reservations. 
It allows users to add passenger details, book tickets, view booking details, and generate bills using basic data structures 
and file handling concepts. This project helps beginners understand linked lists, structures, and menu-driven programs.

------------------------------------------
FEATURES:
------------------------------------------
1. Add passenger details (Name, Gender, Age)
2. Book tickets easily through the console
3. Display all booked passengers
4. Cancel ticket functionality
5. Calculate total bill for passengers
6. Save and load data using files for future use

------------------------------------------
TECHNOLOGY USED:
------------------------------------------
- Programming Language: C
- Compiler: GCC / Turbo C / Code::Blocks
- Concept Used: Structures, Linked List, File Handling

------------------------------------------
HOW TO RUN:
------------------------------------------
1. Open Notepad and paste the source code files (main.c, booking.c, etc.)
2. Save your files inside a folder in D drive
   Example: D:\RailwayTicketBookingSystem\
3. Open Command Prompt (cmd)
4. Navigate to your folder using:
      cd D:\RailwayTicketBookingSystem
5. Compile the program using:
      gcc main.c -o RailwayTicketBookingSystem
6. Run the program:
      RailwayTicketBookingSystem

------------------------------------------
SAMPLE OUTPUT:
------------------------------------------
WELCOME TO RAILWAY TICKET BOOKING SYSTEM
1. Book Ticket
2. Cancel Ticket
3. Show Booked Passengers
4. Exit

Enter your choice: 1
Enter Name: Pallavi Y S
Enter Gender (M/F): F
Enter Age: 22
Ticket booked successfully!

------------------------------------------
STRUCTURE USED:
------------------------------------------
typedef struct mynode {
    char name[40];
    char gen[6];
    int age;
    struct mynode* link;
} Node;

------------------------------------------
FUTURE ENHANCEMENTS:
------------------------------------------
- Add train details and seat numbers
- Include fare calculation by class (AC/Non-AC)
- Add date and time of journey
- Generate unique PNR numbers for tickets
- Create an admin login system

------------------------------------------
AUTHOR DETAILS:
------------------------------------------
Project Name  : Railway Ticket Booking System
Created By    : Pallavi Y S
Language Used : C
Location      : D Drive (Windows)
Date          : November 2025

------------------------------------------
END OF FILE
------------------------------------------
