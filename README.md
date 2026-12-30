# Querying the JustLee Books Database with Single-Row and Group Functions

## Objective
This project uses SQL to answer business questions about the JustLee Books database, which stores books, authors, publishers, customers, and orders. The first part applies single-row functions such as string, date, and numeric functions to clean up and calculate values one row at a time. The second part uses group functions with GROUP BY, WHERE, and HAVING to summarize many rows into totals, averages, and counts. Together, these queries show how a store can measure markup, profit, and pricing decisions from its own data.

## Skills Learned
- Working with text using INSTR, SUBSTR, LENGTH, CONCAT, UPPER, and INITCAP
- Calculating markup, profit, and price changes with arithmetic and CASE expressions
- Working with dates using SYSDATE, TRUNC, and MONTHS_BETWEEN
- Joining three or more tables to answer one question
- Summarizing rows with SUM, COUNT, AVG, and MAX
- Filtering rows with WHERE and filtering groups with HAVING

## Tools Used
- Oracle FreeSQL (freesql.com), where the queries were written and run
- Microsoft Word, where the screenshots and solutions were collected
- A generative AI tool, used for references and cheat sheets

## Steps

### Part 1: Single-Row Functions
I started by building the JustLee Books database and then wrote a query that shows my full name and the position of the space between my first and last names. Each problem below has a query screenshot, followed by a sysdate check that I ran with my name.

![Ref 1: Query showing my full name from DUAL and the position of the space, which is 10.](images/ref1.png)
*Ref 1: Query showing my full name from DUAL and the position of the space, which is 10.*

![Ref 2: Sysdate check with my name.](images/ref2.png)
*Ref 2: Sysdate check with my name.*

![Ref 3: Query using SUBSTR with a fixed length of 3 to extract a three-letter last name fragment from my name.](images/ref3.png)
*Ref 3: Query using SUBSTR with a fixed length of 3 to extract a three-letter last name fragment from my name.*

![Ref 4: Sysdate check with my name.](images/ref4.png)
*Ref 4: Sysdate check with my name.*

![Ref 5: Query using INSTR and SUBSTR to extract my first name by keeping everything before the space.](images/ref5.png)
*Ref 5: Query using INSTR and SUBSTR to extract my first name by keeping everything before the space.*

![Ref 6: Sysdate check with my name.](images/ref6.png)
*Ref 6: Sysdate check with my name.*

![Ref 7: Query using INSTR, SUBSTR, and LENGTH to extract my last name by counting the letters after the space.](images/ref7.png)
*Ref 7: Query using INSTR, SUBSTR, and LENGTH to extract my last name by counting the letters after the space.*

![Ref 8: Sysdate check with my name.](images/ref8.png)
*Ref 8: Sysdate check with my name.*

![Ref 9: Query using CONCAT to display each book title with the author name in last name, first name format, along with the markup as a whole percent.](images/ref9.png)
*Ref 9: Query using CONCAT to display each book title with the author name in last name, first name format, along with the markup as a whole percent.*

![Ref 10: Sysdate check with my name.](images/ref10.png)
*Ref 10: Sysdate check with my name.*

![Ref 11: Query showing each book title, publication date, today's date, and the number of whole months since publication.](images/ref11.png)
*Ref 11: Query showing each book title, publication date, today's date, and the number of whole months since publication.*

![Ref 12: Sysdate check with my name.](images/ref12.png)
*Ref 12: Sysdate check with my name.*

![Ref 13: Query using CASE to label each customer as REFERRED or NOT REFERRED based on the referral field.](images/ref13.png)
*Ref 13: Query using CASE to label each customer as REFERRED or NOT REFERRED based on the referral field.*

![Ref 14: Sysdate check with my name.](images/ref14.png)
*Ref 14: Sysdate check with my name.*

![Ref 15: Query showing the profit on the book purchased on order 1002, formatted with a dollar sign and two decimal places.](images/ref15.png)
*Ref 15: Query showing the profit on the book purchased on order 1002, formatted with a dollar sign and two decimal places.*

![Ref 16: Sysdate check with my name.](images/ref16.png)
*Ref 16: Sysdate check with my name.*

![Ref 17: Query showing each book's title, category, current price, and revised price, based on the category increase, sorted by category and then title.](images/ref17.png)
*Ref 17: Query showing each book's title, category, current price, and revised price, based on the category increase, sorted by category and then title.*

![Ref 18: Sysdate check with my name.](images/ref18.png)
*Ref 18: Sysdate check with my name.*

![Ref 19: Query joining three tables to show each customer's name, order number, book title, and amount paid for each book, formatted in dollars and cents.](images/ref19.png)
*Ref 19: Query joining three tables to show each customer's name, order number, book title, and amount paid for each book, formatted in dollars and cents.*

![Ref 20: Sysdate check with my name.](images/ref20.png)
*Ref 20: Sysdate check with my name.*

### Part 2: Group Functions
In the second part, I used group functions to summarize the database. Each problem below has a query screenshot, followed by a sysdate check.

![Ref 21: Query using MAX to find the retail price of the most expensive book written by Sam Smith, which is 30.95.](images/ref21.png)
*Ref 21: Query using MAX to find the retail price of the most expensive book written by Sam Smith, which is 30.95.*

![Ref 22: Sysdate check with my name.](images/ref22.png)
*Ref 22: Sysdate check with my name.*

![Ref 23: Query showing the total profit for each customer, with quantity included in the calculation.](images/ref23.png)
*Ref 23: Query showing the total profit for each customer, with quantity included in the calculation.*

![Ref 24: Sysdate check with my name.](images/ref24.png)
*Ref 24: Sysdate check with my name.*

![Ref 25: Query modifying the previous problem to include only customers who live in FL.](images/ref25.png)
*Ref 25: Query modifying the previous problem to include only customers who live in FL.*

![Ref 26: Sysdate check with my name.](images/ref26.png)
*Ref 26: Sysdate check with my name.*

![Ref 27: Query modifying the Florida query with HAVING so that only customers with total profit greater than 50 are displayed.](images/ref27.png)
*Ref 27: Query modifying the Florida query with HAVING so that only customers with total profit greater than 50 are displayed.*

![Ref 28: Sysdate check with my name.](images/ref28.png)
*Ref 28: Sysdate check with my name.*

![Ref 29: Query showing the average retail price by publisher and category for Children and Computer books, limited to averages greater than 50.](images/ref29.png)
*Ref 29: Query showing the average retail price by publisher and category for Children and Computer books, limited to averages greater than 50.*

![Ref 30: Sysdate check with my name.](images/ref30.png)
*Ref 30: Sysdate check with my name.*

### Part 3: Reflection on Using AI
I used a generative AI tool to get references and cheat sheets for these problems. It was most useful when it broke down each question and gave me a reference to start from, which I then adapted to my own tables. It was less helpful, and sometimes misleading, when it did not produce the result I wanted or when it introduced material we had not covered in class. I trusted AI-generated SQL only after checking that it used class material and running it against the database. I handled debugging and syntax errors myself, which took more time but showed me exactly what I had gotten wrong. Next time I will keep this method and avoid repeating those syntax errors.
