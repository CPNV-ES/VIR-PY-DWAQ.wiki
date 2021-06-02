# Nommages
## Code
### Classes
Le nom des classes s'écrit en **pascal case**.
 
*Exemple :*
```python 
class AwsVpcManager:
```

### Méthodes et fonctions 
Le nom des méthodes et des fonctions s'écrit en **snake case**.

*Exemple :*
```python 
def create_vpc():
```

### Variables 
Le nom des variables s'écrit en **snake case**.

*Exemple :*
```python
vpc_tag_name = "name"
```

### Commenter une méthode ou une fonction
Ouvrez 3 **guillemets**, puis tapez ENTER.

*Exemple :*
```python
"""
Detach the specified internet gateway from the vpc
@param igw_tag_name: name of the internet gateway
@type igw_tag_name: str
@return: attached vpc id
@rtype: int
@raise: exception when the specified internet gateway does not exist
@raise: exception when the specified internet gateway is not attached
"""
```

[Plus d'informations](https://www.jetbrains.com/help/pycharm/creating-documentation-comments.html#4d45bce0)

## Features git
Le nom des features s'écrit en **snake case**.

*Exemple :*
```bash
vpc_manager
```
