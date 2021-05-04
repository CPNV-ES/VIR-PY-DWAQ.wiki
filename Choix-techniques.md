# Choix techniques

## IDE

Nous avons choisi d'utiliser PyCharm Community parce que c'est un IDE dédier pour le python et il comprend différentes features de débug et de génération de documentations incluse.

## Test unitaire

L'outil utilisé est la librairie standard [unittest](https://docs.python.org/3/library/unittest.html).
Particularité depuis la version de python 3.8 il est possible de réalisé des tests unitaires asynchrones en utilisant en supplément [asyncio](https://docs.python.org/3/library/asyncio.html) et en remplaçant la class TestCase présent dans les exemples par [IsolatedAsyncioTestCase](https://docs.python.org/3/library/unittest.html#unittest.IsolatedAsyncioTestCase).

Pour lancer un test, utiliser la commande python -m unittest tests._nom-du-test_ à la racine du projet

### Exemple

```python
from unittest import IsolatedAsyncioTestCase

events = []


class Test(IsolatedAsyncioTestCase):


    def setUp(self):
        events.append("setUp")

    async def asyncSetUp(self):
        self._async_connection = await AsyncConnection()
        events.append("asyncSetUp")

    async def test_response(self):
        events.append("test_response")
        response = await self._async_connection.get("https://example.com")
        self.assertEqual(response.status_code, 200)
        self.addAsyncCleanup(self.on_cleanup)

    def tearDown(self):
        events.append("tearDown")

    async def asyncTearDown(self):
        await self._async_connection.close()
        events.append("asyncTearDown")

    async def on_cleanup(self):
        events.append("cleanup")

if __name__ == "__main__":
    unittest.main()
```

### Addenda

le préfixe **test_** devant le nom des méthodes est nécessaire pour le bon fonctionnement de la librairie unittest


## Génération de documentation
### Justification
L'outil choisi pour générer la documentation est [sphinx](https://www.sphinx-doc.org/en/master/usage/quickstart.html), il fait partie des outils existant connu pour générer de la documentation dans différents format. 

J'ai choisi cet outil parce qu'il fait partie des choix intégrer à PyCharm et que c'est bien documenter pour la génération 

### Installation et génération
[ici](https://www.jetbrains.com/help/pycharm/generating-reference-documentation.html#sphinx)