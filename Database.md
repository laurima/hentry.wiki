## Table creation statements

```
create table project (
    id int auto_increment not null,
    identifier varchar(10),
    name varchar(50) not null,
    info varchar(250),
    budget decimal(14, 2),
    start_date date not null,
    end_date date not null,
    created datetime not null,
    modified datetime not null,
    primary key (id),
    unique key `id_unique` (id),
    unique key `identifier_unique` (identifier),
    unique key `name_unique` (name) 
) engine=innodb;

create table status (
    id int auto_increment not null,
    status varchar(128) not null,
    primary key (id),
    unique key `id_unique` (id),
    unique key `id_status` (status)
) engine=innodb;

create table admin (
    id int auto_increment not null,
    user varchar(128) not null,
    created datetime not null,
    primary key (id),
    constraint `fk_admin_aspnetusers` foreign key (user)
    references aspnetusers(Id)
) engine=innodb;

create table projectmanager (
    id int auto_increment not null,
    user varchar(128) not null,
    project int not null,
    created datetime not null,
    primary key (id),
    constraint `fk_projectmanager_user` foreign key (user)
    references aspnetusers(Id),
    constraint `fk_projectmanager_project` foreign key (project)
    references project(id)
) engine=innodb;

create table approver (
    id int auto_increment not null,
    user varchar(128) not null,
    project int not null,
    created datetime not null,
    primary key (id),
    constraint `fk_approver_aspnetusers` foreign key (user)
    references aspnetusers(Id),
    constraint `fk_approver_project` foreign key (project)
    references project(id)
) engine=innodb;

create table projectworker (
    id int auto_increment not null,
    user varchar(128) not null,
    project int not null,
    created datetime not null,
    primary key (id),
    constraint `fk_projectworker_aspnetusers` foreign key (user)
    references aspnetusers(Id),
    constraint `fk_projectworker_project` foreign key (project)
    references project(id)
) engine=innodb;

create table task (
    id int auto_increment not null,
    name varchar(50) not null,
    creator varchar(128) not null,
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
    constraint `fk_task_aspnetusers` foreign key (creator)
    references aspnetusers(Id),
    constraint `fk_task_project` foreign key (project)
    references project(id),
    constraint `fk_task_status` foreign key (status)
    references status(id)
) engine=innodb;

create table assignee (
    id int auto_increment not null,
    user varchar(128) not null,
    task int not null,
    created datetime not null,
    primary key (id),
    constraint `fk_assignee_aspnetusers` foreign key (user)
    references aspnetusers(Id),
    constraint `fk_assignee_task` foreign key (task)
    references task(id)
) engine=innodb;

```