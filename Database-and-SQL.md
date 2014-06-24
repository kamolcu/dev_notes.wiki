### Back up whole mysql database
```
mysqldump -u [db_username]-p[db_password] [database_name] > [target file path]
mysqldump -u root -p1q2w3e pcms > /Users/Kamol/pcms_db.sql
mysqldump -u root -pMyP@ssw0rd my_db > C:\Kamol/pcms_db.sql
```
### Restore from backup
```
mysql -u [db_username]-p[db_password] [database_name] < [backup file path]
mysql -u root -p1q2w3e pcms < /Users/Kamol/pcms_db.sql
mysql -u root -p1q2w3e pcms < C:\Kamol\pcms_db.sql
```
