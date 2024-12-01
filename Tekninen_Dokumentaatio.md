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
