Rozszerzenie domyślnego klienta pozwalające na naprzemienne używanie kilku zestawów kluczy.
Przykład użycia:


```python
from wykop import MultiKeyWykopAPI

with open('keys') as f:
    key_pairs = [line.split() for line in f.readlines()]

api = MultiKeyWykopAPI(key_pairs)

for entity in api.tag_entries('testapi'):
    print(entity['body'])
```


Konstruktor `MultiKeyWykopAPI` przyjmuje listę składającą się z `Tuple[str,str]` bądź `Tuple[str,str,str]`. Kolejność kluczy to kolejno:

 `klucz`, `sekret`, `połączenie` (opcjonalne). 



Jeśli podano `połączenie` klient przy każdej zmianie kluczy (**a więc także podczas stworzenia**) podejmie próbę autoryzacji w serwisie.