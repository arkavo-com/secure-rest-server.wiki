Welcome to the secure-rest-server wiki!


### PostgreSQL schema
```sql
create schema public
;

comment on schema public is 'standard public schema'
;

create table if not exists account
(
	account_name text not null
		constraint account_pk
			primary key,
	account_salt text,
	account_hash text,
	account_state integer,
	account_roles text[]
)
;

create table if not exists permission
(
	permission_class text not null
		constraint permission_permission_class_pk
			primary key,
	permission_actions text[]
)
;

create table if not exists role
(
	role_name text not null
		constraint role_pkey
			primary key,
	role_state integer not null
)
;

create table if not exists role_permission
(
	role_name text not null
		constraint role_permission_role_role_name_fk
			references role,
	permission_class text not null,
	permission_actions text[] not null
)
;

```