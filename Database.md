## Table creation statements

```
create table tbl_project (
	id int auto_increment not null,
    identifier varchar(10),
    name varchar(50) not null,
    info varchar(250),
    budget decimal(14, 2) unsigned,
    start_date datetime not null,
    end_date datetime not null,
    created datetime not null,
    modified datetime not null,
    primary key (id),
    unique key `id_unique` (id),
    unique key `identifier_unique` (identifier),
    unique key `name_unique` (name) 
) engine=innodb;

create table tbl_status (
	id int auto_increment not null,
    status varchar(50) not null,
    primary key (id),
    unique key `id_unique` (id),
    unique key `id_status` (status)
) engine=innodb;

create table tbl_user (
	id int auto_increment not null,
    email varchar(50) not null,
    pass varchar(50) not null,
    salt varchar(50) not null,
    fname varchar(50) not null,
    lname varchar(50) not null,
    created datetime not null,
    modified datetime not null,
    primary key (id),
    unique key `id_unique` (id),
    unique key `email_unique` (email)
) engine=innodb;

create table tbl_admin (
	id int auto_increment not null,
    user int not null,
    created datetime not null,
    primary key (id),
    constraint `fk_admin_user` foreign key (user)
    references tbl_user(id)
) engine=innodb;

create table tbl_projectmanager (
	id int auto_increment not null,
    user int not null,
    project int not null,
    created datetime not null,
    primary key (id),
    constraint `fk_projectmanager_user` foreign key (user)
    references tbl_user(id),
    constraint `fk_projectmanager_project` foreign key (project)
    references tbl_project(id)
) engine=innodb;

create table tbl_approver (
	id int auto_increment not null,
    user int not null,
    project int not null,
    created datetime not null,
    primary key (id),
    constraint `fk_approver_user` foreign key (user)
    references tbl_user(id),
    constraint `fk_approver_project` foreign key (project)
    references tbl_project(id)
) engine=innodb;

create table tbl_projectworker (
	id int auto_increment not null,
    user int not null,
    project int not null,
    created datetime not null,
    primary key (id),
    constraint `fk_projectworker_user` foreign key (user)
    references tbl_user(id),
    constraint `fk_projectworker_project` foreign key (project)
    references tbl_project(id)
) engine=innodb;

create table tbl_task (
	id int auto_increment not null,
    name varchar(50) not null,
    creator int not null,
    project int not null,
    status int not null,
    estimate_work int unsigned,
    estimate_cost int unsigned,
    actual_work int unsigned,
    actual_cost int unsigned,
    created datetime not null,
    modified datetime not null,
    primary key (id),
    unique key `id_unique` (id),
    constraint `fk_task_creator` foreign key (creator)
    references tbl_user(id),
    constraint `fk_task_project` foreign key (project)
    references tbl_project(id),
    constraint `fk_task_status` foreign key (status)
    references tbl_status(id)
) engine=innodb;

create table tbl_assignee (
	id int auto_increment not null,
    user int not null,
    task int not null,
    created datetime not null,
    primary key (id),
    constraint `fk_assignee_user` foreign key (user)
    references tbl_user(id),
    constraint `fk_assignee_task` foreign key (task)
    references tbl_task(id)
) engine=innodb;
```