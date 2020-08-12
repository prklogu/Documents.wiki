1. **Create `data` folder**

> Archived Setup don't have the `data` folder, it should be create under MySQL setup base directory. 

2. **Set MySQL Directory and Data Directory through command line**

> `mysqld --basedir=C:\mysql`

> `mysqld --datadir=C:\mysql\data` 

3. **Execute initialize**

> After executing this command necessary file will be extracted in to `data` folder

> `mysqld --initialize --console`

4. **Get the first time user name and password from the console.**

5. **Login to the MySQL**

> Note : First time password we should get it from console

> `mysql -u "root" -p`

5. **Reset password**

> Once you login with temporary password, have to rest your password.

> `ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';`


