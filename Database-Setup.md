# MariaDb
*  use MysqlWorbench for database UI schema

***
Windows 11 user
> you need to set a permission for mariadb user 'default' to work with MysqlWorbench and laravel migration
1. cd to laradock
2. docker-compose exec mariadb bash
3. mysql -uroot -p
4. GRANT CREATE ON *.* TO 'default'@'%';
5. GRANT ALL PRIVILEGES ON `default`.* TO `default`@`%`
6. GRANT DROP ON *.* TO 'default'@'%';
7. GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, REFERENCES ON `todo-api-local`.* TO 'default'@'%';
8. FLUSH PRIVILEGES;
9. last step exit MariaDB bash rebuild containers
10. done!

### your MariaDB default permission should look like this
1. do [ windows 11 user ] steps: 1,2,3
2.  SHOW GRANTS FOR 'default'@'%';
## Result should be this
<img width="633" alt="mariadbGrants" src="https://github.com/dionmar-lariosa/laravel-todo-api/assets/121754431/2621d3a0-a966-4547-ad19-77400f65ad07">


***
## MariaDB [docs](https://mariadb.com/kb/en/documentation/)
## [reference on grants](https://mariadb.com/kb/en/grant/)
## [reference on revoke](https://mariadb.com/kb/en/revoke/)
## [chat gpt convo source](https://chat.openai.com/share/e42fcf45-5d34-4eae-9a4d-3d05a86dd44b)