## Welcome to the AppObrona_Server wiki!

///////////////////////////////

**Useful MySQL code:**

CREATE DATABASE IF NOT EXISTS `klienciObronaTest`;

USE `klienciObronaTest`;

DROP TABLE IF EXISTS `employees`;

CREATE TABLE `employees` (
	`id_employee` int not null auto_increment,
    `first_name` varchar(40) not null default "",
    `last_name` varchar(40) not null default "",
    `status` varchar(40) not null default "",
    `login` varchar(40) not null default "",
    `password` varchar(40) not null default "",
    primary key (`id_employee`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET= utf8mb4;

select * from employees;
insert into employees values ('1','jan','kowal','pracownik','log1','haslo1');
insert into employees values ('2','jan2','kowal2','admin','log1','haslo2');
insert into employees values ('3','jan3','kowal3','pracownik','log1','haslo3');

alter table employee_login rename employees;

select * from employees;

///////////////////////////////

USE `klienciObronaTest`;

DROP TABLE IF EXISTS `customers`;

CREATE TABLE `customers` (
	`id_customer` int not null auto_increment,
    `first_name` varchar(40) not null default "",
    `last_name` varchar(40) not null default "",
    `town` varchar(40) not null default "",
    `street` varchar(40) not null default "",
    `postcode` varchar(40) not null default "",
    `telephone_number` varchar(40) not null default "",
    `nip` varchar(40) not null default "",
    `date_added` DATETIME not null,
    primary key (`id_customer`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET= utf8mb4;

select * from customers;
insert into customers values ('1','Marcin','Nowy','Warszawa','Spacerowa','00-592','500500500','1234512345', now());
insert into customers values ('200','Marcin','Stary','Kraków','Grocka','00-222','400400400','1111122222', now());
insert into customers values (null,'Marcin','Stary','Kraków','Grocka','00-222','400400400','1111122222', now());
insert into customers values (null,'Piotr','Stary', default ,'Grocka','00-222','400400400','1111122222', now());
insert into customers values (null,'Wojtek','Stary','Kraków',null,'00-222','400400400','1111122222', now());
select * from customers;