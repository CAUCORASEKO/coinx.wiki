# Welcome to the CoinX Wiki!

## Choose your language | Valitse kielesi
- [English Documentation](./EN/Home)
- [Suomenkielinen dokumentaatio](./FI/Etusivu)

2. Rakenteen jakaminen kielten mukaan

Englanninkielinen polku:

    EN/Home: Projektin yleiskatsaus englanniksi.
    EN/User-Guide: Käyttäjäopas englanniksi.
    EN/Technical-Documentation: Tekninen dokumentaatio englanniksi.
    EN/Integrations: Integraatiot englanniksi.
    EN/FAQ: Usein kysytyt kysymykset englanniksi.

Suomenkielinen polku:

    FI/Etusivu: Projektin yleiskatsaus suomeksi.
    FI/Käyttäjäopas: Käyttäjäopas suomeksi.
    FI/Tekninen-dokumentaatio: Tekninen dokumentaatio suomeksi.
    FI/Integraatiot: Integraatiot suomeksi.
    FI/UKK: Usein kysytyt kysymykset suomeksi.


Esimerkkisisältö molemmilla kielillä
Etusivu

Englanti:

# Welcome to the CoinX Wiki!

## About CoinX
CoinX is a Django-based application designed to manage users, subscriptions, and cryptocurrency payments. Key features include:
- **User Management**: Registration, login, and API key management.
- **Subscription Plans**: Monthly, quarterly, and yearly plans.
- **Payments**: Cryptocurrency payments via CoinPayments integration.
- **Integrations**: Binance API for real-time trading data and CoinPayments API for transactions.
- **Admin Panel**: User management tools for administrators.

## Key Sections
- [User Guide](./EN/User-Guide)
- [Technical Documentation](./EN/Technical-Documentation)
- [Integrations](./EN/Integrations)
- [FAQ](./EN/FAQ)

Suomi:

# Tervetuloa CoinX-dokumentaatioon!

## CoinX-projektista
CoinX on Django-pohjainen sovellus, joka hallitsee käyttäjiä, tilauksia ja kryptovaluuttamaksuja. Tärkeimmät ominaisuudet:
- **Käyttäjien hallinta**: Rekisteröinti, kirjautuminen ja API-avainten hallinta.
- **Tilaussuunnitelmat**: Kuukausi-, kvartaali- ja vuositilaukset.
- **Maksut**: Kryptovaluuttamaksut CoinPayments-integraation kautta.
- **Integraatiot**: Binance API reaaliaikaiselle kaupankäyntidatalle ja CoinPayments API tapahtumille.
- **Ylläpitäjän näkymä**: Käyttäjien hallintatyökalut ylläpitäjille.

## Keskeiset osiot
- [Käyttäjäopas](./FI/Käyttäjäopas)
- [Tekninen dokumentaatio](./FI/Tekninen-dokumentaatio)
- [Integraatiot](./FI/Integraatiot)
- [UKK](./FI/UKK)

Käyttäjäopas / User Guide

Englanti:

# User Guide

## Registering an Account
To create a new account:
1. Go to the [Registration Page](./EN/Register).
2. Enter your personal details and API keys.
3. Submit the form and confirm your email.

## Logging In
- Use the [Login Page](./EN/Login) to access your account.
- Forgot your password? Use the password reset link.

## Admin Panel
- Admins can view and manage users.
- Toggle user status (active/inactive) or delete accounts.

## Payments
- Select a subscription plan.
- Follow the instructions to send the payment.
- Ensure you send the exact amount to the specified wallet address.

Suomi:

# Käyttäjäopas

## Tilin luominen
Tilin luomiseksi:
1. Siirry [Rekisteröitymissivulle](./FI/Rekisteröidy).
2. Syötä henkilötiedot ja API-avaimet.
3. Lähetä lomake ja vahvista sähköpostisi.

## Kirjautuminen
- Käytä [Kirjautumissivua](./FI/Kirjaudu) kirjautuaksesi tilillesi.
- Unohtunut salasana? Käytä salasanan palautuslinkkiä.

## Ylläpitopaneeli
- Ylläpitäjät voivat tarkastella ja hallita käyttäjiä.
- Vaihda käyttäjän tila (aktiivinen/ei aktiivinen) tai poista tilejä.

## Maksut
- Valitse tilaussuunnitelma.
- Seuraa ohjeita maksun suorittamiseen.
- Varmista, että lähetät tarkan summan ilmoitettuun osoitteeseen.

Tekninen dokumentaatio / Technical Documentation

Englanti:

# Technical Documentation

## Architecture
CoinX uses the MVC architecture:
- **Models**: Define database schema (e.g., `UserProfile`, `Payment`).
- **Views**: Handle user requests and responses.
- **Templates**: Render dynamic HTML pages.

## Security
- Encrypted API keys using `cryptography.fernet`.
- CSRF protection for all forms.
- Access control with `@login_required` and `@staff_member_required`.

## Key Files
- `models.py`: Database models.
- `views.py`: Logic for user registration, payments, and dashboards.
- `binance_utils.py`: Integration with Binance API.

Suomi:

# Tekninen dokumentaatio

## Arkkitehtuuri
CoinX käyttää MVC-arkkitehtuuria:
- **Mallit**: Määrittelevät tietokantaskeeman (esim. `UserProfile`, `Payment`).
- **Näkymät**: Käsittelevät käyttäjän pyynnöt ja vastaukset.
- **Pohjat**: Renderöivät dynaamiset HTML-sivut.

## Turvallisuus
- Salatut API-avaimet käyttäen `cryptography.fernet`.
- CSRF-suojaus kaikille lomakkeille.
- Käyttöoikeudet `@login_required` ja `@staff_member_required`.

## Keskeiset tiedostot
- `models.py`: Tietokantamallit.
- `views.py`: Rekisteröinnin, maksujen ja hallintapaneelien logiikka.
- `binance_utils.py`: Integraatio Binance API:iin.


