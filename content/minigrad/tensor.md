---
title: tensor.py
date: 2026-12-21
weight: 10
status: "En cours · addition et multiplication terminées"
summary: >-
  La classe Tensor : un tableau NumPy qui se souvient de quel calcul il vient, et qui sait renvoyer le gradient jusqu'aux poids.
show_breadcrumb: true
show_date: false
reading_time: false
share: false
---

Tout commence par ce fichier. Je veux une classe `Tensor` qui contient des nombres, qui retient les calculs qu'on fait avec, et qui sait ensuite calculer les gradients toute seule quand j'écris `L.backward()`.

## 1. Stocker les données et le gradient {#stockage}

Je commence par le constructeur. Ma première question : qu'est-ce que je mets en paramètre ? `data`, `grad`, `backward` ? En fait, seulement `data`. C'est la seule chose que l'utilisateur donne. Le gradient, c'est l'objet qui le crée lui-même, avec des zéros de la même forme.

```python
class Tensor:
    def __init__(self, data):
        self.data = np.array(data, dtype=np.float64)
        self.grad = np.zeros(self.data.shape)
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

## La suite

- **La puissance**, avec un nombre comme exposant. C'est l'étape sur laquelle je travaille.
- **`-` et `/`**, que je peux construire avec les opérations que j'ai déjà.
- **`relu`, `sum` et `@`**, puis le broadcasting en dernier.
- **Un meilleur tri.** Retirer les doublons à la fin marche, mais si je répète `x = x + x` 30 fois, la liste dépasse deux milliards d'éléments avant le nettoyage. Il faudrait ne jamais ajouter un tenseur déjà vu.
