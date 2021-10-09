## Explanation 

- The Cloud Business Suite is all about entities and their relations to each other. As our first project we will be creating a system a country could use to organize the testing and vaccination process for the new Coronavirus.
- The first thing we will do is create a pure entity.

## Step 1: Create a table in the database for the entity:
```
mariadb -uroot -p mysql < /home/hfs/public_html/db/mariadb.sql
mariadb -uroot -p mysql < /home/hfs/public_html/db/createUser.sql
mariadb -uroot -p sarscov2t < /home/hfs/public_html/db/hfs-2.sql

mariadb -uroot -p
USE sarscov2t;
CREATE TABLE `District` (
  `ID` int(11) NOT NULL AUTO_INCREMENT,
  `Station` varchar(255) DEFAULT NULL,
  `TLD` enum('ar') NOT NULL DEFAULT 'ar',
  PRIMARY KEY (`ID`),
  UNIQUE KEY `IDX` (`District`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8; 
```

## Step 2: Add a navigation item in the sidebar using naviElements.html:
```
nano ~/public_html/naviElements.html

```
Insert the following lines
```
<ul>
<li>
<a href="<?php echo $candyURL['District']?>">District</a>
</li>
</ul>
```
## Step 3: Add a navigation item in continueHere.prj:

```
nano ~/public_html/continueHere.prj
```
Insert the following line under`_eCandy = array(`:
```
"District"=>"0",

```
And insert the following line under `$candyURL = array(`:
```
"District"=>"mn.php?mn=pe&a=District&u=Test-District",
```

## Step 4: Since we created the table using an "enum" field, we need to declare it in our select.prj as well:


```
nano ~/public_html/select.prj
```
Insert the following lines under `$enumListe=array (`:
```
 "District"=>"ar",// tld
```

We should now be able to see the newly created entity and menu item in our browser at [http://localhost/~hfs/](http://localhost/~hfs/)
