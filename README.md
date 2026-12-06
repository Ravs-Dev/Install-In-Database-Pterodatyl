# Setting Up MySQL Database

This guide will walk you through setting up a MySQL database user from the command line.

## Prerequisites

- MySQL or MariaDB installed on your server.
- Access to the server terminal.
- The MySQL root password.

## Steps

1. Open your terminal or SSH into your server.

2. Log in to MySQL as the root user. Run this command in your terminal:

   ```bash
   mysql -u root -p
   ```

   Enter the MySQL root password when prompted.

3. Select the MySQL system database. Run this command inside the MySQL prompt:

   ```sql
   USE mysql;
   ```

4. Create a new database user. Replace `YOUR_USERNAME` and `YOUR_STRONG_PASSWORD` with your own values:

   ```sql
   CREATE USER 'YOUR_USERNAME'@'%' IDENTIFIED BY 'YOUR_STRONG_PASSWORD';
   ```

5. Grant privileges to the new user. Use the same username from the previous step:

   ```sql
   GRANT ALL PRIVILEGES ON *.* TO 'YOUR_USERNAME'@'%' WITH GRANT OPTION;
   ```

6. Apply the privilege changes:

   ```sql
   FLUSH PRIVILEGES;
   ```

7. Exit the MySQL prompt:

   ```sql
   EXIT;
   ```

> [!WARNING]
> The grant command above gives the user access to **all databases** and permission to grant privileges to other users. Only use it when this level of access is actually required. For better security, grant access only to the required database and remove `WITH GRANT OPTION`.

## Output

![](https://media.discordapp.net/attachments/949506107615879178/1203065362271436851/how_to_set_up_db_3-23_screenshot.png?ex=65cfbcee&is=65bd47ee&hm=2eee5c727aa0be5010e1f9bbe8eb5561d818f9d28592fb5c9374df810e75fb30&=&format=webp&quality=lossless)

> [!NOTE]
> MySQL usually uses port **3306**. Open this port only when remote database connections are needed, and restrict access to trusted IP addresses whenever possible.

- You may need this configuration when the Pterodactyl panel cannot connect to the database.
- Make sure the MySQL port is allowed by your firewall and hosting provider.

1. Open the MariaDB server configuration file:

   ```bash
   nano /etc/mysql/mariadb.conf.d/50-server.cnf
   ```

2. Find the `bind-address` setting and change it from `127.0.0.1` to `0.0.0.0` only if remote connections are required.

   **Security note:** Binding to `0.0.0.0` makes MariaDB listen on all network interfaces. Use firewall rules to restrict which IP addresses can connect.

3. Save the file and exit the editor.

4. Restart the database services:

   ```bash
   systemctl restart mysql && systemctl restart mariadb
   ```

5. The configuration changes should now be applied.
