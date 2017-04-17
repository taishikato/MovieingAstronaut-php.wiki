**`users`テーブル**

|カラム名|型|
|----|---|
|id  | |
|username||
|email| |
|profile_img| |
|token_facebook| |
|created| datetime |
|modified| datetime |

```
CREATE TABLE `filmstar`.`users` ( `id` INT NOT NULL AUTO_INCREMENT , `username` VARCHAR(255) NOT NULL , `email` VARCHAR(255) NOT NULL , `profile_img` VARCHAR(255) NOT NULL , `token_facebook` VARCHAR(255) NOT NULL , `created` DATETIME NOT NULL , `modified` DATETIME NOT NULL , PRIMARY KEY (`id`)) ENGINE = InnoDB;
```
