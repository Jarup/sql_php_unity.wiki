<h1>SQL KOMENNOT JA YHTEYDET</<h1>

<h2>Pääavain ja Viiteavain</h2>

Foreign key

viiteavainta=foreign keyta käytetään kun halutaan linkittää kaksi taulukkoa yhteen.
jos foreign key tyyppisestä taulukosta löytyy tietoa, tarkoittaa se myös sitä
että taulukko jossa viitattiin foreign key tyyppiseen taulukkoon löytyy tiedot myös ensimmäisestä parent taulukosta.
Foreign key estää vääränlaisen tiedon tallentamisen sql tietokannassa.

Primary key=pääavain jolla viitataan uniikkiin arvoon, tarkoittaa siis että
tätä arvoa ei voi olla kahta samanlaista.
Se ei saa olla myöskään tyhjä taulukkoon tietoja syöttäessä siis NULL.

Esimerkki: scriptin lopussa luodaan FOREIGN KEY avain user_id:lle jonka jälkeen kerrotaan sen viittaavan user_infossa user_id:seen.
user_info pitää olla olemassa ennen taulukon tekoa jossa viiteavain on.
~~~~sql
CREATE TABLE users (
username VARCHAR(30) PRIMARY KEY NOT NULL,
password VARCHAR(255) /* max raja hashaus algoritmin takia */
email VARCHAR(30) NOT NULL,
user_id VARCHAR(255),
user_id FOREIGN KEY REFERENCES user_info(user_id)
);
~~~~


Valitsee taulukon tiedot
~~~~sql
SELECT column1,column2 FROM table_name;
~~~~
Miten päivitetään taulukon olemassa olevia tietoja
~~~~sql
UPDATE 'tablename' SET 'columnname' = 'example_username555' WHERE 'tablename'; 
~~~~

Tietojen tuominen tietyssä järjestyksessä. Tiedot tuodaan aakkosjärjestyksessä tai suuruus järjestyksessä ORDER BY komennolla.
~~~~sql
SELECT * FROM 'player_info' ORDER BY 'email';
~~~~


INNER JOIN

Linkitetään taulukon sarakkeen tiedot.
Jos tieto on sama kuin toisessa taulussa niin scripti on tällöin onnistunut ja tiedot näytetään ruudulla.

~~~~sql
SELECT users.user_id
FROM users
INNER JOIN user_info
ON user_info.user_id = user_info.user_info;
~~~~


poistaa koko taulukon
~~~~sql
DROP TABLE table_name;
~~~~

poistaa taulukon tiedot

~~~~sql
TRUNCATE TABLE table_name;
~~~~

samat funktiot löytyvät myös phpadminista suoraan.