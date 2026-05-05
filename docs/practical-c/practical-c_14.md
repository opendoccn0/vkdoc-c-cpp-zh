# 12. 数据库

数据库由组织化的数据构成——即数据本身以及提供数据结构的模式。如今，大多数数据库以表格形式组织，你可以独立于将要存储的实际数据来定义表格特性。

数据库管理系统（DBMS），例如 MySQL 或 PostgreSQL，是一种软件包，允许你创建、检索、更新和删除（CRUD）数据项以及模式元素。

因此，在谈论数据库时，你需要区分三个方面：

*   它所包含的数据
*   为了高效地进行 CRUD 操作而施加于数据之上的结构
*   允许你操作数据和数据库结构的软件（DBMS）

使用数据库意味着你正在与其 DBMS 进行交互。你可以通过命令行界面（CLI）、DBMS 供应商和第三方提供的图形用户界面（GUI），或通过 API 以编程方式实现。通常，你会根据不同的目的使用所有这三种方法。CLI 最适合用于设置初始数据结构以及进行测试，API 用于你的应用程序与数据库交互以执行任务，而 GUI 则用于检查单个数据项或修复一次性问题。

存在多种 DBMS，但 MySQL 很可能是其中最为广泛认知和使用的。根据 [`dev.mysql.com`](http://dev.mysql.com) 的说法，MySQL Community Server 是世界上最流行的开源数据库。或许部分原因是它已成为开发网站的标准软件包的一部分：Linux + Apache 网络服务器 + MySQL + PHP 脚本语言 = LAMP。

在本章中，我将向你展示如何从 C 程序中使用 MySQL 数据库。然后，我将介绍 SQLite，这是一种嵌入式 DBMS，你可以将其集成到程序中，而不是作为外部包使用。

要理解本章中的示例，你需要熟悉用于与 DBMS 通信的结构化查询语言（SQL，有时发音为“sequel”）。如果你不了解 SQL，可以在 [`w3schools.com/sql`](http://www.w3schools.com/sql) 找到一份详尽且优秀的描述。如果你想了解 SQL 规范标准的结构而又无需从 ISO 购买，可以查看卡内基梅隆大学在线提供的 1992 年修订版（ [`www.contrib.andrew.cmu.edu/~shadow/sql/sql1992.txt`](http://www.contrib.andrew.cmu.edu/%7Eshadow/sql/sql1992.txt) ）。它涵盖了你可能使用 SQL 的大部分场景。最后，你也可以参考附录 B，其中提供了 SQL 的入门介绍。

## MySQL

要能够使用 MySQL，你需要将其安装在计算机上。我使用的是 Ubuntu（一种 GNU/Linux 发行版），它包含了 MySQL 服务器。我在命令行输入 `mysql --version` 得到以下结果：

```
mysql  Ver 14.14 Distrib 5.5.47, for debian-linux-gnu (x86_64) using readline 6.3
```

MySQL 的最新版本是 5.7.11。由于每次只能升级一个版本，我需要先将 5.5 升级到 5.6，然后再将 5.6 升级到 5.7。这并不值得费劲，因为我是在笔记本电脑上撰写本书，并且不会用这台笔记本电脑来保存关键数据。

但如果你使用的是 Windows 或 Macintosh 系统，则需要下载并安装 MySQL。为此，请访问页面 [`dev.mysql.com/downloads/mysql`](http://dev.mysql.com/downloads/mysql) ，选择你的操作系统，选择你的处理器（即 32 位或 64 位），然后下载软件包。

对于 Windows，我发现 MSI 下载效果很好。但要在 Windows 上安装整个软件包，你需要 .NET 框架和 Visual C++ 可再发行组件包。MySQL 安装程序会引导你完成安装过程，但如果你需要更多帮助，可以访问页面 [`dev.mysql.com/resources/wb52_prerequisites`](http://dev.mysql.com/resources/wb52_prerequisites) 。当你安装好这两个组件并安装 MySQL 时，请选择标准/默认配置；选择 Developer Machine，启用 TCP/IP，并创建 Windows 服务 MySQL5x（我测试的是 MySQL55，但到目前应该是 MySQL57 了）。



### 使用命令行创建并填充数据库

如果你熟悉 MySQL，可以跳过本节。但在跳过之前，请先执行清单 12-5 和 12-6 中展示的两个脚本。

在 MySQL 启动并运行后，你可以通过命令行与服务器交互，输入以下命令：

```
mysql -u root -p
```

这假设你在安装 MySQL 时已定义了密码，这显然是你应该做的。无论如何，输入 root 密码并按下回车后，你就连接到了 MySQL 服务器。在 `mysql>` 提示符下输入 `\h`，你将看到所有可用命令的列表，我已将其复制到清单 12-1 中。

```
List of all MySQL commands:
Note that all text commands must be first on line and end with ';'
?         (\?) Synonym for `help'.
clear     (\c) Clear the current input statement.
connect   (\r) Reconnect to the server. Optional arguments are db and host.
delimiter (\d) Set statement delimiter.
edit      (\e) Edit command with $EDITOR.
ego       (\G) Send command to mysql server, display result vertically.
exit      (\q) Exit mysql. Same as quit.
go        (\g) Send command to mysql server.
help      (\h) Display this help.
nopager   (\n) Disable pager, print to stdout.
notee     (\t) Don't write into outfile.
pager     (\P) Set PAGER [to_pager]. Print the query results via PAGER.
print     (\p) Print current command.
prompt    (\R) Change your mysql prompt.
quit      (\q) Quit mysql.
rehash    (\#) Rebuild completion hash.
source    (\.) Execute an SQL script file. Takes a file name as an argument.
status    (\s) Get status information from the server.
system    (\!) Execute a system shell command.
tee       (\T) Set outfile [to_outfile]. Append everything into given outfile.
use       (\u) Use another database. Takes database name as argument.
charset   (\C) Switch to another charset. Might be needed for processing binlog with multi-byte charsets.
warnings  (\W) Show warnings after every statement.
nowarning (\w) Don't show warnings after every statement.
For server side help, type 'help contents'
Listing 12-1.
MySQL Commands
```

现在，如果你输入命令 `help contents`，你将得到清单 12-2 所示的内容。

```
For more information, type 'help ', where  is one of the following
categories:
Account Management
Administration
Compound Statements
Data Definition
Data Manipulation
Data Types
Functions
Functions and Modifiers for Use with GROUP BY
Geographic Features
Help Metadata
Language Structure
Plugins
Procedures
Storage Engines
Table Maintenance
Transactions
User-Defined Functions
Utility
Listing 12-2.
MySQL Help Categories
```

并且，如果你输入 `help data definition`，你将获得可以获取详细帮助的 SQL 命令列表（参见清单 12-3）。

```
topics:
ALTER DATABASE
ALTER EVENT
ALTER FUNCTION
ALTER LOGFILE GROUP
ALTER PROCEDURE
ALTER SERVER
ALTER TABLE
ALTER TABLESPACE
ALTER VIEW
CONSTRAINT
CREATE DATABASE
CREATE EVENT
CREATE FUNCTION
CREATE INDEX
CREATE LOGFILE GROUP
CREATE PROCEDURE
CREATE SERVER
CREATE TABLE
CREATE TABLESPACE
CREATE TRIGGER
CREATE VIEW
DROP DATABASE
DROP EVENT
DROP FUNCTION
DROP INDEX
DROP LOGFILE GROUP
DROP PROCEDURE
DROP SERVER
DROP TABLE
DROP TABLESPACE
DROP TRIGGER
DROP VIEW
RENAME TABLE
TRUNCATE TABLE
Listing 12-3.
MySQL Help Data Definition
```

清单 12-4 展示了一个会话日志，其中你创建了一个数据库，向其中添加了一个表，向表中插入了一行，并显示了操作结果。命令以粗体突出显示。

```
1\. giulio@Voyager:∼/Desktop/eclipse/Database$ mysql -u root -p
2\. Enter password:
3\. Welcome to the MySQL monitor.  Commands end with ; or \g.
4\. Your MySQL connection id is 56
5\. Server version: 5.5.47-0ubuntu0.14.04.1 (Ubuntu)
6.
7\. Copyright (c) 2000, 2015, Oracle and/or its affiliates. All rights reserved.
8.
9\. Oracle is a registered trademark of Oracle Corporation and/or its
10\. affiliates. Other names may be trademarks of their respective
11\. owners.
12.
13\. Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
14.
15\. mysql> create database a_base;
16\. Query OK, 1 row affected (0.00 sec)
17.
18\. mysql> show databases;
19\. +--------------------+
20\. | Database           |
21\. +--------------------+
22\. | information_schema |
23\. | a_base             |
24\. | mysql              |
25\. | performance_schema |
26\. +--------------------+
27\. 4 rows in set (0.00 sec)
28.
29\. mysql> create table a_table (id integer, n integer, primary key (id));
30\. ERROR 1046 (3D000): No database selected
31\. mysql> use a_base;
32\. Database changed
33\. mysql> create table a_table (id integer, n integer, primary key (id));
34\. Query OK, 0 rows affected (0.02 sec)
35.
36\. mysql> show tables;
37\. +------------------+
38\. | Tables_in_a_base |
39\. +------------------+
40\. | a_table          |
41\. +------------------+
42\. 1 row in set (0.00 sec)
43.
44\. mysql> insert into a_table values (1, 100);
45\. Query OK, 1 row affected (0.01 sec)
46.
47\. mysql> select * from a_table;
48\. +----+------+
49\. | id | n    |
50\. +----+------+
51\. |  1 |  100 |
52\. +----+------+
53\. 1 row in set (0.01 sec)
54.
55\. mysql> exit;
56\. Bye
57\. giulio@Voyager:∼/Desktop/eclipse/Database$
Listing 12-4.
A MySQL Session
```

在第 15 行创建数据库并列出所有数据库（第 18 行）后，第一次尝试创建表（第 29 行）失败了，因为 MySQL 服务器不会自动假设你输入的 SQL 命令是针对刚刚创建的数据库的。要开始使用特定数据库，你必须执行 `use` 命令，这在第 31 行完成。之后，`create table` 命令成功执行（第 33 行）。

在第 36 行列出现有数据库的表之后，你在第 44 行向新创建的表 `a_table` 中插入了一条记录。通过第 47 行的 `select` 命令，你列出了 `a_table` 中的所有记录。

在继续之前，我需要向你展示如何使用清单 12-1 中显示的另一个 MySQL 命令：`source`，它可以从文件执行一系列 SQL 命令。我建议你通过将所有 SQL 命令写入脚本文件，然后使用 `source` 命令执行整个脚本来定义新数据库。这是因为你难免会犯错，而最不希望的就是必须手动重复输入命令。

例如，假设你想创建一个数据库来表示你的家庭图书馆。对于每本书，你想存储其标题、作者、ISBN 以及所属类别（例如 `"SF"`）。清单 12-5 展示了一个可用于创建该数据库的脚本。



```
1\. drop database library;
2\. create database library;
3\. create table library.categories (
4\.   category_id integer not null auto_increment unique,
5\.   category_name varchar(70),
6\.   primary key (category_id)
7\.   );
8\. create table library.books (
9\.   book_id integer not null auto_increment unique,
10\.   title varchar(70),
11\.   author varchar(70),
12\.   ISBN varchar(17),
13\.   category_id integer,
14\.   primary key (book_id)
15\.   );
16\. create index category_id_key on library.categories (category_id);
17\. create index book_id_key on library.books (book_id);
18\. alter table library.books add index category_id (category_id),
19\.   add constraint category_id foreign key (category_id)
20\.   references library.categories (category_id)
21\.   ;
清单 12-5.
library_create.sql
```

如果你进入包含脚本 `library_create.sql` 的目录，然后在连接到服务器后执行命令

```
source library_create.sql;
```

在出现错误信息

```
ERROR 1008 (HY000): Can't drop database 'library'; database doesn't exist
```

之后，你会看到一系列 `Query OK` 报告。这个错误是可以理解的，因为之前并不存在 library 数据库。如果你遇到错误或对结果不满意，可以轻松更新脚本并重新运行。显而易见，一旦你对脚本感到满意，并且可能已经向数据库添加了许多记录，就不要再运行它了！

在第 16 和 17 行定义两个索引有些多余，因为如果你的图书馆只有几百本甚至几千本书，实际上并不需要加速数据库查询——但何乐而不为呢？第 19 和 20 行的约束确保你不会尝试为图书分配一个尚未定义的类别。

清单 12-6 展示了一个可用于初始填充数据库的脚本。

```
1\. use library;
2\. insert into categories (
3\.     category_id
4\.   , category_name
5\.   )
6\.   values
7\.     (1,'SF')
8\.   , (2,'Thriller')
9\.   ;
10\. insert into books (
11\.     title
12\.   , author
13\.   , ISBN
14\.   , category_id
15\.   )
16\.   values
17\.     ('The Complete Robot','Asimov, Isaac','978-0-586-05724-7',1)
18\.   , ('Deliver Us From Evil','Baldacci, David','978-0-230-74679-4',2)
19\.   , ('Foundation','Asimov, Isaac','978-0-586-01080-8',1)
20\.   , ('The Escape','Baldacci, David','978-1-4472-6016-5',2)
21\.   ;
清单 12-6.
library_populate.sql
```

请注意，在插入图书时你并未指定 `book_id`，但在插入类别时却指定了 `category_id`。尽管 `category_id` 是自动设置的，但只要值唯一，你也可以指定一个值。在 `library_populate.sql` 中指定它的唯一原因是为了确保你插入的图书具有正确的类别。

无论如何，在执行 `library_populate.sql` 之后，命令

```
select * from books order by author;
```

的结果是：

```
+---------+----------------------+-----------------+-------------------+-------------+
| book_id | title                | author          | ISBN              | category_id |
+---------+----------------------+-----------------+-------------------+-------------+
|       1 | The Complete Robot   | Asimov, Isaac   | 978-0-586-05724-7 |           1 |
|       3 | Foundation           | Asimov, Isaac   | 978-0-586-01080-8 |           1 |
|       2 | Deliver Us From Evil | Baldacci, David | 978-0-230-74679-4 |           2 |
|       4 | The Escape           | Baldacci, David | 978-1-4472-6016-5 |           2 |
+---------+----------------------+-----------------+-------------------+-------------+
```

### MySQL Workbench

Workbench 是 MySQL 的图形用户界面。在 GNU/Linux 上，你只需输入命令

```
sudo apt-get install mysql-workbench
```

即可开始使用。通过 Workbench，你可以完成所有通过 CLI 能做的事情，甚至更多。举个简单的例子，图 12-1 显示了光标指向执行脚本的按钮以及一个准备执行的脚本。

![A372471_1_En_12_Fig1_HTML.jpg](img/A372471_1_En_12_Fig1_HTML.jpg)

图 12-1.

Workbench 已准备好执行脚本

图 12-2 显示了点击按钮后的结果。

![A372471_1_En_12_Fig2_HTML.jpg](img/A372471_1_En_12_Fig2_HTML.jpg)

图 12-2.

Workbench 的脚本已执行

### 从 C 程序使用 MySQL

要从 C 程序使用 MySQL 服务器，你需要一个 API 客户端。这种客户端称为连接器，你可以从 [`dev.mysql.com/downloads/connector/c/`](http://dev.mysql.com/downloads/connector/c/) 下载。

对于我运行 Ubuntu 的笔记本电脑，我下载了通用的 Linux 64 位 RPM 包，因为没有针对 Ubuntu 的特定包。为了安装它，我首先使用以下命令安装了 `alien` 包

```
sudo apt-get install alien
```

然后使用以下命令安装了连接器

```
sudo alien -i mysql-connector-c-devel-6.1.6-1.linux_glibc2.5.x86_64.rpm
```

在本节中，我们将从一个简单的 MySQL 程序开始，然后逐步为其添加功能（以及不可避免的复杂性）。



#### 如何查询 MySQL 数据库

清单 12-7 展示了一个简单的程序，用于列出 `library` 数据库中的表。

```
1\. #include 
2\. #include 
3\. #include 
4.
5\. //------------------------------------------------------------------------ main
6\. int main(int argc, char *argv[]) {
7\.   MYSQL *conn;
8\.   MYSQL_RES *res;
9\.   MYSQL_ROW row;
10\.   char *server = "localhost";
11\.   char *user = "root";
12\.   char *pass = "apress";
13\.   char *db = "library";
14\.   conn = mysql_init(NULL);
15.
16\.   // 连接到数据库
17\.   if (!mysql_real_connect(conn, server, user, pass, db, 0, NULL, 0)) {
18\.     fprintf(stderr, "%s\n", mysql_error(conn));
19\.     exit(EXIT_FAILURE);                                                  // -->
20\.     }
21.
22\.   // 列出表
23\.   if (mysql_query(conn, "show tables")) {
24\.     fprintf(stderr, "%s\n", mysql_error(conn));
25\.     exit(EXIT_FAILURE);                                                  // -->
26\.     }
27\.   res = mysql_use_result(conn);
28\.   printf("数据库中的表:\n");
29\.   do {
30\.     row = mysql_fetch_row(res);
31\.     if (row) printf("%s \n", row[0]);
32\.     } while (row);
33.
34\.   // 清理
35\.   mysql_free_result(res);
36\.   mysql_close(conn);
37.
38\.   return EXIT_SUCCESS;
39\.   } // main
清单 12-7.
一个简单的 MySQL 程序
```

如你所见，访问数据库的方式非常直接：初始化 `MYSQL` 结构体，建立与数据库的连接，发送查询，接收结果，打印结果，释放结果结构体，并关闭连接。但有几个地方需要澄清。

第 17 行中 `mysql_real_connect()` 的最后三个参数分别是 `port`、`unix_socket` 和 `client_flag`。它们都为零，因为你使用的是默认值。你可以在 [`dev.mysql.com/doc/refman/5.7/en/mysql-real-connect.html`](http://dev.mysql.com/doc/refman/5.7/en/mysql-real-connect.html) 找到这些参数的描述以及 `client_flag` 的可能取值列表。

第 24 行中 `mysql_error()` 返回的错误信息与通过 CLI 访问数据库时返回的信息相同。这并不奇怪，因为这些信息是由服务器生成的。例如，如果你在第 12 行输入了错误的密码，你会看到如下信息：

```
Access denied for user 'root'@'localhost' (using password: YES)
```

显然，你需要将我在这些测试中使用的密码（即 `apress`）更改为你正在使用的密码。

第 27 行的 `mysql_use_result()` 返回一个包含结果集的结构体地址。你的查询生成的数据量只有在运行时才能知道。因此，MySQL 会从堆中为结果集分配空间，你需要在用完后释放它以避免内存泄漏（第 35 行）。如果 `mysql_close()` 除了释放 `mysql_init()` 返回的连接句柄外，还能负责释放为该连接分配的所有缓冲区（包括结果缓冲区），那就太好了。但事实并非如此。

无论如何，一旦你获得了结果集的地址，就可以使用第 30 行的 `mysql_fetch_row()` 一次获取结果的一行（即一条记录）。如果该行不为 `NULL`，则在第 31 行打印出第一列（在此例中也是唯一的一列）。

但在你能够执行清单 12-7 中的程序之前，还有一些准备工作要做。

首先，你需要告诉 `gcc` 编译器在哪里可以找到 MySQL 的头文件。使用 Eclipse，你可以通过打开程序的属性对话框并添加路径来实现：

```
/usr/include/mysql
```

到

```
C/C++ Build -> Settings -> GCC C Compiler -> Includes -> Include paths(-I)
```

为了使程序正常工作，你必须添加编译器选项：

```
-g -pipe -m64 -D_GNU_SOURCE -D_FILE_OFFSET_BITS=64 -D_LARGEFILE_SOURCE -fno-strict-aliasing
```

到

```
C/C++ Build -> Settings -> GCC C Compiler -> Command
```

最后，你需要添加库：

```
mysqlclient
z
crypt
nsl
m
ssl3
crypto
```

到

```
C/C++ Build -> Settings -> GCC C Linker -> Libraries -> Libraries (-l)
```

以及库位置：

```
/usr/lib64
/usr/lib/x_86_64-linux-gnu
```

到

```
C/C++ Build -> Settings -> GCC C Linker -> Libraries -> Library search path (-L)
```

不过，这还没完。完成所有这些设置后，程序仍然无法运行，因为 `gcc` 链接器找不到 `crypto` 库。

GNU/Linux 支持两种类型的库：静态库和共享库。静态库由链接器一次性链接到你的程序中，而共享库是可重定位的，仅在程序运行时需要时才加载。顺便提一下，你可能熟悉微软对共享库的实现，微软称之为 DLL。

要告诉 `gcc` 链接器你的程序需要哪些库，可以使用 `-l` 选项，而对于库所在的路径，则使用 `-L` 选项。但链接器并不会在 `-L` 指定的目录中搜索与 `-l` 选项指定名称完全相同的文件。相反，它会通过在指定名称前添加字符串 `"lib"`，并在其后添加 `".a"` 或 `".so"` 来形成两个可能的文件名。例如，`crypto` 就变成了 `libcrypto.a` 和 `libcrypto.so`。静态库的扩展名为 `.a`，而共享库的扩展名为 `.so`。

不幸的是，如果你列出 crypto 库应该所在的目录 `/usr/lib/x86_64-linux-gnu`，你会看到以下内容（至少我在我的笔记本电脑上看到的是这样）：

```
giulio@Voyager:/usr/lib/x86_64-linux-gnu$ ls -l *crypt*
-rw-r--r-- 1 root root  64086 Feb 17 06:30 libcrypt.a
lrwxrwxrwx 1 root root     35 Feb 17 06:30 libcrypt.so -> /lib/x86_64-linux-gnu/libcrypt.so.1
lrwxrwxrwx 1 root root     19 Mar  5  2015 libhcrypto.so.4 -> libhcrypto.so.4.1.0
-rw-r--r-- 1 root root 204104 Mar  5  2015 libhcrypto.so.4.1.0
lrwxrwxrwx 1 root root     18 Nov 12 02:24 libk5crypto.so.3 -> libk5crypto.so.3.1
-rw-r--r-- 1 root root 186824 Nov 12 02:24 libk5crypto.so.3.1
```

这两个库 `libhcrypto.so.4.1.0` 和 `libk5crypto.so.3.1` 对链接器来说是“不可见”的，因为它无法从名称 `crypto` 推导出它们的文件名。

你可以通过使用以下两个命令之一（在目标目录下执行）创建一个软链接（也称为符号链接）来解决这个问题：

```
sudo ln -s libhcrypto.so.4 libcrypto.so
sudo ln -s libk5crypto.so.3 libcrypto.so
```

第一个软链接使 MySQL 连接器能够与同态加密一起工作，而使用第二个链接则选择 Kerberos 5 认证库。我选择了 Kerberos，但老实说，我不知道哪个选择更好。我只验证了清单 12-7 中的简单测试程序在两种情况下都能工作！

无论如何，当你完成所有设置并执行测试程序后，你将在系统控制台上看到以下输出：

```
Tables in the database:
books
categories
```



#### 插入记录

清单 12-8 展示了清单 12-7 中测试程序的扩展版本，该版本除了查询数据库外，还向其中插入了一条新记录。

```
1\. //------------------------------------------------------------------------ main
2\. int main(int argc, char *argv[]) {
3\.   MYSQL *conn;
4\.   MYSQL_RES *res;
5\.   MYSQL_ROW row;
6\.   char *server = "localhost";
7\.   char *user = "root";
8\.   char *pass = "apress";
9\.   char *db = "library";
10\.   conn = mysql_init(NULL);
11.
12\.   // Connect to the database
13\.   if (!mysql_real_connect(conn, server, user, pass, db, 0, NULL, 0)) {
14\.     fprintf(stderr, "%s\n", mysql_error(conn));
15\.     exit(EXIT_FAILURE);                                                  // -->
16\.     }
17.
18\.   // List the tables
19\.   if (mysql_query(conn, "show tables")) {
20\.     fprintf(stderr, "%s\n", mysql_error(conn));
21\.     exit(EXIT_FAILURE);                                                  // -->
22\.     }
23\.   res = mysql_use_result(conn);
24\.   printf("Tables in the database:\n");
25\.   do {
26\.     row = mysql_fetch_row(res);
27\.     if (row) printf("%s \n", row[0]);
28\.     } while (row);
29\.   mysql_free_result(res);
30.
31\.   // Insert a record
32\.   if (mysql_query(conn, "insert into books (title, author, ISBN, category_id)"
33\.       " values ('The Martian','Weir, Andy','978-0-553-41802-6',1);")) {
34\.     fprintf(stderr, "%s\n", mysql_error(conn));
35\.     exit(EXIT_FAILURE);                                                  // -->
36\.     }
37.
38\.   // List the books
39\.   if (mysql_query(conn, "select * from books order by author")) {
40\.     fprintf(stderr, "%s\n", mysql_error(conn));
41\.     exit(EXIT_FAILURE);                                                  // -->
42\.     }
43\.   res = mysql_use_result(conn);
44\.   unsigned int n_cols = mysql_num_fields(res);
45\.   //
46\.   printf("Books in the database\n");
47\.   MYSQL_FIELD *field = NULL;
48\.   do {
49\.     field = mysql_fetch_field(res);
50\.     if (field) printf("%s\t", field->name);
51\.     } while (field);
52\.   printf("\n");
53\.   //
54\.   do {
55\.     row = mysql_fetch_row(res);
56\.     if (row) {
57\.       for (int kol = 0; kol < n_cols; kol++) printf("%s\t", row[kol]);
58\.       printf("\n");
59\.       }
60\.     } while (row);
61\.   mysql_free_result(res);
62.
63\.   // Close the connection
64\.   mysql_close(conn);
65.
66\.   return EXIT_SUCCESS;
67\.   } // main
清单 12-8.
另一个 MySQL 程序
```

在第 32 至 36 行，你插入了一条新记录；在第 39 至 64 行，你列出了数据库中的所有书籍。以下是输出结果（我将制表符替换为空格，以便打印结果并使其看起来更美观）：

```
Tables in the database:
books
categories
Books in the database:
book_id  title                 author           ISBN               category_id
1        The Complete Robot    Asimov, Isaac    978-0-586-05724-7  1
3        Foundation            Asimov, Isaac    978-0-586-01080-8  1
2        Deliver Us From Evil  Baldacci, David  978-0-230-74679-4  2
4        The Escape            Baldacci, David  978-1-4472-6016-5  2
5        The Martian           Weir, Andy       978-0-553-41802-6  1
```

请注意，如果你再次运行该程序，它会插入一条《火星救援》的重复记录。另外请注意，如果你删除了一行，其自增的值不会被重用。因此，例如，如果你删除了《基地》并重新插入，它的 `book_id` 将会是 `6`。

供你参考，趁我还没忘记，[`dev.mysql.com/doc/refman/5.7/en/c-api-function-overview.html`](http://dev.mysql.com/doc/refman/5.7/en/c-api-function-overview.html) 提供了 MySQL C API 中所有可用函数的概述。

#### 与数据库的多个连接

如果能在 `category_id` 列中显示类别名称而不是标识符，那就更好了。为此，你需要打开多个数据库连接——一个用于读取类别，另一个用于读取书籍记录。让我们再次更新程序。结果如清单 12-9 所示。



```
1\. #include 
2\. #include 
3\. #include 
4\. #include 
5.
6\. #define SERVER "localhost"
7\. #define USER   "root"
8\. #define PASS   "apress"
9\. #define DB     "library"
10.
11\. //------------------------------------------------------------------------ main
12\. int main(int argc, char *argv[]) {
13\.   MYSQL *conn;
14\.   MYSQL_RES *res;
15\.   MYSQL_ROW row;
16.
17\.   //------- 初始化连接并连接到数据库。
18\.   conn = mysql_init(NULL);
19\.   if (!mysql_real_connect(conn, SERVER, USER, PASS, DB, 0, NULL, 0)) {
20\.     fprintf(stderr, "%s\n", mysql_error(conn));
21\.     exit(EXIT_FAILURE);                                                  // -->
22\.     }
23.
24\.   //------- 删除“非虚构”类别。
25\.   if (mysql_query(conn,
26\.       "delete from categories where category_name = 'Non-fiction'")) {
27\.     fprintf(stderr, "%s\n", mysql_error(conn));
28\.     exit(EXIT_FAILURE);                                                  // -->
29\.     }
30\.   printf("类别 \"Non-fiction\" 已删除\n");
31.
32\.   //------- 查找类别数量。
33\.   if (mysql_query(conn, "select count(*) from categories")) {
34\.     fprintf(stderr, "%s\n", mysql_error(conn));
35\.     exit(EXIT_FAILURE);                                                  // -->
36\.     }
37\.   res = mysql_use_result(conn);
38\.   row = mysql_fetch_row(res);
39\.   int n_cat = 0;
40\.   sscanf(row[0], "%d", &n_cat);
41\.   printf("类别数量: %d\n", n_cat);
42\.   mysql_free_result(res);
43.
44\.   //------- 查找最大类别 ID。
45\.   if (mysql_query(conn, "select max(category_id) from categories")) {
46\.     fprintf(stderr, "%s\n", mysql_error(conn));
47\.     exit(EXIT_FAILURE);                                                  // -->
48\.     }
49\.   res = mysql_use_result(conn);
50\.   row = mysql_fetch_row(res);
51\.   int max_cat = 0;
52\.   sscanf(row[0], "%d", &max_cat);
53\.   printf("最大类别 ID: %d\n", max_cat);
54\.   mysql_free_result(res);
55.
56\.   //------- 列出书籍。
57\.   if (mysql_query(conn, "select * from books order by author")) {
58\.     fprintf(stderr, "%s\n", mysql_error(conn));
59\.     exit(EXIT_FAILURE);                                                  // -->
60\.     }
61\.   res = mysql_use_result(conn);
62\.   unsigned int n_cols = mysql_num_fields(res);
63.
64\.   // 使用列名作为标题。记住包含 category_id 的列，
65\.   // 但打印 "category" 作为标题。
66\.   printf("数据库中的书籍:\n");
67\.   MYSQL_FIELD *field = NULL;
68\.   int cat_col = -1;
69\.   int cat_col_found = 0;
70\.   do {
71\.     field = mysql_fetch_field(res);
72\.     if (field) {
73\.       if (!cat_col_found) cat_col++;
74\.       if (!strcmp(field->name, "category_id")) {
75\.         cat_col_found = 1;
76\.         printf("category\t");
77\.         }
78\.       else {
79\.         printf("%s\t", field->name);
80\.         }
81\.       }
82\.     } while (field);
83\.   printf("\n");
84.
85\.   // 打开第二个数据库连接，以便根据类别 ID 获取类别名称。
86\.   // 名称。
87\.   MYSQL *conn1;
88\.   MYSQL_RES *res1;
89\.   MYSQL_ROW row1;
90\.   conn1 = mysql_init(NULL);
91\.   if (!mysql_real_connect(conn1, SERVER, USER, PASS, DB, 0, NULL, 0)) {
92\.     fprintf(stderr, "%s\n", mysql_error(conn1));
93\.     exit(EXIT_FAILURE);                                                  // -->
94\.     }
95.
96\.   // 获取从 "books" 表中选择的行。
97\.   do {
98\.     row = mysql_fetch_row(res);
99\.     if (row) {
100\.       for (int kol = 0; kol 
114\.             }
115\.           res1 = mysql_use_result(conn1);
116\.           row1 = mysql_fetch_row(res1);
117\.           printf("%s\t", row1[0]);
118\.           mysql_free_result(res1);
119\.           }
120\.         }
121\.       printf("\n");
122\.       }
123\.     } while (row);
124\.   mysql_close(conn1);
125\.   mysql_free_result(res);
126.
127\.   //------- 关闭连接
128\.   mysql_close(conn);
129.
130\.   return EXIT_SUCCESS;
131\.   } // main
清单 12-9.
一个更好的 MySQL 程序
```

在运行程序之前，我修改了 `library_populate.sql`（参见清单 12-6），在 `"SF"` 和 `"Thriller"` 之间插入了新类别 `"Non-fiction"`，然后将 David Baldacci 所著书籍的 `category_id` 字段从 `2` 改为 `3`。

清单 12-9 中显示的测试程序版本与之前清单 12-8 中显示的版本相比，有几个不同之处：

*   标识服务器、用户、密码和数据库的字符串现在通过 `#define` 设置。
*   注释略有不同，并且列出表和插入书籍的代码已不复存在。这些代码仍然在本章的源代码中（但已被注释掉）。
*   第 25 到 30 行删除了 `"Non-fiction"` 类别（其 `category_id` 为 2），从而在类别 ID 中制造了一个空缺。请注意，如果你尝试删除 `"SF"` 类别，你会收到类似如下的错误信息：“``Cannot delete or update a parent row: a foreign key constraint fails (`library`.`books`, CONSTRAINT `category_id` FOREIGN KEY (`category_id`) REFERENCES `categories` (`category_id`))``”。这条信息有点冗长，但它清楚地表明你不能删除 `"SF"`，因为数据库包含一些引用该类别的书籍。
*   第 33 到 42 行展示了如何确定数据库中定义的类别数量，第 45 到 54 行展示了如何找出 `category_id` 的最大值。
*   在第 87 到 94 行，你打开了第二个连接到同一个数据库。这使得你可以在第 101 到 120 行从 `categories` 表中获取与当前书籍的 `category_id` 相对应的类别名称。之所以能做到这一点，是因为在打印标题（第 67 到 83 行）时，你将 `books` 表中 `category_id` 的列号保存到了变量 `cat_col` 中。请注意，所有这些代码替换了清单 12-8 中的第 57 行，当时你只是打印了书籍的 `category_id`。

无论如何，该程序产生了以下令人满意的输出，类别名称清晰可见（同样，空格代替了制表符）：

```
类别 "Non-fiction" 已删除
类别数量: 2
最大类别 ID: 3
数据库中的书籍:
book_id  title                 author           ISBN               category
1        The Complete Robot    Asimov, Isaac    978-0-586-05724-7  SF
3        Foundation            Asimov, Isaac    978-0-586-01080-8  SF
2        Deliver Us From Evil  Baldacci, David  978-0-230-74679-4  Thriller
4        The Escape            Baldacci, David  978-1-4472-6016-5  Thriller
```

但是，你真的对这个程序满意吗？它需要同时打开两个到同一个数据库的连接，然后为每本书确定类别名称，这难道不有点烦人吗？你可能拥有几十/几百/几千本书，但类别数量可能仍然非常有限。

将类别名称保存在一个数组中，并在打印书籍列表时将该数组用作查找表，这样做有意义吗？你慷慨地分配了 70 个字符来存储每个类别名称（参见清单 12-5 的第 5 行）。即使有 100 个类别，将它们全部存储在一个数组中也只需要 7KB 的内存。如果将类别名称的长度限制为更实际的 20 或 30 个字符，所需内存会更少。

让我们来做这件事，既是为了乐趣，也是为了使用第 6 章和第 7 章中描述的字符串和动态数组工具。

在本章的源代码中，你可以在 `main_9.c` 名称下找到清单 12-9 中的程序。



#### 使用动态分配的字符串和数组

清单 12-10 展示了测试程序的第四个（也是最后一个）版本。

```
1\. #include 
2\. #include 
3\. #include 
4\. #include 
5\. #include "dar.h"
6\. #include "str.h"
7.
8\. #define SERVER "localhost"
9\. #define USER   "root"
10\. #define PASS   "apress"
11\. #define DB     "library"
12.
13\. //------------------------------------------------------------------------ main
14\. int main(int argc, char *argv[]) {
15\.   MYSQL *conn;
16\.   MYSQL_RES *res;
17\.   MYSQL_ROW row;
18\.   MYSQL_FIELD *field;
19.
20\.   //------- 初始化连接并连接到数据库。
21\.   conn = mysql_init(NULL);
22\.   if (!mysql_real_connect(conn, SERVER, USER, PASS, DB, 0, NULL, 0)) {
23\.     fprintf(stderr, "%s\n", mysql_error(conn));
24\.     exit(EXIT_FAILURE);                                                  // -->
25\.     }
26.
27\.   //------- 查找最大分类 ID。
28\.   if (mysql_query(conn, "select max(category_id) from categories")) {
29\.     fprintf(stderr, "%s\n", mysql_error(conn));
30\.     exit(EXIT_FAILURE);                                                  // -->
31\.     }
32\.   res = mysql_use_result(conn);
33\.   row = mysql_fetch_row(res);
34\.   int max_cat = 0;
35\.   sscanf(row[0], "%d", &max_cat);
36\.   printf("最大分类: %d\n", max_cat);
37\.   mysql_free_result(res);
38.
39\.   //------- 确定每个分类名称需要多少个字符。
40\.   if (mysql_query(conn, "select category_name from categories limit 1")) {
41\.     fprintf(stderr, "%s\n", mysql_error(conn));
42\.     exit(EXIT_FAILURE);                                                  // -->
43\.     }
44\.   res = mysql_use_result(conn);
45\.   field = mysql_fetch_field(res);
46\.   int n_chars = (int)field->length;
47\.   printf("分类长度: %d\n", n_chars);
48\.   mysql_free_result(res);
49.
50\.   //------- 开始动态数组和字符串操作
51\.   DAR_setup;
52\.   STR_setup;
53.
54\.   //------- 创建一个字符串指针数组（+1 是因为 SQL 从 1 开始计数）。
55\.   Str **cat_names = DAR_new((Str *)0, max_cat + 1);
56.
57\.   //------- 收集并列出分类名称
58\.   if (mysql_query(conn, "select category_id, category_name from categories")) {
59\.     fprintf(stderr, "%s\n", mysql_error(conn));
60\.     exit(EXIT_FAILURE);                                                  // -->
61\.     }
62\.   res = mysql_use_result(conn);
63\.   do {
64\.     row = mysql_fetch_row(res);
65\.     if (row) {
66\.       int cat_id = 0;
67\.       sscanf(row[0], "%d", &cat_id);
68\.       cat_names[cat_id] = STR_new(row[1]);
69\.       }
70\.     } while (row);
71\.   mysql_free_result(res);
72\.   printf("\n 保存在内存中的分类列表:\n");
73\.   for (int k = 1; k s);
75\.     }
76.
77\.   //------- 列出书籍。
78\.   if (mysql_query(conn, "select * from books order by author, title")) {
79\.     fprintf(stderr, "%s\n", mysql_error(conn));
80\.     exit(EXIT_FAILURE);                                                  // -->
81\.     }
82\.   res = mysql_use_result(conn);
83\.   unsigned int n_cols = mysql_num_fields(res);
84.
85\.   // 使用列名作为标题。记住包含 category_id 的列，
86\.   // 但将标题打印为 "category"。
87\.   printf("\n 数据库中的书籍:\n");
88\.   int cat_col = -1;
89\.   int cat_col_found = 0;
90\.   do {
91\.     field = mysql_fetch_field(res);
92\.     if (field) {
93\.       if (!cat_col_found) cat_col++;
94\.       if (!strcmp(field->name, "category_id")) {
95\.         cat_col_found = 1;
96\.         printf("category\t");
97\.         }
98\.       else {
99\.         printf("%s\t", field->name);
100\.         }
101\.       }
102\.     } while (field);
103\.   printf("\n");
104.
105\.   // 获取从 "books" 表中选择的行。
106\.   do {
107\.     row = mysql_fetch_row(res);
108\.     if (row) {
109\.       for (int kol = 0; kol s);
117\.           }
118\.         }
119\.       printf("\n");
120\.       }
121\.     } while (row);
122\.   mysql_free_result(res);
123.
124\.   //------- 结束动态数组和字符串操作。
125\.   STR_dismantle;
126\.   DAR_dismantle;
127.
128\.   //------- 关闭连接
129\.   mysql_close(conn);
130.
131\.   return EXIT_SUCCESS;
132\.   } // main
清单 12-10.
一个使用 STR 和 DAR 工具的 MySQL 程序
```

第一个更新在第 40 到 48 行，这里获取了分类名称的最大长度。你需要它来初始化动态分配的字符串，以便安全地保存名称，避免长度不足的风险。

在第 5 和第 6 行包含了 `dar.h` 和 `str.h` 之后，在第 51 和 52 行设置两个环境，然后在第 125 和 126 行释放它们。请注意，你以相反的顺序释放它们（编译器强制你这样做）。

在第 55 行，你创建了一个指向 `Str` 指针的指针数组。你分配了比最大 `category_id` 多一个指针，因为数组索引从 `0` 开始，而 SQL 自增编号从 `1` 开始。

在第 58 到 71 行，你收集了所有分类，然后在第 73 到 75 行列出它们。你本可以使用简单的查询 `"select * from categories"`，但通过指定要检索的列及其顺序，即使将来有人移动了列的顺序或在中间添加了列（虽然这种情况不太可能，但值得注意），你也能确保第 `0` 列是 `category_id`，第 `1` 列是 `category_name`。

请注意，在第 68 行动态分配一个字符串并将分类名称保存到其中是多么容易。

第二次数据库连接已经变得多余。要在第 114 到 116 行将分类标识符替换为相应的名称，你只需将 `books` 行中的 `category_id` 转换为 `int`，然后使用它在动态数组 `cat_names` 中查找分类名称。

程序的输出如下：

```
最大分类: 3
分类长度: 70
保存在内存中的分类列表:
1: "SF"
3: "Thriller"
数据库中的书籍:
book_id  title                 author           ISBN               category
3        Foundation            Asimov, Isaac    978-0-586-01080-8  SF
1        The Complete Robot    Asimov, Isaac    978-0-586-05724-7  SF
2        Deliver Us From Evil  Baldacci, David  978-0-230-74679-4  Thriller
4        The Escape            Baldacci, David  978-1-4472-6016-5  Thriller
```

是的，我修改了书籍的排序：之前是按作者排序，现在改为按作者和书名排序。只打印了两个分类，因为清单 12-10 的第 74 行只打印了现有记录的分类名称，而当我执行这个程序时，清单 12-9 中的程序已经移除了非虚构类分类。

你可以在本章的代码中找到清单 12-10 中的程序，文件名为 `main_10.c`。



## SQLite

我在本章上一节中的所有示例均使用 MySQL 开发。使用像 MySQL 这样基于服务器的 DBMS 的一大优势是它支持标准 SQL。但缺点是你需要先安装它。此外，如果你交付一个程序，除非在目标系统上进行测试，否则你永远无法 100% 确定它能正常工作。也就是说，对于不需要复杂 SQL 功能且仅需支持自有程序的数据库，你可以使用像 SQLite（[`sqlite.org`](http://sqlite.org)）这样内嵌的、免费使用的 DBMS。你只需将 SQLite 库添加到你的程序中，就（几乎）可以开始使用了。

很久以前，我将动态网站的数据存储在 Firebird 数据库中。但我后来切换到了 MySQL，因为它是全球使用最广泛的数据库包。因此，你可以确信它非常稳定且文档齐全。

虽然你不需要安装服务器，但如果你想通过 CLI 与 SQLite 数据库交互，则需要下载并安装客户端程序 `sqlite3`，它相当于你在本章上一节中使用的 `mysql` CLI 客户端。

从 [`sqlite.org/download.html`](http://sqlite.org/download.html) 页面，你可以下载以下文件：

```
sqlite-amalgamation-3110100.zip
sqlite-tools-linux-x86-3110100.zip
sqlite-doc-3110100.zip
```

还有适用于 Windows 和 Mac 的预编译工具。

第一个压缩包包含四个文件，其中包括你需要链接到程序的 `sqlite3.c` 和 `sqlite3.h`。这些文件被称为“合并文件”，因为它们是将使用 SQLite 所需的所有文件合并在一起。编译和构建单个 SQLite 源码是一项非常困难的任务，而使用合并源码（正如我所做的那样！）可以避免这一麻烦。

你可以在工具压缩包中找到 CLI 客户端 `sqlite3`，以及其它实用工具 `sqldiff` 和 `sqlite3_analyzer`。将这些实用工具放在 `/usr/local/bin` 目录下，你就可以开始使用了。

你只有在 `gcc` 编译器和 `gcc` 链接器中都添加 `-pthread` 选项，才能编译和链接 `sqlite3.c`。正如我在第 11 章中解释的那样，`p` 代表 Posix，该选项对于允许并发访问数据库是必要的。如果你使用 Eclipse 作为开发环境，可以将 `-pthread` 添加到：

```
C/C++ Build -> Settings -> GCC C Compiler -> Command
```

和

```
C/C++ Build -> Settings -> GCC C Linker -> Command
```

但是，如果你对数据库的并发访问不感兴趣，除了告诉编译器和链接器它们需要处理多线程之外，你也可以只在编译器的命令中添加 `-DSQLITE_MUTEX_NOOP` 选项。

此时，如果一切对你来说和我一样顺利，你仍然会得到四个与动态加载扩展相关的编译“未定义引用”错误（`dlclose`、`dlerror`、`dlopen` 和 `dlsym`）。该错误信息告诉你，如果你想开发动态加载库（即微软术语中的 DLL），你需要链接一个允许你这样做的库（函数名开头的 `dl` 代表“动态链接”）。我承认我对在运行时加载扩展并不太感兴趣。首先，因为为 SQLite 开发 DLL 超出了本章（以及本书）的范围；其次，因为你也可以将扩展静态链接到应用程序中。因此，我没有去调查引用未解析的原因，而是在编译器的命令中添加了 `-DSQLITE_OMIT_LOAD_EXTENSION` 选项。`-D` 选项相当于在代码开头添加一个值为 `1` 的预处理器定义。例如，我添加的用于禁用共享库加载的选项等价于：

```
#define SQLITE_OMIT_LOAD_EXTENSION 1
```

这个定义的效果是告诉编译器，由于你不打算开发 DLL，因此不需要相关的库。结果，这个定义使得“未定义引用”错误消失了。

为 SQLite 数据库提供 CLI 的程序 `sqlite3` 支持清单 12-11 中所示的命令。

```
.backup [DB] FILE    备份数据库 DB（默认为 "main"）到 FILE
.bail on|off         遇到错误后停止。默认为 OFF
.binary on|off       打开或关闭二进制输出。默认为 OFF
.changes on|off      显示 SQL 更改的行数
.clone NEWDB         将数据从现有数据库克隆到 NEWDB
.databases           列出已附加数据库的名称和文件
.dbinfo [DB]         显示数据库的状态信息
.dump [TABLE] ...    以 SQL 文本格式转储数据库
                     如果指定了 TABLE，则仅转储与
                     LIKE 模式 TABLE 匹配的表。
.echo on|off         打开或关闭命令回显
.eqp on|off          启用或禁用自动 EXPLAIN QUERY PLAN
.exit                退出此程序
.explain [on|off]    打开或关闭适用于 EXPLAIN 的输出模式。
                     无参数时，打开 EXPLAIN。
.fullschema          显示模式以及 sqlite_stat 表的内容
.headers on|off      打开或关闭表头显示
.help                显示此消息
.import FILE TABLE   从 FILE 导入数据到 TABLE
.indexes [TABLE]     显示所有索引的名称
                     如果指定了 TABLE，则仅显示与
                     LIKE 模式 TABLE 匹配的表的索引。
.limit [LIMIT] [VAL] 显示或更改 SQLITE_LIMIT 的值
.load FILE [ENTRY]   加载扩展库
.log FILE|off        打开或关闭日志记录。FILE 可以是 stderr/stdout
.mode MODE [TABLE]   设置输出模式，其中 MODE 为以下之一：
                     ascii    列/行由 0x1F 和 0x1E 分隔
                     csv      逗号分隔值
                     column   左对齐列。（参见 .width）
                     html     HTML 代码
                     insert   针对 TABLE 的 SQL 插入语句
                     line     每行一个值
                     list     值由 .separator 字符串分隔
                     tabs     制表符分隔值
                     tcl      TCL 列表元素
.nullvalue STRING    使用 STRING 代替 NULL 值
.once FILENAME       仅将下一条 SQL 命令的输出发送到 FILENAME
.open [FILENAME]     关闭现有数据库并重新打开 FILENAME
.output [FILENAME]   将输出发送到 FILENAME 或 stdout
.print STRING...     打印字面量 STRING
.prompt MAIN CONTINUE 替换标准提示符
.quit                退出此程序
.read FILENAME       执行 FILENAME 中的 SQL
.restore [DB] FILE   从 FILE 恢复数据库 DB（默认为 "main"）的内容
.save FILE           将内存数据库写入 FILE
.scanstats on|off    打开或关闭 sqlite3_stmt_scanstatus() 指标
.schema [TABLE]      显示 CREATE 语句
                     如果指定了 TABLE，则仅显示与
                     LIKE 模式 TABLE 匹配的表。
.separator COL [ROW] 更改列分隔符，并可选择更改输出模式和 .import 的行分隔符
.shell CMD ARGS...   在系统 shell 中运行 CMD ARGS...
.show                显示各种设置的当前值
.stats on|off        打开或关闭统计信息
.system CMD ARGS...  在系统 shell 中运行 CMD ARGS...
.tables [TABLE]      列出表的名称
                     如果指定了 TABLE，则仅列出与
                     LIKE 模式 TABLE 匹配的表。
.timeout MS          尝试打开锁定表的时间为 MS 毫秒
.timer on|off        打开或关闭 SQL 计时器
.trace FILE|off      输出每条执行的 SQL 语句
.vfsinfo [AUX]       关于顶层 VFS 的信息
.vfsname [AUX]       打印 VFS 堆栈的名称
.width NUM1 NUM2 ... 为 "column" 模式设置列宽
                     负值为右对齐
清单 12-11.
SQLite3 命令
```



它们与清单 12-1 中针对 `mysql` 显示的命令截然不同，不是吗？无论如何，要执行 SQL 脚本，你需要使用命令 `.read`（代替 `mysql` 的 `source`）和 `.open`，后跟数据库文件名，这取代了 `mysql` 的 `use` 命令后跟数据库名称的用法。

`.open` 与 `use` 之间的差异，以及没有与 `mysql` 的 `connect` 等效的命令，反映了 SQLite 和 MySQL 将数据库保存到磁盘的不同方式。MySQL 是一个服务器，在访问任何数据库之前需要先连接，且所有数据库都保存在专用目录（`/var/lib/mysql`）中；而 SQLite 没有服务器，数据库可以位于不同的目录中。

SQLite 架构的另一个结果是，要删除一个数据库，你只需删除该文件即可。

### 从命令行使用 SQLite

SQLite 并未实现所有 SQL 功能。你可以通过访问 [`www2.sqlite.org/cvstrac/wiki?p=UnsupportedSql`](http://www2.sqlite.org/cvstrac/wiki%3Fp%3DUnsupportedSql) 来了解其限制。这些限制迫使你必须修改清单 12-5 中所示的 `library_create.sql` 脚本。针对 SQLite 修改后的脚本如清单 12-12 所示。

```
1\. .system rm library.db
2\. .open library.db
3\. create table categories (
4\.   category_id integer not null primary key autoincrement,
5\.   category_name varchar(70) not null
6\.   );
7\. create table books (
8\.   book_id integer not null primary key autoincrement,
9\.   title varchar(70) not null,
10\.   author varchar(70) not null,
11\.   ISBN varchar(17) not null default '',
12\.   category_id integer not null default ''
13\.   );
14\. create index category_id_key on categories (category_id);
15\. create index book_id_key on books (book_id);
16\. create index book_cat_key on books (category_id);
清单 12-12.
library_create_lite.sql
```

MySQL 的 `drop database library;` 变成了 `.system rm library.db`（清单 12-5 和 12-12 的第 1 行），而 `create database library;` 变成了 `.open library.db`（第 2 行）。这看起来很奇怪，不是吗？你怎么能在刚刚从文件系统中删除一个数据库后立即打开它呢？这是因为 `.open` 命令会在数据库文件存在时打开它，如果不存在则创建一个空文件。

根据文档，SQLite 仅支持整数主键的 `auto_increment`，而 `categories.category_id` 和 `books.book_id` 都属于这种情况。然而，当我尝试时，它报告了一个语法错误。于是我删除了这一行：

```
primary key (category_id)
```

并将：

```
category_id integer not null auto_increment unique,
```

改为：

```
category_id integer not null primary key auto_increment,
```

但它仍然报告语法错误。

然后（别问我为什么，因为我也不知道），我将 `auto_increment` 替换为 `autoincrement`（不带下划线），`sqlite3` 就接受了！

之后，出于好奇，我将主键声明移回单独一行，结果又出现了语法错误。我仍然认为 SQLite 是一个很棒的开源库，但请做好准备，你可能需要调整一些细节才能让它按你的需求工作。

`books.category_id` 必须匹配现有 `categories.category_id` 的约束已经消失，因为 SQLite 不强制执行 `foreign key` 规范。

请注意，我为所有没有 `not null` 约束的列添加了该约束。我还为 `books` 的两个列添加了默认值，这样你就可以插入没有 ISBN 或不想分类的书籍。

为了将脚本 `library_populate.sql` 适配到 SQLite，如清单 12-6 所示，你只需将 `use library;` 替换为 `.open library.db`。

顺便提一下，除了使用 `.read` 命令执行 SQL 脚本外，你还可以在启动 `sqlite3` 时通过将标准输入重定向到脚本来执行它们，如下面两个 shell 命令所示：

```
sqlite3 < library_create_lite.sql
sqlite3 < library_populate_lite.sql
```

顺便说一句，这就是为什么你应该将 `.open library.db` 作为 `library_populate_lite.sql` 的第一行。

尽管你也可以将其从脚本中移除，并使用以下命令代替：

```
sqlite3 library.db < library_populate_lite.sql
```

请注意，`mysql` 命令必须以分号结尾，而如果你将分号附加到 `sqlite3` 的点命令后，则会得到语法错误。

在探讨如何从 C 程序访问 SQLite 数据库之前，最后一点是：当你更新某些内容时，SQLite 会锁定整个表。这意味着如果两个程序同时修改一个表，即使它们修改的是不同的行，其中一个也必须等待。



### 在 C 语言中使用 SQLite

清单 12-13 展示了一个程序，它使用 SQLite 完成的操作与清单 12-8 中使用 MySQL 完成的操作大致相同，唯一的区别在于它列出了类别，而不是简单地列出表名。

```
1\. #include 
2\. #include 
3\. #include "sqlite3.h"
4.
5\. static int callback(void *x, int nc, char **values, char **names);
6\. static int callback_head(void *x, int nc, char **values, char **names);
7.
8\. //------------------------------------------------------------------------ main
9\. int main(int argc, char *argv[]) {
10\.   sqlite3 *db = NULL;
11\.   char *errmsg = NULL;
12\.   int ret;
13.
14\.   //------- 连接到数据库。
15\.   ret = sqlite3_open_v2("library.db", &db, SQLITE_OPEN_READWRITE, NULL);
16\.   if (ret != SQLITE_OK) {
17\.     fprintf(stderr, "无法打开数据库: %s\n", sqlite3_errmsg(db));
18\.     if (db) sqlite3_close(db);
19\.     return(EXIT_FAILURE);                                                // -->
20\.     }
21.
22\.   //------- 列出类别
23\.   printf("\n 类别:\n");
24.
25\.   // 首先打印列名。
26\.   ret = sqlite3_exec(db,
27\.       "select * from categories limit 1", callback_head, 0, &errmsg);
28\.   if (ret != SQLITE_OK) {
29\.     fprintf(stderr, "c1: SQL 错误: %s\n", errmsg);
30\.     sqlite3_free(errmsg);
31\.     }
32.
33\.   // 然后打印类别记录。
34\.   ret = sqlite3_exec(db, "select * from categories", callback, 0, &errmsg);
35\.   if (ret != SQLITE_OK) {
36\.     fprintf(stderr, "c2: SQL 错误: %s\n", errmsg);
37\.     if (db) sqlite3_close(db);
38\.     return(EXIT_FAILURE);                                                // -->
39\.     }
40.
41\.   //------- 列出书籍。
42\.   printf("\n 书籍:\n");
43.
44\.   // 首先打印列名。
45\.   ret = sqlite3_exec(db,
46\.       "select * from books limit 1", callback_head, 0, &errmsg);
47\.   if (ret != SQLITE_OK) {
48\.     fprintf(stderr, "b1: SQL 错误: %s\n", errmsg);
49\.     sqlite3_free(errmsg);
50\.     }
51.
52\.   // 然后打印书籍记录。
53\.   ret = sqlite3_exec(db,
54\.       "select * from books order by author, title", callback, 0, &errmsg);
55\.   if (ret != SQLITE_OK) {
56\.     fprintf(stderr, "b2: SQL 错误: %s\n", errmsg);
57\.     if (db) sqlite3_close(db);
58\.     return(EXIT_FAILURE);                                                // -->
59\.     }
60.
61\.   //------- 关闭数据库。
62\.   sqlite3_close(db);
63.
64\.     return EXIT_SUCCESS;
65\.   } // main
66.
67\. //-------------------------------------------------------------------- callback
68\. static int callback(void *x, int nc, char **values, char **names) {
69\.   for(int k = 0; k < nc; k++) printf("%s\t", values[k] ? values[k] : "NULL");
70\.   printf("\n");
71\.   return 0;
72\.   } // callback
73.
74\. //--------------------------------------------------------------- callback_head
75\. static int callback_head(void *x, int nc, char **values, char **names) {
76\.   for(int k = 0; k < nc; k++) printf("%s\t", names[k]);
77\.   printf("\n");
78\.   return 0;
79\.   } // callback_head
清单 12-13.
一个使用 SQLite 的程序
```

在第 15 行，当你打开数据库时，无需引用任何服务器、用户或密码。你也可以使用 `sqlite3_open()` 代替 `sqlite3_open_v2()`。如果那样做，调用将会是：

```
ret = sqlite3_open("library.db", &db);
```

但是，数据库打开函数的第二个版本允许你在第三个参数中指定如何打开数据库文件，这很有用。首先，如果你只想检查现有数据，你可能希望指定标志 `SQLITE_OPEN_READONLY`。此外，`sqlite3_open()` 的行为类似于 CLI 程序 `sqlite`：如果它没有找到你作为第一个参数指定的数据库文件，它会创建一个空文件。换句话说，`sqlite3_open()` 永远不会失败。使用 `sqlite3_open_v2()` 和选项 `SQLITE_OPEN_READWRITE`，如果数据库文件不存在，你将收到一条错误消息。

`sqlite3_open_v2()` 的第四个参数允许你指定一个虚拟文件系统模块来替代默认模块。实际上，它允许你在 SQLite 核心和底层操作系统之间定义不同的接口。我的建议是：将其设置为 `NULL` 以使用默认设置，然后继续。如果你真的对此感到好奇，可以查看 [`www.sqlite.org/c3ref/vfs.html`](https://www.sqlite.org/c3ref/vfs.html)。

用于访问数据的 SQLite 函数是 `sqlite3_exec()`。使用 MySQL 时，你通过调用 `mysql_use_result()` 在 `MYSQL_RES` 类型的结构中获取查询结果，而使用 SQLite 时，你使用回调函数来实现此目的。例如，在清单 12-13 的第 26 行，第三个参数是函数 `callback_head()`。

指定的回调函数会为结果的每一行调用。它的第一个参数是一个指向 `void` 的指针，传递的是你作为 `sqlite_exec()` 的第四个参数传入的内容，而其余三个参数分别提供列数、列的值以及列的名称。

请注意，`callback_head()` 和 `callback()` 之间的唯一区别是前者打印列名，而后者打印列值。将它们合并成一个函数会很好。但要做到这一点，你需要合并后的函数能够区分结果的第一行和后续行。只有这样，你才能在打印第一行之前打印列名。你可以通过设置一个简单的算法来实现，如下例所示：

```
static int first_row = 1;
if (first_row) { 打印列名 }
else  { 打印列值 }
first_row = 0;
```

静态变量 `first_row` 使得回调函数不可重入，但只要你不从同一程序的两个独立线程中调用同一个回调函数，一切都会正常工作。要发生这种情况，你需要分叉你的进程，并在两个线程中都使用同一个回调函数执行 SQL 查询。

合并后的 `callback()` 可能如下所示：

```
static int callback(void *x, int nc, char **values, char **names) {
static int first_row = 1;
if (first_row) {
for(int k = 0; k < nc; k++) printf("%s\t", names[k] ? names[k] : "NULL");
printf("\n");
}
first_row = 0;
for(int k = 0; k < nc; k++) printf("%s\t", values[k] ? values[k] : "NULL");
printf("\n");
return 0;
}
```

使用新的合并回调函数，你可以从清单 12-13 中删除第 24 到 33 行以及第 43 到 52 行，从而消除两次数据库查询。

但是等一下！这行不通，因为在打印完类别后，`first_row` 仍然设置为 `0`，导致 `books` 表的列名不会被打印！

这给了你一个使用回调函数第一个参数的机会：你可以用它来在调用程序中定义 `first_row`（而不是在回调函数内部），并将它的地址传递给回调函数。然后，你可以在调用程序中轻松地在两次查询之间重置它。以下是新的、改进后的回调函数：

```
static int callback(void *x, int nc, char **values, char **names) {
int *first_row_p = x;
if (*first_row_p) {
for(int k = 0; k < nc; k++) printf("%s\t", names[k] ? names[k] : "NULL");
printf("\n");
}
*first_row_p = 0;
for(int k = 0; k < nc; k++) printf("%s\t", values[k] ? values[k] : "NULL");
printf("\n");
return 0;
}
```



你可以将 `static first_row` 变量保持为程序的全局变量，只需将其移出函数和 `main` 即可。但这样一来，你就无法展示如何使用第一个回调参数了，不是吗？

纯粹为了趣味性，你也可以合并查询以减少程序中的重复代码。最终结果如代码清单 12-14 所示。

```
1\. #include 
2\. #include 
3\. #include "sqlite3.h"
4.
5\. static int callback(void *x, int nc, char **values, char **names);
6.
7\. //------------------------------------------------------------------------ main
8\. int main(int argc, char *argv[]) {
9\.   sqlite3 *db = NULL;
10\.   char *errmsg = NULL;
11\.   int ret;
12.
13\.   //------- 连接数据库。
14\.   ret = sqlite3_open_v2("library.db", &db, SQLITE_OPEN_READWRITE, NULL);
15\.   if (ret != SQLITE_OK) {
16\.     fprintf(stderr, "无法打开数据库: %s\n", sqlite3_errmsg(db));
17\.     if (db) sqlite3_close(db);
18\.     return(EXIT_FAILURE);                                                // -->
19\.     }
20.
21\.   //------- 列出分类和书籍
22\.   char *title[] = { "分类", "书籍" };
23\.   char *query[] = {
24\.       "select * from categories",
25\.       "select * from books order by author, title"
26\.       };
27\.   for (int k = 0; k 
35\.       }
36\.     }
37.
38\.   //------- 关闭数据库。
39\.   sqlite3_close(db);
40.
41\.     return EXIT_SUCCESS;
42\.   } // main
43.
44\. //-------------------------------------------------------------------- callback
45\. static int callback(void *x, int nc, char **values, char **names) {
46\.   int *first_row_p = x;
47\.   if (*first_row_p) {
48\.     for(int k = 0; k < nc; k++) printf("%s\t", names[k] ? names[k] : "NULL");
49\.     printf("\n");
50\.     }
51\.   *first_row_p = 0;
52\.   for(int k = 0; k < nc; k++) printf("%s\t", values[k] ? values[k] : "NULL");
53\.   printf("\n");
54\.   return 0;
55\.   } // callback
代码清单 12-14.
一个更简洁的 SQLite 程序
```

相当紧凑，而且依然清晰。

### 使用动态字符串和数组

作为练习，我们现在将使用 SQLite 实现代码清单 12-10 中 MySQL 程序的功能。这也将向你展示如何在回调函数中使用动态字符串和数组。完整程序如代码清单 12-15 所示。

```
1\. #include 
2\. #include 
3\. #include 
4\. #include "sqlite3.h"
5\. #include "dar.h"
6\. #include "str.h"
7.
8\. #define ERR_CHK(mess) if (ret != SQLITE_OK) {               \
9\.     fprintf(stderr, "%s: SQL 错误 - %s\n", mess, errmsg);  \
10\.     if (db) sqlite3_close(db);                              \
11\.     return(EXIT_FAILURE);                                   \
12\.     }
13.
14\. typedef struct book_t {
15\.   Str **cat_names;
16\.   int first_row;
17\.   } book_t;
18.
19\. typedef struct cat_t {
20\.   Str **cat_names;
21\.   Str **str_stack_p;
22\.   } cat_t;
23.
24\. static int callback_book(void *book, int nc, char **values, char **names);
25\. static int callback_cat(void *cat, int nc, char **values, char **names);
26\. static int save_col_0(void *col0, int nc, char **values, char **names);
27.
28\. //------------------------------------------------------------------------ main
29\. int main(int argc, char *argv[]) {
30\.   sqlite3 *db = NULL;
31\.   char *query = NULL;
32\.   char *errmsg = NULL;
33\.   int ret;
34.
35\.   //------- 连接数据库。
36\.   ret = sqlite3_open_v2("library.db", &db, SQLITE_OPEN_READWRITE, NULL);
37\.   if (ret != SQLITE_OK) {
38\.     fprintf(stderr, "无法打开数据库: %s\n", sqlite3_errmsg(db));
39\.     if (db) sqlite3_close(db);
40\.     return(EXIT_FAILURE);                                                // -->
41\.     }
42.
43\.   //------- 查找最大分类 ID。
44\.   int max_cat = 0;
45\.   query = "select max(category_id) from categories";
46\.   ret = sqlite3_exec(db, query, save_col_0, &max_cat, &errmsg);
47\.   ERR_CHK("max_cat");                                                    // -->
48\.   printf("最大分类: %d\n", max_cat);
49.
50\.   //------- 确定每个分类名称所需的字符数。
51\.   int n_chars = 0;
52\.   query = "select max(length(category_name)) from categories";
53\.   ret = sqlite3_exec(db, query, save_col_0, &n_chars, &errmsg);
54\.   ERR_CHK("n_chars");                                                    // -->
55\.   printf("最大分类长度: %d\n", n_chars);
56.
57\.   //------- 开始动态数组和字符串操作
58\.   DAR_setup;
59\.   STR_setup;
60.
61\.   //------- 创建一个字符串指针数组（+1 是因为 SQL 从 1 开始计数）。
62\.   Str **cat_names = DAR_new((Str *)0, max_cat + 1);
63.
64\.   //------- 列出分类并保存其名称
65\.   printf("\n 分类:\ncategory_id\tcategory_name\n");
66\.   query = "select category_id, category_name from categories";
67\.   cat_t cat;
68\.   cat.cat_names = cat_names;
69\.   cat.str_stack_p = &str_stack;
70\.   ret = sqlite3_exec(db, query, callback_cat, &cat, &errmsg);
71\.   ERR_CHK("分类");                                                       // -->
72.
73\.   //------- 列出书籍
74\.   printf("\n 书籍:\n");
75\.   book_t book;
76\.   book.cat_names = cat_names;
77\.   book.first_row = 1;
78\.   query = "select * from books order by author, title";
79\.   ret = sqlite3_exec(db, query, callback_book, &book, &errmsg);
80\.   ERR_CHK("书籍");                                                       // -->
81.
82\.   //------- 结束动态数组和字符串操作。
83\.   STR_dismantle;
84\.   DAR_dismantle;
85.
86\.   //------- 关闭数据库。
87\.   sqlite3_close(db);
88.
89\.   return EXIT_SUCCESS;
90\.   } // main
91.
92\. //--------------------------------------------------------------- callback_book
93\. static int callback_book(void *book, int nc, char **values, char **names) {
94\.   book_t *book_p = book;
95\.   Str **cat_names = book_p->cat_names;
96\.   if (book_p->first_row) {
97\.     for(int k = 0; k first_row = 0;
104\.   for(int k = 0; k s);
110\.         }
111\.       else {
112\.         printf("%s\t", values[k]);
113\.         }
114\.       }
115\.     else {
116\.       printf("-\t");
117\.       }
118\.     }
119\.   printf("\n");
120\.   return 0;
121\.   } // callback_book
122.
123\. //---------------------------------------------------------------- callback_cat
124\. static int callback_cat(void *cat, int nc, char **values, char **names) {
125\.   cat_t *cat_p = cat;
126\.   int cat_id = 0;
127\.   sscanf(values[0], "%d", &cat_id);
128\.   cat_p->cat_names[cat_id] = str_new(cat_p->str_stack_p, 0, values[1], '\0');
129\.   printf("%s\t%s\n", values[0], values[1]);
130\.   return 0;
131\.   } // callback_cat
132.
133\. //------------------------------------------------------------------ save_col_0
134\. static int save_col_0(void *col0, int nc, char **values, char **names) {
135\.   int *first_val_p = col0;
136\.   sscanf(values[0], "%d", first_val_p);
137\.   return 0;
138\.   } // save_col_0
代码清单 12-15.
一个使用 STR 和 DAR 工具类的 SQLite 程序
```



如果你查看使用 MySQL 的等效程序（清单 12-10）以及使用 SQLite 的先前版本程序（清单 12-14），其工作原理应该相当清晰。这里仅需提及几点。

局部宏 `ERR_CHECK()`（见清单 12-15 第 8 至 12 行）“隐藏”了需要重复多次的代码，使主程序更易于阅读。

`book_t` 和 `cat_t` 这两种类型将回调函数 `callback_book()` 和 `callback_cat()` 所需的数据整合在一起，这样你就可以将指向这些类型变量的指针作为 `sqlite3_exec()` 的第四个参数传递。

在清单 12-10 所示的 MySQL 程序中，你确定了类别名称的最大可能长度（第 40 至 48 行），而在 SQLite 程序中，你更进一步，确定了数据库中现有类别名称的最大长度（清单 12-15 第 51 至 54 行）。这使得有必要执行一个查询来检查 `categories` 表的所有行，但这是一个很好的查询示例，也许有一天你会觉得它有用。你是否意识到你实际上并不需要知道类别长度？由于你使用 `str.c` 包将类别名称存储在动态字符串中，每个分配的字符串总是根据需要具有相应的长度。

第 65 至 71 行打印了 `categories` 表的 `category_id` 和 `category_name` 两列。`categories` 表中没有其他列，但如果有，程序会忽略它们。请注意，在第 66 行的查询中，你不仅指定了感兴趣的两列，还指定了查询应返回它们的顺序。

如果你查看 `callback_cat()`（第 124 至 131 行），你会发现你使用每行的类别 ID 来索引动态数组 `cat_p->cat_names` 中的元素，在该元素中存储了包含类别名称的新分配字符串的地址。

结构体 `cat_t` 的组件 `str_stack_p` 是必需的，以便让你创建一个新的动态字符串，但通过函数 `str_new()` 而不是 `STR_new()`，因为宏不允许你指定栈地址。

第 74 至 80 行列出的书籍很简单，因为逻辑在 `callback_book()` 中。变量 `first_row` 让你在第一行之前打印列名，现在已成为 `book_t` 结构体的一个组件。

对所有列定义添加 `not null` 约束（见清单 12-12 中所示的 `library_create_lite.sql`）意味着回调函数不需要检查 `NULL`。相反，`callback_book()` 检查长度为 `0` 的字段（第 105 行），因为空字符串是 `ISBN` 和 `category_id` 列的默认值。

清单 12-15 中程序的输出如清单 12-16 所示。

```
Maximum category: 3
Maximum category length: 11
Categories:
category_id  category_name
1            SF
2            Non-fiction
3            Thriller
Books:
book_id  title                 author           ISBN               category
3        Foundation            Asimov, Isaac    978-0-586-01080-8  SF
1        The Complete Robot    Asimov, Isaac    978-0-586-05724-7  SF
2        Deliver Us From Evil  Baldacci, David  978-0-230-74679-4  Thriller
4        The Escape            Baldacci, David  978-1-4472-6016-5  Thriller
5        De Bello Gallico      Caesar, Julius   -                  Non-fiction
清单 12-16.
使用 STR 和 DAR 工具的 SQLite 程序——输出
```

我手动插入了最后一本书（即使用 CLI 客户端 `sqlite3`），以检查默认字段的正确列出。以下是我使用的命令：

```
insert into books (author, title, category_id) values
('Caesar, Julius', 'De Bello Gallico', 2);
```

你将在本章源代码的 `main_15.c` 文件中找到清单 12-15 所示的程序。

## 总结

在本章中，你学习了如何通过 C API 访问数据库。你看到了使用 MySQL Community Server 和嵌入式 SQLite 库的示例。这也让你有机会在实际场景中使用第 6 章和第 7 章中描述的动态字符串和数组库。

访问其他 DBMS（如 PostgreSQL 和 Oracle）会有所不同，但在概念上并无差异。使用过 MySQL 和 SQLite 将使熟悉其他环境变得更容易。

