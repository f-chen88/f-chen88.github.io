---
title: tensor.py
date: 2026-12-21
lastmod: 2026-12-23
weight: 10
status: "Étape 1 terminée · 9 tests sur 9"
summary: >-
  La classe Tensor : un tableau NumPy qui se souvient de quel calcul il vient, et qui sait renvoyer le gradient jusqu'aux poids.
show_breadcrumb: true
show_date: false
reading_time: false
share: false
---

Tout commence par ce fichier. Je veux une classe `Tensor` qui contient des nombres, qui retient les calculs qu'on fait avec, et qui sait ensuite calculer les gradients toute seule quand j'écris `L.backward()`.

Le code complet est sur GitHub : [f-chen88/minigrad](https://github.com/f-chen88/minigrad/blob/main/minigrad/tensor.py).

## 1. Stocker les données et le gradient {#stockage}

Je commence par le constructeur. Ma première question : qu'est-ce que je mets en paramètre ? `data`, `grad`, `backward` ? En fait, seulement `data`. C'est la seule chose que l'utilisateur donne. Le gradient, c'est l'objet qui le crée lui-même, avec des zéros de la même forme.

```python
class Tensor:
    def __init__(self, data):
        self.data = np.array(data, dtype=np.float64)
        self.grad = np.zeros_like(self.data)
```

Au début, j'avais juste écrit `self.data = data`. Mais avec `Tensor(3)` ou `Tensor([1, 2])`, `data` est un entier ou une liste, donc `.shape` n'existe pas. Il faut convertir en tableau NumPy d'abord.

J'avais aussi choisi `float32`. Je suis passé à `float64`, parce que mes tests comparent mes gradients à un gradient numérique, en décalant les valeurs de 0,000001. En `float32`, ce décalage se perd dans les arrondis.

## 2. L'addition, et se souvenir de ses parents {#addition}

Je voulais écrire `backward` tout de suite. Mais `backward` parcourt le graphe de calcul, et ce sont les opérations qui le construisent. Donc l'addition d'abord.

La méthode s'appelle `__add__`, avec deux underscores de chaque côté : c'est ce qui permet à Python de traduire `a + b` en `a.__add__(b)`.

Pour pouvoir remonter plus tard, le résultat doit savoir d'où il vient. J'ajoute donc un attribut `parents`. Un tenseur peut naître de deux façons :

- **je l'écris à la main**, et il n'a pas de parents (`None`) ;
- **il sort d'une opération**, et ses parents sont les tenseurs de cette opération.

```python
def __add__(self, other):
    if isinstance(other, Tensor)==False:
        other = Tensor(other)
    res = Tensor(self.data + other.data, parents=(self, other))
    ...
    return res
```

La condition sert pour `a + 2` : `2` n'a pas de `.data`, donc je le transforme en `Tensor`. Mais seulement si ce n'en est pas déjà un. Sinon je créerais une copie, et le gradient partirait dans la copie au lieu du vrai `other`.

## 3. La recette : chaque tenseur sait transmettre son gradient

C'est la partie qui m'a posé le plus de questions. Savoir **qui** sont les parents ne suffit pas, il faut aussi savoir **comment** leur renvoyer le gradient. Et ça dépend de l'opération.

L'idée est de ranger une fonction dans un attribut, `_backward`. Ce n'est pas une méthode, parce qu'une méthode serait la même pour tous les tenseurs. Ici, chaque tenseur porte la recette de l'opération qui l'a créé. Elle ne prend rien et ne renvoie rien : elle modifie directement le `.grad` des parents. Pour un tenseur écrit à la main, il n'y a rien à transmettre, donc la recette ne fait rien :

```python
self._backward = lambda: None
```

### Pourquoi c'est l'enfant qui donne aux parents ?

Je me suis demandé dans quel sens ça allait. J'ai compris en pensant à un réseau. Les poids W sont des parents. Plus on avance dans les couches, plus on se rapproche de la loss, et la loss est le plus petit enfant. Or, pour calculer dL/dW, il faut d'abord calculer dL par rapport à la couche intermédiaire. L'enfant doit donc connaître son gradient avant ses parents, et c'est lui qui le leur transmet.

`t.grad` veut donc toujours dire dL/dt : si je bouge `t` un petit peu, de combien bouge la loss ?

### La règle de la chaîne {#chaine}

Chaque parent reçoit la dérivée locale multipliée par `res.grad`, le gradient qui arrive de l'enfant. Pour l'addition, la dérivée locale vaut 1 :

```python
def recette():
    self.grad += 1 * res.grad
    other.grad += 1 * res.grad

res._backward = recette
```

J'ai d'abord répondu `other.data` et `self.data`. C'étaient les bonnes dérivées, mais celles de la multiplication. Elles resservent à l'étape 7.

Le `+=` est important : si `a` sert à calculer à la fois `c` et `d`, il reçoit une part de gradient de chacun. Il faut les additionner, sinon la deuxième écrase la première.

## 4. Dans quel ordre remonter ? Le tri topologique

Quand j'appelle `L.backward()`, je veux dL/dt pour tous les tenseurs dont L dépend : ses parents, les parents de ses parents, et ainsi de suite. Une simple boucle sur `self.parents` ne voit que les parents directs, donc il faut une fonction récursive.

- **Cas de base** : le tenseur n'a pas de parents. Son tri, c'est une liste avec lui-même.
- **Cas récursif** : je mets le tenseur courant au début, puis le tri de chacun de ses parents.

Le tenseur courant passe en premier parce qu'il doit transmettre son gradient avant ses parents. La loss est au début de la liste, et les paramètres initiaux à la fin.

```python
def topological_sort(tens):
    if tens.parents is None : 
        return [tens]
    else : 
        sort = [tens]
        for p in tens.parents : 
            sort += topological_sort(p)
        return sort
```

Dans ma première version, j'utilisais `self` au lieu de `tens` à l'intérieur : chaque appel repartait de L, et la récursion ne s'arrêtait jamais. J'avais aussi écrit `list(tens)`, qui essaie de parcourir le tenseur, au lieu de `[tens]`.

## 5. Les doublons

Je prends cet exemple :

```python
c = a + b
d = a * b
L = c + d
```

Mon tri donne `[L, c, a, b, d, a, b]`. `a` et `b` apparaissent deux fois, et le premier `a` arrive avant `d`. À ce moment-là, `a` n'a pas encore reçu la part qui vient de `d`. Il faut qu'il attende.

Ma solution : je laisse l'algorithme finir, puis je retire les premières occurrences pour ne garder que la **dernière**. Pour ça, je parcours la liste à l'envers, je garde chaque tenseur la première fois que je le vois, et je remets la liste à l'endroit. J'obtiens `[L, c, d, a, b]`.

## 6. `backward()` {#backward}

Il ne manque que le point de départ. La dérivée de L par rapport à elle-même vaut 1, donc `self.grad` commence à 1. Ensuite, j'appelle chaque recette dans l'ordre.

```python
def backward(self):
    self.grad = np.ones_like(self.data)

    def topological_sort(tens):
        ...  # étape 4

    temp = topological_sort(self)
    unique_sort = []
    for ele in reversed(temp):
        if ele not in unique_sort:
            unique_sort.append(ele)
    unique_sort.reverse()

    for ele in unique_sort:
        ele._backward()
```

Au moment de lancer les tests, j'ai eu `cannot assign to function call`. La ligne fautive était celle où je range la recette : il faut écrire `res._backward = recette`, sans parenthèses, parce que je stocke la fonction au lieu de l'appeler. Une fois corrigé, les tests de l'addition passent.

## 7. La multiplication {#multiplication}

Tout le travail est déjà fait. Je reprends la structure de l'addition et seule la recette change, avec les dérivées trouvées à l'étape 3 :

```python
def __mul__(self, other):
    if isinstance(other, Tensor)==False:
        other = Tensor(other)
    res = Tensor(self.data * other.data, parents=(self, other))

    def recette():
        self.grad += other.data * res.grad
        other.grad += self.data * res.grad

    res._backward = recette
    return res
```

`backward()` n'a pas bougé d'une ligne. Il n'a pas besoin de savoir quelle opération a créé chaque tenseur, il appelle juste sa recette.

## 8. La puissance {#puissance}

Première question : est-ce que l'exposant peut être un tenseur, lui aussi ? En maths, oui. Mais il faudrait alors une deuxième dérivée, celle par rapport à l'exposant, qui contient un logarithme et n'existe que pour des nombres positifs. Je n'en ai pas besoin pour écrire `x ** 2` ou `x ** -1`. Donc l'exposant est un simple nombre, et je refuse le reste avec un message clair.

```python
def __pow__(self, exponent):
    if isinstance(exponent, Tensor)==True: 
        raise TypeError("exponent needs to be a scalar")
    res = Tensor(self.data ** exponent, parents=(self, ))

    def recette():
        self.grad += exponent * self.data ** (exponent-1) * res.grad

    res._backward = recette
    return res
```

Ma première version avait plusieurs erreurs, et trois d'entre elles valent la peine d'être retenues :

- **`parents=(self)` n'est pas un tuple.** Des parenthèses autour d'une seule valeur ne font rien. Il faut la virgule : `(self, )`.
- **J'avais oublié `res.grad`.** Sans lui, je n'ai que la dérivée locale, pas la règle de la chaîne.
- **J'avais écrit `self._backward = recette`.** Mais la recette appartient à l'enfant. Là, j'écrasais celle de `self`.

## 9. Moins et divisé, sans écrire une seule recette {#moins-divise}

Pour `-a`, j'avais commencé à créer un nouveau `Tensor` à partir de `-1 * self.data`. Mais dans ce cas, je dois écrire la recette moi-même. Si je calcule plutôt sur les **tenseurs**, avec `self * -1`, c'est mon `__mul__` qui s'exécute. Il crée le résultat, les parents et la recette à ma place.

C'est la question à me poser à chaque nouvelle opération : est-ce que je travaille sur `.data`, et alors la recette est pour moi, ou sur des `Tensor`, et alors elle existe déjà ?

```python
def __neg__(self):
    res = self * -1
    return res

def __sub__(self, other):
    res = self + (-other)
    return res

def __truediv__(self, other):
    res = self * other**(-1)
    return res
```

### Quand le nombre est à gauche

`a * 2` marche, mais `2 * a` ? Python essaie d'abord la multiplication de l'entier 2, qui ne connaît pas ma classe et répond `NotImplemented`. Python se tourne alors vers mon tenseur et appelle `a.__rmul__(2)`. Le « r » veut dire *right* : mon tenseur est à droite.

Pour `+` et `*`, l'ordre ne change rien, donc je réutilise ce que j'ai. Pour la soustraction, j'ai d'abord écrit `other - self`. Sauf que `2 - a`, c'est exactement ce qui a déclenché `__rsub__` : la fonction se rappelle elle-même sans fin. Il faut une écriture où un tenseur se retrouve à gauche.

```python
def __radd__(self, other):
    res = self + other
    return res

def __rmul__(self, other):
    res = self * other
    return res

def __rsub__(self, other):
    res = -self + other
    return res

def __rtruediv__(self, other):
    res = self**(-1) * other
    return res
```

## 10. `relu` {#relu}

`relu` garde les valeurs positives et met les autres à zéro. Je ne peux pas la construire avec `+`, `*` et `**`, donc cette fois j'écris une recette. La dérivée est simple : 1 si x > 0, et 0 sinon.

J'ai voulu l'écrire avec un `if self.data > 0`. Mais `self.data` est un tableau, et la comparaison se fait élément par élément. Elle renvoie un tableau de vrai et de faux, et le `if` ne sait pas quoi en faire.

En réalité, ce tableau est déjà ma dérivée, parce que dans un calcul `True` vaut 1 et `False` vaut 0 :

```python
def relu(self):
    res = Tensor(np.maximum(np.zeros_like(self.data), self.data), parents=(self, ))

    def recette():
        self.grad += (self.data > 0) * res.grad

    res._backward = recette
    return res
```

Ça m'a aussi fait comprendre une chose sur tout ce que j'avais écrit avant. Je raisonnais comme si chaque tenseur était un seul nombre, et ça marchait quand même, parce que `+`, `*`, `**` et `relu` agissent **élément par élément**. La sortie numéro i ne dépend que de l'entrée numéro i. Avec `sum`, ce n'est plus vrai.

## 11. La somme {#somme}

C'est l'opération qui m'a demandé le plus de travail, parce qu'une sortie dépend maintenant de plusieurs entrées. Pour comprendre, j'ai voulu voir la dérivée locale en entier.

### Dessiner la jacobienne {#jacobienne}

Je prends A de forme `(2, 3)`, et B sa somme sur `axis=1`. B a deux valeurs : la somme de chaque ligne. La dérivée de B par rapport à A est un tableau avec une ligne par sortie et une colonne par entrée. C'est la **jacobienne** :

```text
          a0  a1  a2  a3  a4  a5
dB/dA = [  1   1   1   0   0   0 ]   b0 = a0 + a1 + a2
        [  0   0   0   1   1   1 ]   b1 = a3 + a4 + a5
```

Le gradient qui arrive de l'enfant est `B.grad = [g0, g1]`. Je le multiplie par la jacobienne : `(1, 2)` par `(2, 6)` donne `(1, 6)`, soit `[g0, g0, g0, g1, g1, g1]`. Je remets ça à la forme de A :

```text
A.grad = [[g0, g0, g0],
          [g1, g1, g1]]
```

Donc pas besoin de construire cette matrice dans le code. Il suffit de **recopier** `res.grad` le long de l'axe sur lequel j'ai sommé. NumPy sait recopier tout seul si je multiplie par un tableau de 1 de la forme de A : c'est le broadcasting.

### La règle du broadcasting

NumPy aligne les deux formes **par la droite**. S'il manque un axe, il ajoute un 1 **à gauche**. Ensuite, sur chaque axe, les tailles doivent être égales, ou l'une des deux doit valoir 1, et c'est celle-là qui est recopiée.

### Les six cas

Pour trouver une formule générale, j'ai pris tous les cas un par un, avec A de forme `(2, 3)` :

| Appel | Forme de `B.grad` | `ones_like(A) * B.grad` |
|---|---|---|
| `sum()` | `()` | marche |
| `sum(keepdims=True)` | `(1, 1)` | marche |
| `sum(axis=0)` | `(3,)` | marche |
| `sum(axis=0, keepdims=True)` | `(1, 3)` | marche |
| `sum(axis=1)` | `(2,)` | **plante** |
| `sum(axis=1, keepdims=True)` | `(2, 1)` | marche |

Le cas qui plante, c'est `(2, 3)` contre `(2,)`. NumPy complète à gauche, ce qui donne `(1, 2)`, et compare 3 avec 2. Moi, je voulais `(2, 1)`.

Et `(2, 1)`, c'est juste en dessous dans le tableau : la forme qu'on obtient avec `keepdims=True`. Voilà la règle. Je remets `res.grad` dans la forme qu'il **aurait eue avec `keepdims=True`** : celle de A, avec un 1 à la place de `axis`.

```python
def sum(self, axis=None, keepdims=False):
    res = Tensor(np.sum(self.data, axis=axis, keepdims=keepdims), parents=(self,))

    def recette():
        if axis is None : 
            self.grad += np.ones_like(self.data) * res.grad
        else : 
            base = list(self.data.shape)
            base[axis] = 1
            self.grad += np.ones_like(self.data) * res.grad.reshape(base)

    res._backward = recette
    return res
```

Avant ça, j'avais essayé `res.grad.reshape(self.data.shape)`. Ça ne peut pas marcher : `reshape` réorganise les éléments, il n'en crée pas. Il ne peut pas remplir 6 cases avec 2 nombres. C'est la multiplication qui recopie.

## 12. Le broadcasting à l'envers {#broadcasting}

Je lance le test de la somme, et j'ai une erreur : `non-broadcastable output operand with shape (3,1) doesn't match the broadcast shape (3,4)`. Mais `sum` n'y est pour rien. C'est ma multiplication qui plante, celle que je croyais terminée.

Le test calcule `s * a`, avec `s` de forme `(3, 1)` et `a` de forme `(3, 4)`. Le calcul marche, puisque NumPy recopie `s` sur 4 colonnes. Le problème arrive au retour : la contribution `other.data * res.grad` est de forme `(3, 4)`, alors que `s.grad` doit avoir la forme de `s`, donc `(3, 1)`.

Au début, je ne comprenais pas, parce que je pensais avoir déjà respecté toutes les dimensions. En fait, j'avais supposé sans le dire que les deux parents avaient la même forme.

Si `s` est recopié 4 fois, il est **utilisé** 4 fois. Et je connais déjà la règle pour un tenseur utilisé plusieurs fois : ses parts de gradient s'additionnent. C'est la même raison que le `+=` de l'étape 3. Il faut donc sommer pour revenir à la forme du parent.

Le broadcasting ne sait faire que deux choses, donc il n'y a que deux cas à défaire :

- **il a ajouté des axes à gauche.** Le parent ne les avait pas, donc je somme et l'axe disparaît ;
- **il a étiré un axe de taille 1.** Je somme avec `keepdims=True`, pour que l'axe reste, avec une taille 1.

```python
def reverse_broadcast(grad, cible):
    # exemple : grad (1, 1, 1, 4, 2) et cible (4, 1)
    for i in range (grad.ndim-cible.ndim): 
        grad = np.sum(grad, axis=0)
    # grad est maintenant (4, 2)
    for i in range (cible.ndim) :
        if cible.shape[i] != grad.shape[i]:
            grad = np.sum(grad, axis=i, keepdims=True)
    return grad
```

Dans la première boucle, j'avais écrit `axis=i`. Mais chaque somme supprime un axe et décale tous les autres. L'axe en trop est donc toujours le numéro 0.

La fonction est en dehors de la classe, parce qu'elle ne parle d'aucun tenseur en particulier. Je l'applique ensuite aux **deux** parents, à chaque fois : avec `(3, 1)` et `(1, 4)`, les deux sont étirés. Et si les formes sont déjà identiques, elle ne fait rien.

```python
# dans __mul__
def recette():
    self.grad += reverse_broadcast(other.data * res.grad, self.grad)
    other.grad += reverse_broadcast(self.data * res.grad, other.grad)

# dans __add__
def recette():
    self.grad += reverse_broadcast(1 * res.grad, self.grad)
    other.grad += reverse_broadcast(1 * res.grad, other.grad)
```

Pour l'addition, c'est même le cas le plus courant. Dans `x @ W + b`, le biais `b` est ajouté à chaque ligne du batch. Son gradient est la somme de ce que chaque ligne lui renvoie.

À ce stade, 7 tests sur 9 passent. Il ne manque plus que `@`.

## 13. Le produit matriciel {#matmul}

Pour `C = A @ B`, je sais que A reçoit quelque chose fait avec `C.grad` et B, et que B reçoit quelque chose fait avec `C.grad` et A. Mais est-ce une multiplication terme à terme ou un produit matriciel ? Ce sont les formes qui répondent :

| | Forme |
|---|---|
| A et `A.grad` | `(n, m)` |
| B et `B.grad` | `(m, p)` |
| C et `C.grad` | `(n, p)` |

Pour obtenir `(n, m)` à partir de `(n, p)` et de `(m, p)`, il faut un produit matriciel, en transposant B. Même raisonnement pour B :

- `A.grad` reçoit `C.grad @ Bᵀ`, soit `(n, p) @ (p, m)`, donc `(n, m)` ;
- `B.grad` reçoit `Aᵀ @ C.grad`, soit `(m, n) @ (n, p)`, donc `(m, p)`.

```python
def __matmul__(self, other):
    if not isinstance(other, Tensor) : 
        other = Tensor(other, parents=None)
    res = Tensor(self.data @ other.data, parents = (self, other))

    def recette():
        self.grad += res.grad @ other.data.T
        other.grad += self.data.T @ res.grad

    res._backward = recette
    return res
```

J'avais la bonne formule, mais j'ai d'abord écrit `res @ other.T`. Deux erreurs : c'est `res.grad` qui descend, pas `res`. Et dans une recette, je ne manipule que des tableaux NumPy, donc des `.data` et des `.grad`, jamais des tenseurs.

## 14. Les 9 tests passent {#tests}

Chaque test compare mon gradient à un **gradient numérique** : on décale une valeur d'un tout petit peu, on regarde de combien le résultat bouge, et on doit retrouver le même nombre. C'est lent, mais ça ne dépend d'aucune de mes formules.

Le dernier test est un mini réseau de neurones, avec une couche cachée :

```python
h = (x @ W1 + b1).relu()
L = ((h @ W2) ** 2).sum()
L.backward()
```

Toutes les opérations de cette page sont là, ou presque. Et `backward()` est resté le même depuis l'étape 6 : chaque opération apporte sa recette, et lui se contente de les appeler dans l'ordre.

## À retenir {#a-retenir}

`g` est le gradient qui arrive de l'enfant, `res.grad`.

| Opération | Ce que je renvoie aux parents |
|---|---|
| `a + b` | `g` à chacun |
| `a * b` | `b * g` à a, `a * g` à b |
| `a ** k` | `k * a ** (k-1) * g` |
| `-a`, `a - b`, `a / b` | rien à écrire, ce sont des combinaisons |
| `a.relu()` | `(a > 0) * g` |
| `a.sum()` | `g` recopié sur l'axe sommé |
| `A @ B` | `g @ Bᵀ` à A, `Aᵀ @ g` à B |

- `t.grad` a **toujours** la forme de `t`.
- On écrit toujours `+=`, jamais `=`.
- Si le broadcasting a recopié un tenseur, on somme au retour.

## La suite

- **Un meilleur tri.** Retirer les doublons à la fin marche, mais si je répète `x = x + x` 30 fois, la liste dépasse deux milliards d'éléments avant le nettoyage. Il faudrait ne jamais ajouter un tenseur déjà vu.
- **Les dérivées locales, dessinées.** Une page avec la jacobienne de chaque opération, comme je l'ai fait ici pour la somme.
- **D'autres opérations** : `exp`, `log`, `mean`, `reshape`.
- **Les briques d'un réseau**, construites sur `Tensor` : `Linear`, la cross-entropy, puis SGD et Adam.
