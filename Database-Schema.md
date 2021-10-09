![](https://imgur.com/lB5I7Ri.png)

## **Schema**

**SONGS**
|PK|name|imgUrl|artistId|url|createdAt|

**COMMENTS**
|PK|userId|songId|content|createdAt|

**SONGS** --(1:many relationship through _songId_)--> **COMMENTS**

**USERS** --(1:many relationship through _artistId_)--> **SONGS**

**Comments** --(1:1 relationship through _userId_)--> **USERS**