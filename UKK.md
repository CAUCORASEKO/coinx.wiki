# UKK (Usein kysytyt kysymykset)

## Yleiset kysymykset
### Mikä on CoinX?
CoinX on Django-pohjainen sovellus, joka automatisoi kaupankäyntiä ja hallitsee kryptovaluuttamaksuja Binance- ja CoinPayments-API-integraatioiden avulla.

### Kuka voi käyttää CoinX:ää?
CoinX on suunnattu sekä yksittäisille käyttäjille että ylläpitäjille. Käyttäjät voivat hallita API-avaimiaan, tarkastella saldojaan ja maksaa tilauksista. Ylläpitäjät voivat hallita käyttäjätilejä ja tilauksia.

---

## Käyttäjäkysymykset
### Miten luon tilin?
1. Siirry [rekisteröintisivulle](./FI/Käyttäjäopas#tilin-luominen).
2. Täytä henkilötietosi, mukaan lukien API-avaimet.
3. Vahvista sähköpostiosoitteesi.

### Olen unohtanut salasanani. Mitä teen?
- Käytä "Unohtuiko salasana" -linkkiä [kirjautumissivulla](./FI/Käyttäjäopas#kirjautuminen) palauttaaksesi salasanasi.

### Miten voin päivittää API-avaimeni?
1. Siirry [API-avainten päivityssivulle](./FI/Käyttäjäopas#api-avainten-hallinta).
2. Syötä uudet API-avaimet ja tallenna.

### Miksi minun on annettava API-avaimet?
API-avaimet ovat tarpeen Binance-kaupankäyntidatan, kuten tilisaldojen ja avoimien tilausten, hakemiseen. API-avaimet salataan turvallisuuden takaamiseksi.

---

## Maksuihin liittyvät kysymykset
### Miten teen maksun?
1. Valitse tilaussuunnitelma [maksusivulla](./FI/Käyttäjäopas#maksut).
2. Seuraa ohjeita ja lähetä tarkka summa ilmoitettuun osoitteeseen.

### Mitä tapahtuu, jos lähetän väärän summan?
Jos summa on virheellinen, maksua ei ehkä käsitellä. Ota yhteyttä tukeen saadaksesi apua.

### Kuinka kauan maksun vahvistaminen kestää?
Maksun vahvistusaika riippuu kryptovaluuttaverkosta. Yleensä vahvistus kestää muutaman minuutin, mutta joissain verkoissa voi kestää kauemmin.

### Mikä on memo, ja miksi sitä tarvitaan?
Memo on lisätieto, joka vaaditaan tietyissä kryptovaluuttaverkoissa (esim. BNB). Memon puuttuminen voi johtaa varojen katoamiseen.

---

## Teknisiä kysymyksiä
### Kuinka turvallisia tietoni ovat?
- API-avaimet salataan `cryptography.fernet`-kirjastolla.
- Kaikki arkaluonteiset toiminnot suojataan HTTPS:llä.
- Käyttöoikeudet rajoitetaan Djangon sisäänrakennetuilla koristelijoilla.

### Mitä tapahtuu, jos Binance-API ei ole käytettävissä?
Hallintapaneelissa näytetään viesti, ettei tietoja voitu hakea. Tarkista API-avaimesi ja yritä uudelleen myöhemmin.

### Miten ylläpitäjät hallitsevat käyttäjätilejä?
Ylläpitäjät voivat aktivoida/deaktivoida tilejä ja poistaa käyttäjiä ylläpitopaneelista.

---

## Tukeen liittyvät kysymykset
### Keneen voin ottaa yhteyttä saadakseni apua?
Jos kohtaat ongelmia, ota yhteyttä rekisteröitymisen yhteydessä annettuun tukisähköpostiin tai ylläpitäjään suoraan.

