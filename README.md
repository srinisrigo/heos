# heos
higher education online system

https://www.apachelounge.com/download/

https://downloads.php.net/~windows/releases/archives/

https://downloads.mysql.com/archives/community/

https://gist.github.com/gnat/208ea8036b401d73f0422ae649a5f165

Run: C:\mysql5744\bin\mysqld --defaults-file="C:\mysql5744\mysql.cnf" --bind-address=127.0.0.1

A temporary password is generated for root@localhost: v_?6o&_:uidH
A temporary password is generated for root@localhost: sL?YeugKY3Vr


mysqld --no-defaults --user=root --initialize --console
mysqld  --explicit_defaults_for_timestamp --user=root --initialize --console
mysqld --no-defaults --user=root --initialize-insecure --console
mysqld --console
mysqld --defaults-file="C:\mysql5744\mysql.cnf" --console
mysqladmin -u root -p shutdown

### Local/dev shortcut: `--initialize-insecure`
- Run `mysqld --initialize-insecure --user=mysql` (or `bin\mysqld --initialize-insecure --console` on Windows) [0.7.2, 0.7.3].
- Connect without a password via `mysql -u root --skip-password`, then immediately run the same `ALTER USER` statement before exposing the server [0.7.1, 0.7.2].

### Automating a custom password on first boot
- **Containers:** If you're using the official MySQL Docker image, pass the root password via `MYSQL_ROOT_PASSWORD` on first initialization [0.7.6].
- **Scripted setups:** After initialization completes, run a one-time `ALTER USER` step (or use `--init-file` during a controlled startup/reset, removing the file afterward) rather than trying to stuff a password into `--initialize` [0.7.1, 0.7.3, 0.7.6].
