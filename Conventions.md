# Nommages
## Code
### Classes
Le nom des classes s'écrit en **camel case**.
 
*Exemple :*
```python 
class AwsVpcManager:
```

### Méthodes et fonctions 
Le nom des méthodes et des fonctions s'écrit en minuscules et la séparation des mots se fait par un `_`.

*Exemple :*
```python 
def create_vpc():
```

### Variables 
Le nom des variables s'écrit en minuscules et la séparation des mots se fait par un `_`.
*Exemple :*
```python
vpc_tag_name = "name"
```

### Commenter une méthode ou une fonction
Le commentaire d'une méthode ou d'une fonction est constitué :
1. De la fonctionalité
2. Des paramètres
3. Du retour

*Exemple :*
```python
"""Create a new vpc

Parameters
----------
vpc_tag_name : string
The name of the vpc

Returns
-------
Boolean : True if the vpc exists
"""
```

## Features git
Le nom des features s'écrit en minuscules et la séparation des mots se fait par un `_`.

*Exemple :*
```bash
vpc_manager
```
