<h1>SQL KOMENNOT JA YHTEYDET</<h1>

<h2>Pääavain ja Viiteavain</h2>

Foreign key

viiteavainta=foreign keyta käytetään kun halutaan linkittää kaksi taulukkoa yhteen.
jos foreign key tyyppisestä taulukosta löytyy tietoa, tarkoittaa se myös sitä
että taulukko jossa viitattiin foreign key tyyppiseen taulukkoon löytyy tiedot myös ensimmäisestä parent taulukosta.
Foreign key estää vääränlaisen tiedon tallentamisen sql tietokannassa.

Primary key=pääavain jolla viitataan uniikkiin arvoon, tarkoittaa siis että
tätä arvoa ei voi olla kahta samanlaista.

Esimerkki:
~~~~Sql
CREATE TABLE student (
username VARCHAR(30) PRIMARY KEY NOT NULL,
password VARCHAR(255) /* max raja hashaus algoritmin takia */
email VARCHAR(30) NOT NULL,
user_id VARCHAR(255),
FOREIGN KEY (user_id) REFERENCES user_info(user_id)
);
~~~~Sql

poistaa kaikki taulukon tiedot


DROP TABLE table_name;

Valitsee taulukon tiedot
~~~~Sql
SELECT column1,column2 FROM table_name;
~~~~
Miten päivitetään taulukon tietoja scriptillä:
~~~~Sql
UPDATE 'tablename' SET 'columnname' = 'example_username555' WHERE 'tablename'; 
~~~~
- UPDATE 'Taulukon nimi'
- SET 'sarakkeennimi'
Tämän jälkeen kirjoitetaan oikeanlaisessa muodossa data tyypille tieto jonka jälkeen valitaan WHERE komennolla taulukon nimi

Tietojen tuominen tietyssä järjestyksessä. Tiedot tuodaan aakkosjärjestyksessä tai suuruus järjestyksessä.
~~~~Sql
SELECT * FROM 'player_info' ORDER BY 'email';
~~~~


INNER JOIN

Linkitetään taulukon sarakkeen tiedot.
Jos tieto on sama kuin toisessa taulussa niin scripti on tällöin onnistunut ja tiedot näytetään ruudulla.

~~~~Sql
SELECT users.user_id
FROM users
INNER JOIN user_info
ON user_info.user_id = user_info.user_info;
~~~~



