# Spis treści
* [Pobranie listy autorów ostatnich wpisów w gorących](#pobranie-listy-autorów-ostatnich-wpisów-w-gorących)

## Załozenia

Wszystkie przykłady zakładają:
```python
    key = 'klucz aplikacji'
    secret = 'sekret aplikacji`
    account_key = 'klucz konta ("Połącznie")' # potrzebny do wykonywania operacja związanych z kontem użytkownika
```

## Pobranie listy autorów ostatnich wpisów w gorących
```python
from wykop.api.client import WykopAPI

api = WykopAPI(key, secret, output='clear')
hots = api.entries_hot(period=6,page=1)
for h in hots:
    print(h.author)
```