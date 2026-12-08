show Databases;
show tables;
use databes_name;
create table employee (id int, first_name varchar(15), last_name varchar(15), location varchar(20), gender boolean,);
number int, alpha, alphanumeric, special -char varchar, 
boolean -0,1 , yes or No
Mobile no text : 9455875025
Ques    what is difference between char and varchar 
ANs    char(5) = strict for space which is declared if you are sending below than 5 also 
       varchar = variable for space he takes space as per text
what is paranthesis = ;
Ques    insert value in created table 
Ans     insert into employee (id, first_name, last_name, location, gender,salary)           values (101, "vivek","rai","varanasi",1, 25000);
Ques    create backup table
Ans     create table employee_bkp(select*from employee);
Ques update employee gender =1, id =14
Ans  update employee set gender =1 where id =14;
Ques view all table data with structure      
Ans  select*from employee;
Ques   difference between delete, truncate and Drop 
Ans Delete :- 1 Delete one row at one time
              2 it is recommended to use where clause
              3  Deleted data can be rollback
              Delete from employee where id =1;
              for reversing the deleted action rollback;
    Truncate :- 1. it deletes all data at once
                2. table structure remains the same
                3. deleted data can't be rollback
                Truncate employee;
    Drop    :-  1. It deletes all data at once 
                2. Table structure also deleted
                3. Deleted data and table structure can't be rollback
                Drop table employee;
Ques   find the employee details whose salary is 25000
Ans    select*from employee where salary =25000;
Ques   find the employee first name, last name and location whose salary is 25000
Ans    select first_name, last_Name, location from employee where salary =25000;
Ques  find the employee details who are female
Ans    select*from employee where gender = 0; 
Ques find the employee details whose salary is greater than 35000;
Ans  select*from employee where salary > 35000;
Ques find the employee details whose salary is less than 35000;
Ans  select*from employee where salary < 35000;
Ques find the employee details whose salary is less than 35000 inclusive;
Ans  select*from employee where salary <= 35000;
Ques find the employee details whose salary is greater than 35000 inclusive;
Ans  select*from employee where salary >= 35000;
Ques Find the employee details whose salary is greater than 35000 and less than 60000
Ans select * from employee where salary > 35000 and salary < 60000;
Ques Find the employee details whose salary is greater than 35000 and less than 60000       inclusive
Ans select * from employee where salary >= 35000 and salary <= 60000;
Ques Add a column in employee table 
Ans alter table employee add column gender boolean;
Ques insert data in new column 
Ans update employee set gender =1 where id in (102,103,105,108,111);
Ques Increase/Decrease employee salary 500;
Ans update employee set salary = salary+500;
    update employee set salary = salary-500;
Ques Increase employee salary 500 whose id is 12
Ans  update employee set salary = salary+500 where id=12;
Ques Increase employee salary 500 whose id is even number
Ans  update employee set salary=salary+500 where id%2=0; or id%2<1;
Ques Increase employee salary 500 whose id is even number
Ans  update employee set salary=salary+500 where id%2=1; or id%2<0;
Ques drop a column branch in which existed in table employee
Ans alter table employee drop branch; or alter table employee drop column branch;
Ques fetch employee details whose id is 12, 13, 14, 15 
Ans select *from employee where id in (12, 13,14,15);
Ques fetch employee details whose id is 12,16,19,21
Ans  select *from employee where id in (12,16,19,21)
                                   


  