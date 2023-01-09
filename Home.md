### ID Checker 
Ez lenne a félév végi csoportos projektünk


## Verziózás
A program 1.0-s verziója elkészült.

## Funkciók
Adatbázis létrehozása

Adatbázis feltöltése adatokkal

Adatok törlése



## CreateUserPage
.xd fájlként a repository-ban megtalálható

## User
(adott user felépítése, tulajdonságai,  konstruktorai)
Tulajdonságai/felépítése:
-int ID
-String name
-String username
-String password
-String email
-Date birthDate
-String birthplace
-Sex sex;
-boolean active
-boolean isMom
-String GirlName
-Nationality nationality

Konstruktorai:

-User(String name, String username, String password, String email, Date birthDate, String birthplace, String sex, boolean active, boolean isMom, String girlName, String nationality)

-User(int id, String name, String username, String password, String email, Date birthDate, String birthplace, Sex sex, boolean active, boolean isMom, String girlName, Nationality nationality)

Az ER diagramm megtalálható a repository-ban.


## Tesztek
Az összes teszt megtalálható a repository-ban az src/main/test/Postman mappában, de lentebb is megtekinthetőek.
![](https://raw.githubusercontent.com/Chaturbate-Team/IDC-Checker/master/src/main/test/Postman/Postman1.jpg)

Endpoint neve: get/userbyidc<br/>
Bemenő paraméter: nincs<br/>
Ha sikeres a fentebb látható jön vissza<br/>
Ha sikertelen bad request<br/>


![](https://raw.githubusercontent.com/Chaturbate-Team/IDC-Checker/master/src/main/test/Postman/Postman2.jpg)

Endpoint neve: get/idcards<br/>
Bemenő paraméter: nincs<br/>
Ha sikeres a fentebb látható jön vissza<br/>
Ha sikertelen bad request<br/>


![](https://raw.githubusercontent.com/Chaturbate-Team/IDC-Checker/master/src/main/test/Postman/Postman3.jpg)

Endpoint neve: get/users<br/>
Bemenő paraméter: nincs<br/>
Ha sikeres a fentebb látható jön vissza<br/>
Ha sikertelen bad request<br/>


![](https://raw.githubusercontent.com/Chaturbate-Team/IDC-Checker/master/src/main/test/Postman/Postman4.jpg)

Endpoint neve: delete/user<br/>
Bemenő paraméter: UserId<br/>
Ha sikeres a fentebb látható jön vissza<br/>
Ha sikertelen bad request<br/>


![](https://raw.githubusercontent.com/Chaturbate-Team/IDC-Checker/master/src/main/test/Postman/Postman5.jpg)

Endpoint neve: get/users<br/>
Bemenő paraméter: nincs<br/>
Ha sikeres a fentebb látható jön vissza<br/>
Ha sikertelen bad request<br/>


## Átlagos válaszidő és szórás
Átlagos válaszidő: 42 ms <br/>
Szórás: 32

