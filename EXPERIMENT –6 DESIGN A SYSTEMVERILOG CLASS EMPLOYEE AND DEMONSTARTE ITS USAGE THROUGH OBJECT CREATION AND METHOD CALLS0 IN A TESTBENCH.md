## REG NUM :212226370005
## NAME : SATHANA K
## EXPERIMENT –6 DESIGN A SYSTEMVERILOG CLASS EMPLOYEE AND DEMONSTARTE ITS USAGE THROUGH OBJECT CREATION AND METHOD CALLS0 IN A TESTBENCH
 ## AIM
To design a SystemVerilog class named Employee with data members and methods, and verify the usage of class through object creation, method calling, salary modification, and bonus calculation using EDA Playground.
##  TOOL USED
Xilinx Vivado (SystemVerilog Simulation)

## THEORY

SystemVerilog supports Object-Oriented Programming (OOP) through classes, enabling advanced modeling and testbench generation.
 Class in SystemVerilog
A class is a user-defined data type containing:
Data members → variables
Functions / Methods → behavior

Constructor

Executed during object creation:
function new(int id, string n, real s);

 Object Creation
Employee e1 = new(101,"Ram",50000);

 Method Calling
e1.display();
e1.update_salary(55000);
e1.calc_bonus();

## SYSTEM VERILOG PROGRAM
```
// Employee class definition
class Employee;
  // Attributes
  int emp_id;       // Employee ID
  string name;      // Employee name
  real salary;      // Employee salary

  // Constructor to initialize employee details
  function new(int id, string n, real s);
    emp_id = id;
    name   = n;
    salary = s;
  endfunction

  // Method to update salary
  function void update_salary(real new_salary);
    salary = new_salary;
    $display("Updated salary of %s (ID=%0d) is %.2f", name, emp_id, salary);
  endfunction

  // Method to calculate yearly bonus (10% of salary)
  function real calc_bonus();
    return 0.1 * salary;
  endfunction

  // Method to display employee details
  function void display();
    $display("Employee ID: %0d, Name: %s, Salary: %.2f", emp_id, name, salary);
  endfunction
endclass
```

## TESTBENCH
```
// Testbench module
module test;
  Employee e1, e2;  // Declare employee objects

  initial begin
    // Object creation
    e1 = new(101, "Ram", 50000);
    e2 = new(102, "Deva", 60000);

    // Display details
    e1.display();
    e2.display();

    // Update salary of employee 1
    e1.update_salary(55000);

    // Calculate and display bonus
    $display("Bonus of %s = %.2f", e1.name, e1.calc_bonus());
    $display("Bonus of %s = %.2f", e2.name, e2.calc_bonus());
  end
endmodule
```

## OUTPUT
![FPGA 6 ](https://github.com/user-attachments/assets/3abcf387-4a55-401f-ac1c-50be88f3895e)

## RESULT

The SystemVerilog Employee class was successfully implemented.
Objects were created using a constructor, employee details were displayed, salary was updated, and bonus was calculated and displayed using member methods.
Simulation was performed successfully in Vivado.
