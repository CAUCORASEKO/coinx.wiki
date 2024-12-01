
# CoinPayments API -integraatio

## Yleiskuvaus
CoinX:n CoinPayments-integraatio helpottaa kryptovaluuttamaksujen käsittelyä. Käyttäjät maksavat suoraan omasta lompakostaan tai vaihtoalustastaan CoinPaymentsin osoitteeseen, joka vastaa heidän valitsemaansa suunnitelmaa. Maksun jälkeen CoinPayments lähettää palvelimellesi **Instant Payment Notification (IPN)** -ilmoituksen maksun vahvistamiseksi.

## Keskeiset ominaisuudet
- **Suora maksu**: Käyttäjät maksavat suoraan näytettyyn osoitteeseen käyttämällä omaa alustaa tai lompakkoa.
- **IPN-kuuntelija**: Palvelin kuuntelee CoinPaymentsin vahvistuksia.
- **Maksujen täsmäytys**: IPN sisältää tiedot, kuten tapahtuma-ID:n, käyttäjä-ID:n ja summan, joiden avulla maksu voidaan vahvistaa ja rekisteröidä.

## Maksuprosessi
1. **Käyttäjä valitsee suunnitelman**: Maksusivulla käyttäjä valitsee tilaussuunnitelman (esim. Kuukausittainen, Kvartaali tai Vuosittainen).
2. **Maksuohjeet**: Sivulla näytetään:
   - Lompakon osoite
   - Tarkka lähetettävä summa
   - Käytettävä verkko (esim. Ethereum, BNB Chain)
3. **Käyttäjä lähettää maksun**: Käyttäjä siirtää ilmoitetun summan CoinPaymentsin osoitteeseen.
4. **IPN-ilmoitus**:
   - CoinPayments lähettää IPN-ilmoituksen palvelimellesi maksutiedoilla.
   - Järjestelmäsi vahvistaa maksun ja päivittää tietokannan.

## Esimerkki IPN-kuuntelijan toteutuksesta
Alla on esimerkki siitä, miten IPN-kuuntelija käsittelee CoinPaymentsin ilmoitukset:

```python
@csrf_exempt
def ipn_listener(request):
    if request.method == "POST":
        ipn_data = request.POST

        # Varmista IPN salaisuudella
        ipn_secret = settings.COINPAYMENTS_IPN_SECRET
        ipn_hash = ipn_data.get('ipn_hash')
        ipn_string = '&'.join(f"{key}={value}" for key, value in ipn_data.items() if key != 'ipn_hash')
        expected_hash = hashlib.sha512(f"{ipn_string}{ipn_secret}".encode('utf-8')).hexdigest()

        if ipn_hash == expected_hash:
            # IPN on kelvollinen
            status = ipn_data.get('status')
            if status == "100":  # Status 100 tarkoittaa, että maksu on suoritettu
                transaction_id = ipn_data.get('txn_id')
                user_id = ipn_data.get('custom')  # Custom-kenttä sisältää käyttäjän ID:n

                # Käsittele maksu
                Payment.objects.create(
                    user_id=user_id,
                    transaction_id=transaction_id,
                    amount=ipn_data.get('amount1'),
                    status="completed"
                )
                return JsonResponse({'status': 'success', 'message': 'Maksu kirjattu'})

    return JsonResponse({'status': 'error', 'message': 'Virheellinen IPN tai pyyntö'})
```

## Yleiset ongelmat ja ratkaisut

# Viivästyneet vahvistukset:

* Ongelma: Maksun tila voi pysyä "Pending" jonkin aikaa.
* Ratkaisu: Ilmoita käyttäjille, että tietyt kryptovaluutat vaativat useita vahvistuksia.

# Summaero:

* Ongelma: Käyttäjä lähettää väärän summan.
* Ratkaisu: Vahvista summa IPN-kuuntelijassa ja käsittele poikkeamat.

# Virheellinen IPN-allekirjoitus:

* Ongelma: IPN:n allekirjoitus ei täsmää.
* Ratkaisu: Tarkista salaisuus ja allekirjoituksen generointilogiikka.
