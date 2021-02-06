### Uwagi wstępne
_Dokumentacja api, jak i samego mechanizmu Wykop Connect jest beznadziejnie napisana i większość informacji tutaj zawartych bazuje na wiedzy zdobytej metodą prób i błędów i/lub na kodach innych projektów open source._

# Wykop Connect
> Żeby umożliwić użytkownikowi zalogowanie się do aplikacji bez korzystania z oryginalnego loginu i hasła należy wykorzystać mechanizm Wykop Connect. Mechanizm ten polega na przekierowaniu użytkownika na dedykowaną stronę www w domenie wykop.pl, na której to stronie użytkownik loguje się i definiuje uprawnienia dla aplikacji. Po zakończeniu tego procesu jest przekierowywany na adres wskazany w aplikacji. Aplikacja powinna przechwycić to przekierowanie i odpowiednio obsłużyć przekazane parametry.

~ [dokumentacja](https://www.wykop.pl/dla-programistow/apiv2docs/wykop-connect/)

## Generowanie url

Po utworzeniu klienta [standardowym spodem](https://github.com/krasnoludkolo/wykop-sdk-reborn/wiki/Przyk%C5%82ady#logowanie-za-pomoc%C4%85-account_key) można wygenerować url, na który należy przekierować użytkownika.

```python
redirect_url = 'https://www.google.pl/'
url = bot_api.wykop_connect_url(redirect_url)
```
**Ważne uwagi odnośnie redurect_url**:
* url musi zawierać `https://www` bądź `http://www` na początku. Sam url w stylu `google.pl` nie zadziała.

## Parsowanie odpowiedzi api
Po udanym zalogowaniu się przez użytkownika api wykopu wyślę request GET na podany `redirect_url`. W url, jako parametr, wyślą zakodowany json z danymi. Nazwa parametru url to `connectData`.

SDK umie rozkodować te dane metodą:

```python

wykop_connect_login_info = api.parse_wykop_connect_response(connectData)
```

W skład `wykop_connect_login_info` wchodzą pola: 
* `appkey` - `app_key` naszej aplikacji
* `login` - login zalogowanego użytkownika
* `token` - będą potrzebne przy logowaniu się, jako użytkownik. 
* `sign` - suma kontrolna - jest weryfikowana przez SDK

Jeśli `sign` będzie miało niepoprawną wartość SDK zgłosi wyjatek `InvalidWykopConnectSign`

## Logowanie się jako użytkownik
Aby wykonywać akcje, jako wcześniej zalogowany użytkownik, należy stworzyć klienta w następujący sposób

```python
wykop_connect_login_info = api.parse_wykop_connect_response(connectData)

api = WykopAPI(key, secret) # klucz i secret aplikacji
api.authenticate(account_key=wykop_connect_login_info.token)

api.entry_add('#apitest hello world') # dodaje wpis jako zalogowany użytkownik
```
