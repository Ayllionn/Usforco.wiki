# Documentation

1. [Bot]()
2. [ORM]()
3. [Gestion des projets]()
4. [Installation rapide]()

***

# Présentation

***

## 1. Objectif

### Portabilité

> **Compatibilité** Windows/Linux<br>
> **Facilité** pour migré les programmes d'un poste a un autre ou d'un projet a un autre

## 2. Outils

### ORM et données

> Un orm simple qui permet la gestion de données pour des système de niveaux ou autre<br>
```python
@bot.schema
class TableNameWitheoutUnderScore: #documentation sur l'ORM plus complète dans la suite de la documentation
    name = str
    age = int
    data = dict
```
> Et si ça ne vous convient pas un système de fichier statics est disponible qui gère les objets JSON et autre
```python
bot.set_static(f"{interaction.guild.id}/welcome_channel_id.txt", str(channel_id)) #permet de crée un fichier static dans un chemin précis
id_welcom_channel = int(bot.get_static(f"{interaction.guild.id}/welcome_channel_id.txt")) #permet de le récupéré en précisant le fichier et son chemin
```

### Des systèmes utiles proposé et simple d'utilisation

> Comme un système de sauvegarde des views. Le redéploient se fait tout seul au démarrage du bot ainsi que la vérification que le message ou est la view concerné existe toujours.