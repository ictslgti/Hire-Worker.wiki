## User
* id int autoincrement unique
* userid varchar(10) primary key
* Password varchar(100)
* type varchar(10)

## Work 
* id int autoincrement primary key
* Name varchar(50)
* status varchar(50)

## Package
* id int autoincrement
* name varchar(30)
* payment double(5,2)
* num_works int(5)

## Worker
* id int autoincrement
* name varchar(30)
* Phone int(10)
* Street varchar(100)
* City varchar(100)
* Email varchar(30)
* Status varchar(20)
* payment double(5)
* Job count int(4)
* Work_id int(6) Foreign Key(Work)

## worker_payment
* worker_id int(3)
* package_id int(6)
* Date Date

## Customer
* id int Autoincrement
* C_Name Varchar(30)
* Phone int(10)
* Street varchar(100)
* City varchar(100)
* Email varchar(30)

## hirework
* c_id int
* w_id int 
* date

## Review 
* c_id int 
* w_id int 
* message varchar(100)

## Rating
* c_id int 
* w_id int 
* star int(5)








