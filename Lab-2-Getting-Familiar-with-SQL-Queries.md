To start this lab I made a database called "pets"

![image](https://github.com/user-attachments/assets/c93f2ca4-215a-472d-b66b-b599f183c30c)

I then made the tables owner and cats:

Owner:

![image](https://github.com/user-attachments/assets/01236888-a6e7-4f41-bfe8-13c36e47c493)

Cats:

![image](https://github.com/user-attachments/assets/8057cd92-b613-4a15-8c42-76a102911b5d)

After the tables were created I added the following to the owner table:

![image](https://github.com/user-attachments/assets/2635a08d-9d8f-40d7-9d3c-83178ef11617)

***
# SQL Queries:

I found this guide that helped me figure out the SQL queries I needed to come up with:

https://www.w3schools.com/sql/sql_quickref.asp

Deliverable-1: Write an SQL query that displays name and birth of cats whose names are Siggy

![image](https://github.com/user-attachments/assets/9a5d6cd1-2c98-4b33-bad3-ef4fb6653ead)

Deliverable-2: Write an SQL query that displays name and birth of cats whose owners names are starting with the letter 'F'

![image](https://github.com/user-attachments/assets/c34db75d-1a1e-4982-8111-dbe035dcafc9)

Explanation:

JOIN owners ON cats.ownerid = owners.id joins the cats table with the owner table based on the ownerid in cats and the id in owner.

WHERE owner.name LIKE 'F%' filters the results to only include owners whose names start with "F".

SELECT cats.name, cats.birth retrieves only the name and birth columns from the cats table.

Deliverable-3: Write an SQL query (using a UNION) that displays the cat names, their owners names, and the birth of cats in single table for cats born in year 2020

![image](https://github.com/user-attachments/assets/de887c86-320f-4caa-9e8b-c7d3d548831a)

This one was a little more complicated than the others because there was a syntax error with `WHERE YEAR(cats.birth)` There should've been a space on both of those arguments and that was unclear at first.

Explaination:

I'm using two SELECT statements that pull the same information (cat_name, owner_name, and birth) from the cats and owners tables.

The JOIN operation links cats and owners on ownerid (in cats) and id (in owners).

WHERE YEAR (cats.birth) = 2020 filters the results to only show cats born in the year 2020.

Deliverable-4: Write an SQL query that displays names of owners who has no cats

![image](https://github.com/user-attachments/assets/9781f6ea-9e53-48e1-a346-621b1204691f)

Explaination:

LEFT JOIN: The LEFT JOIN returns all rows from the owner table, along with matching rows from the cats table. If an owner has no cats, the cats.ownerid field will be NULL.

WHERE cats.ownerid IS NULL: This condition filters for rows where there is no matching ownerid in the cats table, meaning the owner has no cats.