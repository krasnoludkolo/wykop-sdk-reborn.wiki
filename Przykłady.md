# Spis treści
* [Logowanie za pomocą account_key](#Logowanie-za-pomocą-account_key)
* [Logowanie za pomocą loginu i hasła](#Logowanie-za-pomocą-loginu-i-hasła)
* [Pobranie listy autorów ostatnich wpisów w gorących](#pobranie-listy-autorów-ostatnich-wpisów-w-gorących)

## Założenia

Wszystkie przykłady zakładają:
```python
    key = 'klucz aplikacji'
    secret = 'sekret aplikacji'
    account_key = 'klucz konta ("Połącznie")' # potrzebny do wykonywania operacja związanych z kontem użytkownika
    login = 'login'
    password = 'haslo'
```

## Logowanie za pomocą account_key
```python
api = WykopAPI(key, secret)
api.authenticate(account_key)
```

## Logowanie za pomocą loginu i hasła
**Uwaga**: `key` musi pozwalać na logowanie loginem i hasłem. Domyślnie nowo wygenerowane klucze na to nie zezwalają 
```python
api = WykopAPI(key)
api.authenticate(login=login, password=password)
```

## Pobranie listy autorów ostatnich wpisów w gorących
```python
from wykop.api.client import WykopAPI

api = WykopAPI(key, secret, output='clear')
hots = api.entries_hot(period=6,page=1)
for h in hots:
    print(h.author)
```