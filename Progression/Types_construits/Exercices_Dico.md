# Exercices

## **Exercice 1**

On considère le contenu de mon dressing, représenté par un dictionnaire:

```python
dressing = {"pantalons": 3, "pulls": 4, "tee-shirts": 8}
```

1. J'ai oublié mes 5 chemises... Ajoutez-les au dictionnaire `dressing`.
2. Écrire une fonction (ou plutôt une *procédure*, pas de **return**) `ajout(habit)` qui prend en paramètre un type d'habit et qui augmente son nombre de 1 dans le dictionnaire.
3. Améliorer la fonction pour qu'elle crée une nouvelle entrée si le type d'habit n'existe pas comme clé.

## **Exercice 2**

On considère la liste suivante :

```python
lst = ['5717', '1133', '5545', '4031', '6398', '2734', '3070', '1346', '7849', '7288', '7587', '6217', '8240', '5733', '6466', '7972', '7341', '6616', '5061', '2441', '2571', '4496', '4831', '5395', '8584', '3033', '6266', '2452', '6909', '3021', '5404', '3799', '5053', '8096', '2488', '8519', '6896', '7300', '5914', '7464', '5068', '1386', '9898', '8313', '1072', '1441', '7333', '5691', '6987', '5255']
```

Quel est le **chiffre** qui revient le plus fréquemment dans cette liste ?

## **Exercice 3**

On modélise des informations (nom, taille et poids) sur des Pokémons de la façon suivante:

```python
exemple_pokemons = {
    'Bulbizarre': (70, 7),
    'Herbizarre': (100, 13),
    'Abo': (200, 7),
    'Jungko': (170, 52)
    }
```

Par exemple, `Bulbizarre` est un pokémon qui mesure 70 cm et pèse 7 kg.

1. Ajouer le pokémon `Goupix` qui mesure 60 cm et pèse 10 kg.
2. Compléter la fonction `plus_grand` qui prend en paramètre un dictionnaire et qui renvoie un tuple contenant le nom du pokemon le plus grand et sa taille.

```python
def plus_grand(pokemons: dict) -> tuple:
    nom_plus_grand = ''
    taille_max = 0
    for  in pokemons. :
        if     > taille_max:
            nom_plus_grand =
            taille_max =
    return
```

## **Exercice 4**

Reprendre l'exercice «Le lion de Némée» (T2.1 exercice 7) et construire un dictionnaire dont les clés sont les noms des divinités et les valeurs leur «valeur» selon l'énoncé.

## **Exercice 5**

Voici un dictionnaire `dates` dont les clés sont des prénoms au format `str` et les valeurs des dates de naissance au format `tuple`.

```python
dates = {
    "Alan": (23, 6, 1912),
    "Grace": (9, 12, 1906),
    "Linus": (28, 12, 1969),
    "Guido": (31, 1, 1956),
    "Ada": (10, 12, 1815),
    "Tim": (8, 6, 1955),
    "Dennis": (9, 9, 1941),
    "Hedy": (9, 11, 1914),
    "Steve": (24, 2, 1955)
    }
```

Par exemple, Linus est né le 28 décembre 1969.

1. Ajouter les deux entrées suivantes: Margaret, née le 17 août 1936 et John, né le 28 décembre 1903.
2. Écrire une fonction `calendrier` qui prend en paramètre un dictionnaire constitué d'entrées `nom: (jour, mois, année)` comme `dates` et qui renvoie un dictionnaire dont les clés sont les mois de l'année et les valeurs les listes des noms nés ce mois-là. Par exemple, `calendrier(dates)` doit renvoyer un dictionnaire contenant l'entrée `"juin": ["Alan", "Tim"]`.
3. Écrire une fonction `plus_jeune` qui renvoie le nom de la personne la plus jeune du dictionnaire.

## **Exercice 6**

Voici un dictionnaire Python:

```python
dico = {'L': 'S', 'C': 'D', 'M': 'V', 'R': 'M', 'CA': 'T', 'GR': 'EP', 'HE': 'AD', 'CH': 'MOD'}
```

