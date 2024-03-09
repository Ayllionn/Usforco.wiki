# Présentation

***

## 1. Objectif

### Portabilité

> **Compatibilité** Windows/Linux<br>
> **Facilité** pour migré les programmes d'un poste a un autre ou d'un projet a un autre

## 2. Outils

### ORM et données

> Un orm simple qui permet la gestion de données pour des système de niveaux ou autre<br>
> Et si ça ne vous convient pas un système de fichier statics est disponible qui gère les objets JSON et autre
```python
bot.schema
class TableNameWitheoutUnderScore:
    name = str
    age = int
    data = dict
```
```python
bot.set_static(f"{interaction.guild.id}/welcome_channel_id.txt", str(channel_id))
```

### Des systèmes utiles proposé et simple d'utilisation

> Comme un système de sauvegarde des views. Le redéploient se fait tout seul au démarrage du bot ainsi que la vérification que le message ou est la view concerné existe toujours.