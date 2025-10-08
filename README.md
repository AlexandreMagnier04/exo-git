# Guide Markdown - Exemples et Syntaxe

## Table des matières
- [Titres](#titres)
- [Formatage du texte](#formatage-du-texte)
- [Listes](#listes)
- [Liens et images](#liens-et-images)
- [Code](#code)
- [Tableaux](#tableaux)
- [Citations](#citations)
- [Formules mathématiques](#formules-mathématiques)

## Titres

# Titre de niveau 1
## Titre de niveau 2
### Titre de niveau 3
#### Titre de niveau 4
##### Titre de niveau 5
###### Titre de niveau 6

## Formatage du texte

**Texte en gras** ou __texte en gras__

*Texte en italique* ou _texte en italique_

***Texte en gras et italique***

~~Texte barré~~

`Code inline`

## Listes

### Liste à puces
- Premier élément
- Deuxième élément
  - Sous-élément
  - Autre sous-élément
- Troisième élément

### Liste numérotée
1. Premier élément
2. Deuxième élément
   1. Sous-élément numéroté
   2. Autre sous-élément numéroté
3. Troisième élément

### Liste de tâches
- [x] Tâche terminée
- [ ] Tâche en cours
- [ ] Tâche à faire

## Liens et images

[Lien vers Google](https://www.google.com)

[Lien avec titre](https://www.github.com "GitHub - Plateforme de développement")

![Texte alternatif pour l'image](https://via.placeholder.com/150 "Titre optionnel")

## Code

### Code inline
Utilisez `console.log()` pour afficher des messages.

### Bloc de code sans coloration syntaxique
```
function bonjour() {
    console.log("Hello World!");
}
```

### Bloc de code avec coloration syntaxique

```javascript
function calculerSomme(a, b) {
    return a + b;
}

const resultat = calculerSomme(5, 3);
console.log(`Le résultat est : ${resultat}`);
```

```python
def calculer_moyenne(nombres):
    if not nombres:
        return 0
    return sum(nombres) / len(nombres)

notes = [15, 18, 12, 16, 14]
moyenne = calculer_moyenne(notes)
print(f"La moyenne est : {moyenne}")
```

```css
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
    background-color: #f5f5f5;
}

.button {
    background-color: #007bff;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 5px;
    cursor: pointer;
}
```

## Tableaux

| Nom      | Âge | Ville      | Profession    |
|----------|-----|------------|---------------|
| Alice    | 28  | Paris      | Développeuse  |
| Bob      | 32  | Lyon       | Designer      |
| Charlie  | 25  | Marseille  | Analyste      |

### Tableau avec alignement
| Gauche | Centré | Droite |
|:-------|:------:|-------:|
| A      |   B    |      C |
| Texte  | Moyen  |  Long  |

## Citations

> Ceci est une citation simple.

> Ceci est une citation
> sur plusieurs lignes.
> 
> Avec un paragraphe séparé dans la citation.

> Citation imbriquée :
>> Citation de niveau 2

## Ligne horizontale

---

## Échappement de caractères

Pour afficher des caractères spéciaux, utilisez l'antislash : \*pas en italique\*

## Formules mathématiques

Formule inline : $E = mc^2$

Formule en bloc :
$$
\sum_{i=1}^{n} x_i = x_1 + x_2 + \cdots + x_n
$$

Équation quadratique :
$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

## Notes de bas de page

Voici un texte avec une note[^1].

Et voici une autre note[^note-importante].

[^1]: Ceci est une note de bas de page simple.
[^note-importante]: Ceci est une note de bas de page avec un nom descriptif.

## Émoticônes et symboles

:smile: :heart: :thumbsup: :warning: :information_source:

© ® ™ § ¶ † ‡ • … ← → ↑ ↓

## Raccourcis clavier

Utilisez <kbd>Ctrl</kbd> + <kbd>C</kbd> pour copier.
Sur Mac : <kbd>⌘</kbd> + <kbd>C</kbd>

---

*Ce document a été créé le 8 octobre 2025 pour démontrer les différentes fonctionnalités du Markdown.*