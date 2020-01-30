### In terminal:

sudo -su postgres
psql

create database ma_book;
create user ma_admin;
grant all privileges on database ma_book to ma_admin;

### In .env 
add variable
DB_PASS ='Your_pass'