---

**À l'aide d'un parcours du dictionnaire**, créer le dictionnaire «inversé», c'est-à-dire en échangeant clés et valeurs.

## **Exercice 7**

Ci-dessous, un célèbre texte a été écrit en [code morse](https://fr.wikipedia.org/wiki/Code_Morse_international). Décodez le!

```python
texte_morse = """
-- .- .. ... ...- --- ..- ... ... .- ...- . --.. -- --- .. .--- . -. .
-.-. .-. --- .. ... .--. .- ... --.- ..- .. .-.. -.-- .- .. - -.. . -... ---
-. -. . --- ..- -.. . -- .- ..- ...- .- .. ... . ... .. - ..- .-
- .. --- -. -- --- .. ... .. .--- . -.. . ...- .- .. ... .-. . ...
..- -- . .-. -- .- ...- .. . .- ..- .--- --- ..- .-. -.. .... ..- .. .-
...- . -.-. ...- --- ..- ... .--- . -.. .. .-. .- .. ... --.- ..- . -.-. .
... - -.. .- -... --- .-. -.. -.. . ... .-. . -. -.-. --- -. - .-. .
... -.. . ... --. . -. ... --.- ..- .. -- --- -. - - . -. -.. ..-
.-.. .- -- .- .. -. .--. . ..- - . - .-. . .- ..- -. -- --- --
. -. - --- ..- .--- . -. . .--. --- ..- ...- .- .. ... .--. .- ... ---
..- .--- . - .- .. ... ... . ..- .-.. -.-. .... . --.. -- --- .. . -
-.-. . ... - .- ... ... . --.. -.-. ..- .-. .. . ..- -..- -.. . ... .
-.. .. .-. . --.- ..- . .-.. . ... .... .- ... .- .-. -.. ... .-.. . ...
.-. . -. -.-. --- -. - .-. . ... ..-. --- .-. --. . -. - ..- -. .
-.. . ... - .. -. . . .--. .- .-. -.-. . --.- ..- . --.- ..- .- -.
-.. --- -. .- .-.. . --. --- ..- - -.. . .-.. .- -.-. .... --- ... . --.-
..- .- -. -.. --- -. .- .-.. . --. --- ..- - -.. . .-.. .- -.-. .... ---
... . -... .. . -. ..-. .- .. - . .-.. . -... . .- ..- --. . ...
- . .--. .- .-. ..-. --- .. ... --- -. -. . - .-. --- ..- ...- . .--.
.- ... .-.. .. -. - . .-. .-.. --- -.-. ..- - . ..- .-. . -. ..-. .-
-.-. . .--- . -.. .. .-. .- .. ... .-.. . -- .. .-. --- .. .-. --.- ..-
.. ...- --- ..- ... .- .. -.. . .- .- ...- .- -. -.-. . .-. .- .-.. ---
.-. ... -.-. . -. . ... - .--. .- ... -- --- -. -.-. .- ... -.-. --- --
-- . .--- . .-.. . -.. .. ... .- .. ... .-.. .- .--. ..- .. ... --.- ..-
. -- --- .. .- ..- -.-. --- -. - .-. .- .. .-. . .--- .- .. .--. ..-
. - .--- . -.. .. ... -- . .-. -.-. .. .- .-.. .- ...- .. . .--- .
.-.. ..- .. -.. .. ... -- . .-. -.-. .. .--- . -.-. .... .- -. - . .-..
.- ...- .. . .--- . -.. .- -. ... . .-.. .- ...- .. . .--- . -. .
... ..- .. ... --.- ..- .- -- --- ..- .-. . - ..-. .. -. .- .-.. . --
. -. - --.- ..- .- -. -.. -... . .- ..- -.-. --- ..- .--. -.. . --. .
-. ... .- ..- .--- --- ..- .-. -.. .... ..- .. -- . -.. .. ... . -. -
-- .- .. ... -.-. --- -- -- . -. - ..-. .- .. ... - ..- .--. --- ..-
.-. .- ...- --- .. .-. -.-. . - - . .... ..- -- .- -. .. - . .
.... -... .. . -. .--- . .-.. . ..- .-. .-. . .--. --- -. -.. ... - .-.
. ... ... .. -- .--. .-.. . -- . -. - .--- . .-.. . ..- .-. -.. ..
... --.- ..- . -.-. . ... - -.-. . --. --- ..- - -.. . .-.. .- -- ---
..- .-. -.-. . --. --- ..- - -.. --- -. -.-. --.- ..- .. -- .- .--. --- ..-
... ... . .- ..- .--- --- ..- .-. -.. .... ..- .. .- . -. - .-. . .--.
.-. . -. -.. .-. . ..- -. . -.-. --- -. ... - .-. ..- -.-. - .. ---
-. -- . -.-. .- -. .. --.- ..- . -- .- .. ... -.. . -- .- .. -.
--.- ..- .. ... .- .. - .--. . ..- - . - .-. . ... .. -- .--. .-..
. -- . -. - .- -- . -- . - - .-. . .- ..- ... . .-. ...-
.. -.-. . -.. . .-.. .- -.-. --- -- -- ..- -. .- ..- - . .- ..-. .-
.. .-. . .-.. . -.. --- -. .-.. . -.. --- -. -.. . ... --- ..
"""
```

---

## **Exercice 8**

L’ARN contient le codage des protéines, composées de chaines d’acides aminés.

Le dictionnaire ci-dessous donne les correspondances entre les codons, des séquences d’ARN constitués de trois nucléotides, et les acides aminés.

La séquence AUG, par exemple, correspond à la méthionine, notée M.

```python
dico_gen = {
    'UUU': 'F', 'UUC': 'F', 'UUG': 'L', 'UUA': 'L', 'UCU': 'S',
    'UCC': 'S', 'UCG': 'S', 'UCA': 'S', 'UAU': 'Y', 'UAC': 'Y',
    'UAG': 'X', 'UAA': 'X', 'UGU': 'C', 'UGC': 'C', 'UGG': 'W',
    'UGA': 'X', 'CUU': 'L', 'CUC': 'L', 'CUG': 'L', 'CUA': 'L',
    'CCU': 'P', 'CCC': 'P', 'CCG': 'P', 'CCA': 'P', 'CGU': 'R',
    'CGC': 'R', 'CGG': 'R', 'CGA': 'R', 'CAU': 'H', 'CAC': 'H',
    'CAG': 'Q', 'CAA': 'Q', 'ACU': 'T', 'ACC': 'T', 'ACG': 'T',
    'ACA': 'T', 'AUG': 'M', 'AUU': 'I', 'AUC': 'I', 'AUA': 'I',
    'AAU': 'N', 'AAC': 'N', 'AAG': 'K', 'AAA': 'K', 'AGU': 'S',
    'AGC': 'S', 'AGG': 'R', 'AGA': 'R', 'GUU': 'V', 'GUC': 'V',
    'GUG': 'V', 'GUA': 'V', 'GCU': 'A', 'GCC': 'A', 'GCG': 'A',
    'GCA': 'A', 'GGU': 'G', 'GGC': 'G', 'GGG': 'G', 'GGA': 'G',
    'GAU': 'D', 'GAC': 'D', 'GAG': 'E', 'GAA': 'E'
    }
```

---

Écrire une fonction `traduction` qui traduit une chaine d’ARN en protéine. On suppose que la longueur de la chaine d’ARN est un multiple de trois. Ainsi, `traduction('UUCAGUGGG')` renverra `'FSG'`.

## **Exercice 9 (Épreuve pratique)**

Écrire une fonction `min_et_max` qui prend en paramètre un tableau de nombres `tab` non vide, et qui renvoie la plus petite et la plus grande valeur du tableau sous la forme d’un dictionnaire à deux clés `min` et `max`.

Les tableaux seront représentés sous forme de liste Python.

L’utilisation des fonctions natives `min`, `max` et `sorted`, ainsi que la méthode `sort` n’est pas autorisée.

Exemples :

```python
>>> min_et_max([0, 1, 4, 2, -2, 9, 3, 1, 7, 1])
{'min': -2, 'max': 9}
>>> min_et_max([0, 1, 2, 3])
{'min': 0, 'max': 3}
>>> min_et_max([3])
{'min': 3, 'max': 3}
>>> min_et_max([1, 3, 2, 1, 3])
{'min': 1, 'max': 3}
>>> min_et_max([-1, -1, -1, -1, -1])
{'min': -1, 'max': -1}
```

## **Exercice 10 (BAC) : Jour suivant au format `(jour, j, m, a)`**

On dispose des listes `jours`, `mois` et `duree_mois` suivants :

```python
jours = ["dimanche", "lundi", "mardi", "mercredi", "jeudi", "vendredi", "samedi"]

mois = [
    "janvier", "février", "mars", "avril",
    "mai", "juin", "juillet", "aout",
    "septembre", "octobre", "novembre", "décembre",
]

duree_mois = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
```

> Pour un indice `i` de 0 à 11, `mois[i]` et `duree_mois[i]` indiquent le nom et la durée du mois d'**indice** `i`. On considèrera donc dans cet exercice que tous les mois de février durent 28 jours.
> 
1. **a.** À partir de la liste `jours`, comment obtenir l'élément `"lundi"` ?
    
    **b.** Que renvoie l'instruction `jours[18 % 7]` ?
    
2. On rappelle que `jours.index(element)` renvoie l'indice de `element` dans la liste `jours`.
    
    Par exemple, `jours.index("mercredi")` renvoie `3`.
    
    Le nom du jour actuel est stocké dans une variable `nom_jour` (par exemple : `nom_jour = "mardi"`).
    
    Recopier et compléter l'instruction suivante permettant d'obtenir l'**indice** du jour de la semaine `n` jours plus tard :
    
    `indice_jour = (jours.index( ... ) + ...) % ...`
    
3. **a.** À partir de la liste `mois`, comment obtenir le nombre de jours du mois de mars ? Il est important d'enlever 1 au **numéro**, pour travailler avec l'indice qui commence à zéro.
    
    **b.** Les mois sont **numérotés** de 1 pour janvier à 12 pour décembre. Sachant que le **numéro** du mois actuel est stocké dans une variable `numero_mois`, écrire le code permettant d'obtenir le nom du mois qu'il sera `x` mois plus tard à partir de la liste `mois`.
    
    Par exemple :
    
    - Avec `numero_mois = 4` et `x = 5`, on doit obtenir `"septembre"`.
    - Avec `numero_mois = 8` et `x = 4`, on doit obtenir `"décembre"`.
    - Avec `numero_mois = 10` et `x = 3`, on doit obtenir `"janvier"`.
    
    > Il est important d'enlever 1 au **numéro**, pour travailler avec l'indice qui commence à zéro.
    > 
4. On définit une date comme un tuple :
    
    `(nom_jour, numero_jour, numero_mois, annee)`
    
    **a.** Par exemple, pour stocker la date du samedi 21 octobre 1995, on exécute `date = ("samedi", 21, 10, 1995)`. On peut alors extraire les champs de valeurs avec `nom_jour, numero_jour, numero_mois, annee = date`. Que renvoie alors l'instruction `mois[numero_mois - 1]` ?
    
    **b.** Écrire une fonction `jour_suivant` qui prend en paramètre une `date` sous forme de tuple et qui renvoie un tuple désignant la `date` du lendemain.
    
    ### **Par exemple**
    
    ```python
    >>>jour_suivant(("samedi", 21, 10, 1995))
    ("dimanche", 22, 10, 1995)
    >>>jour_suivant(("mardi", 31, 10, 1995))
    ("mercredi", 1, 11, 1995)
    ```
    
    > Rappel : on ne tient pas compte des années bissextiles et on considère que le mois de février comporte toujours 28 jours.
    >