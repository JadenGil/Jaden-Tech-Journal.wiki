# Triggers:

To start, I need to create a trigger that will replace numbers entered into a cat name with 'X' 

I used the following articles to help me figure out how to create triggers in MySQL:

https://www.geeksforgeeks.org/mysql-create-trigger/
https://www.geeksforgeeks.org/delimiters-in-sql/

From what I gathered from the article this was the proper way to setup a trigger for our needs:

```
DELIMITER $$

CREATE TRIGGER replace_numbers_in_cat_name
BEFORE INSERT ON cats
FOR EACH ROW
BEGIN
    SET NEW.cat_name = REGEXP_REPLACE(NEW.cat_name, '[0-9]', 'X');
END$$

DELIMITER ;
```

There were a couple of different ways I found that creating triggers could be done online and in some cases, a `//` was used instead of `$$` but I found that `$$` was what worked. Whenever I attempted to use `//` I would get an error on the website. Although from what I can tell there isn't much of a difference between using // and $$ so I'm unsure why I was getting errors. 

Deliverable 1:

![image](https://github.com/user-attachments/assets/2007aa77-c3c3-47f4-b5ab-f09e25895659)

![image](https://github.com/user-attachments/assets/49cd0491-18f7-45ae-ae13-9a4acad0183d)

![image](https://github.com/user-attachments/assets/a2a622ad-9beb-4e13-9afe-01ec0c440263)

![image](https://github.com/user-attachments/assets/7f76065b-f64e-4edf-8e7f-8a1d3c3594a2)

***
# Checks:

I used the following article to learn about MySQL checks and constraints:

https://www.w3schools.com/mysql/mysql_check.asp

Commands used:

```
ALTER TABLE cats
ADD CONSTRAINT chk_birthday CHECK (birthday <= '2024-11-23');
```
Deliverable 2:

![image](https://github.com/user-attachments/assets/160f1aba-3636-4616-a8af-4b0e5aeaa9cf)

Deliverable 3:

```
ALTER TABLE cats
ADD CONSTRAINT chk_name_length CHECK (CHAR_LENGTH(name) <= 12);
```

![extra](https://github.com/user-attachments/assets/afc784e5-b466-419d-9936-aec1f71e2c6d)
