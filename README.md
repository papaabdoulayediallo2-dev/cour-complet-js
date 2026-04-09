# Cours Complet JavaScript - Concepts Utilisés dans le Jeu de Mémoire

Ce document est un cours détaillé sur les concepts JavaScript essentiels utilisés dans le jeu de mémoire : les fonctions, les tableaux, les objets, la manipulation du DOM et la gestion des événements.

---

## Table des matières

1. [Les Notions de Base](#les-notions-de-base)
2. [Les Opérations](#les-opérations)
3. [Les Structures de Contrôle](#les-structures-de-contrôle)
4. [Les Fonctions](#les-fonctions)
5. [Les Tableaux](#les-tableaux)
6. [Les Objets](#les-objets)
7. [Manipulation du DOM](#manipulation-du-dom)
8. [Gestion des Événements](#gestion-des-événements)
9. [Exercices avec Corrections](#exercices-avec-corrections)

---

---

## Les Notions de Base

### Qu'est-ce que JavaScript ?

JavaScript est un langage de programmation qui fonctionne **dans le navigateur** (pas besoin d'installation). Il permet de :
- Réagir aux clics des utilisateurs
- Changer le contenu d'une page (HTML)
- Changer l'apparence d'une page (CSS)
- Valider les formulaires avant l'envoi
- Créer des animations
- Afficher/cacher des éléments

**Pourquoi JavaScript s'appelle "JavaScript" ?**
En 1995, un programmeur nommé Brendan Eich a créé ce langage. À l'époque, Java était très populaire, alors il a nommé son langage "JavaScript" pour profiter de la popularité de Java. Mais **JavaScript et Java ne sont PAS liés du tout** ! C'est juste pour le marketing.

### Où mettre le JavaScript ?

Il y a **3 façons** de mettre du JavaScript :

**FAÇON 1 : Dans un fichier séparé (La meilleure)**

```html
<!DOCTYPE html>
<html>
<head>
  <title>Ma page</title>
</head>
<body>
  <h1>Bonjour</h1>
  
  <!-- Les autres éléments HTML -->
  
  <!-- TOUJOURS à la fin du body -->
  <script src="script.js"></script>
</body>
</html>
```

Et dans `script.js` :
```javascript
console.log("Mon code JavaScript");
```

**FAÇON 2 : Directement dans le HTML (Pas recommandé)**

```html
<body>
  <h1>Bonjour</h1>
  
  <script>
    console.log("Code JavaScript ici");
  </script>
</body>
</html>
```

**FAÇON 3 : Directement sur un élément (À ÉVITER)**

```html
<button onclick="console.log('Cliqué!')">Cliquer</button>
```

**POURQUOI mettre le script à la fin du body ?**
Parce que :
1. Le navigateur charge le HTML **en premier**
2. Ensuite le JavaScript peut travailler avec le HTML
3. Si vous mettez le script au début, il essaiera de modifier le HTML qui n'existe pas encore !

### Les Variables : Comment stocker des informations

#### Pourquoi les variables existent-elles ?

Imaginez que vous devez afficher un nom 100 fois. Sans variables, vous referiez ça :

```javascript
// ❌ HORRIBLE
console.log("Ali");
console.log("Ali");
console.log("Ali");
// ... 97 autres fois
```

C'est du cauchemar ! Les **variables** résolvent ce problème. Vous stockez la valeur **une fois**, puis vous la réutilisez partout.

```javascript
// ✅ BON
let nom = "Ali";
console.log(nom);
console.log(nom);
console.log(nom);
// Utiliser `nom` 100 fois si vous voulez
```

**Les variables** sont comme des **boîtes en mémoire** où vous mettez des informations.

#### Qu'est-ce qui se passe quand on crée une variable ?

```javascript
let nom = "Ali";
```

**Étape par étape** :

1. **`let`** : Dites à JavaScript "Je veux créer une variable"
2. **`nom`** : Donnez un **nom** à cette boîte (l'identifiant)
3. **`=`** : Dites "Dans cette boîte, je mets..."
4. **`"Ali"`** : La valeur (ce qu'on met dans la boîte)

**Au niveau mémoire** :

```
┌─────────────────┐
│ Mémoire RAM     │
├─────────────────┤
│ nom : "Ali"     │  ← Une boîte avec le nom "nom" contenant "Ali"
└─────────────────┘
```

Quand vous écrivez `console.log(nom)`, JavaScript:
1. Cherche la boîte appelée "nom"
2. Ouvre la boîte
3. Prend ce qu'il y a dedans ("Ali")
4. L'affiche

#### Modifier une variable

```javascript
let nom = "Ali"; // Créer et mettre "Ali"
console.log(nom); // Ali

nom = "Sara"; // Vider la boîte et mettre "Sara"
console.log(nom); // Sara

nom = "Bob"; // Vider à nouveau et mettre "Bob"
console.log(nom); // Bob
```

**Important** : Quand vous modifiez une variable, la valeur **précédente disparaît**.

#### Différences entre let, const, et var - CRUCIAL

**`const`** (Constante - recommandé)

```javascript
const nom = "Ali";
console.log(nom); // Ali

nom = "Sara"; // ❌ ERREUR ! TypeError: Assignment to constant variable
```

`const` = **vous promettez que cette variable ne change JAMAIS**. Si vous essayez de la changer, JavaScript crie une erreur.

**Quand utiliser ?** Quand la valeur ne changera pas.

```javascript
const PI = 3.14159; // Ne change JAMAIS
const MAX_AGE = 120; // Ne change JAMAIS
```

**`let`** (Recommandé quand la valeur change)

```javascript
let age = 25;
age = 26; // ✅ OK, on peut changer
age = 30; // ✅ OK, on peut changer à nouveau
```

`let` = **la valeur peut changer**.

**Quand utiliser ?** Quand la valeur change au fil du temps.

```javascript
let compteur = 0;
compteur++; // Augmente
compteur++; // Augmente

let solde = 100;
solde -= 20; // Diminue
```

**`var`** (Ancien - À NE PAS UTILISER)

```javascript
var couleur = "bleu";
couleur = "rouge"; // OK, mais c'est l'ancienne façon (avant 2015)
```

`var` a des comportements bizarres et non-prévisibles. JavaScript moderne a `let` et `const`.

**RÈGLE IMPORTANTE** :
1. Utilisez `const` par défaut
2. Si vous devez changer la valeur, utilisez `let`
3. **N'utilisez JAMAIS `var`**

```javascript
// ✅ BON
const nom = "Ali"; // Ne change pas
let score = 0; // Va augmenter
```

#### Erreur courante : Oublier let/const

```javascript
// ❌ MAUVAIS
nom = "Ali"; // Crée une variable GLOBALE (danger!)

// ✅ BON
let nom = "Ali"; // Crée une variable locale
```

Sans `let` ou `const`, vous créez une variable **globale** accessible partout. C'est très dangereux !

### Les Types de Données - Quels types de boîtes puis-je créer ?

JavaScript accepte **6 types principaux** de données. Chaque type a ses propriétés et comportements.

#### 1. Les Chaînes de Caractères (string) - Du texte

Une **chaîne** est du **texte**. Vous la créez avec des guillemets.

```javascript
// Avec guillemets doubles
let nom = "Ali";

// Avec guillemets simples (exactement pareil)
let ville = 'Paris';

// Vérifier le type
console.log(typeof nom); // "string"
console.log(typeof ville); // "string"
```

**Pourquoi 3 façons d'écrire une chaîne ?**

```javascript
// ❌ MAUVAIS : Les guillemets se chevauchent
let message = 'C'est difficile'; // ERREUR !

// ✅ BON : Mélanger guillemets simples et doubles
let message = "C'est facile"; // OK
let message = 'Utilise "guillemets" doubles'; // OK

// ✅ MEILLEUR : Backticks (vous pouvez insérer des variables)
let nom = "Ali";
let message = `Salut ${nom}, comment ça va ?`;
console.log(message); // Salut Ali, comment ça va ?
```

**Backticks vs guillemets réguliers** :

```javascript
// Avec guillemets réguliers
let nom = "Alice";
let age = 25;
console.log("Je suis " + nom + " et j'ai " + age + " ans");
// Affiche : Je suis Alice et j'ai 25 ans

// Avec backticks (beaucoup plus lisible)
console.log(`Je suis ${nom} et j'ai ${age} ans`);
// Affiche : Je suis Alice et j'ai 25 ans

// Les backticks permettent aussi les passages à la ligne
let texte = `Ceci est
une texte
sur plusieurs
lignes`;
```

**RÈGLE** : Utilisez backticks pour les textes avec variables, guillemets doubles pour les autres.

**Opérations sur les chaînes** :

```javascript
// Concaténation (joindre deux chaînes)
let nom = "Alice";
let prenom = "Dupont";
let nomComplet = nom + " " + prenom;
console.log(nomComplet); // Alice Dupont

// Longueur
let texte = "Bonjour";
console.log(texte.length); // 7

// Accéder à un caractère
console.log(texte[0]); // "B"
console.log(texte[1]); // "o"
console.log(texte[6]); // "r"
```

#### 2. Les Nombres (number) - Les mathématiques

Un **nombre** peut être **entier** ou **décimal**.

```javascript
// Nombres entiers
let age = 25;
let compteur = -10;

// Nombres décimaux
let prix = 19.99;
let temperature = -5.5;

// Vérifier le type
console.log(typeof age); // "number"
console.log(typeof prix); // "number"

// Important : Le point (.) pas la virgule (,)
let somme = 10.5; // ✅ OK
let somme = 10,5; // ❌ ERREUR
```

**Opérations mathématiques** :

```javascript
let a = 10;
let b = 3;

console.log(a + b); // 13 (addition)
console.log(a - b); // 7 (soustraction)
console.log(a * b); // 30 (multiplication)
console.log(a / b); // 3.333... (division)
console.log(a % b); // 1 (modulo = reste de division)
console.log(a ** b); // 1000 (puissance : 10^3)
```

**Cas particuliers** :

```javascript
// Division par zéro
console.log(10 / 0); // Infinity

// Racine carrée (pas d'opérateur direct)
console.log(Math.sqrt(16)); // 4
console.log(Math.sqrt(2)); // 1.414...

// Arrondir
let prix = 19.856;
console.log(Math.round(prix)); // 20
console.log(Math.floor(prix)); // 19 (arrondir vers le bas)
console.log(Math.ceil(prix)); // 20 (arrondir vers le haut)
```

#### 3. Les Booléens (boolean) - Vrai ou Faux

Un **booléen** ne peut être que **true** (vrai) ou **false** (faux).

```javascript
let estAdulte = true;
let estEnfant = false;

console.log(typeof estAdulte); // "boolean"
```

**D'où viennent les booléens ?** Des **comparaisons**.

```javascript
let age = 25;

// Comparaison : retourne un booléen
console.log(age > 18); // true
console.log(age < 18); // false
console.log(age === 25); // true

// Stocker le résultat dans une variable
let estMajeur = age >= 18;
console.log(estMajeur); // true

let estEnfant = age < 13;
console.log(estEnfant); // false
```

**Cas courants d'utilisation** :

```javascript
// Vérifier si un objet existe
let objet = { nom: "Ali" };
let existe = objet !== null; // true

// Vérifier si un nombre est pair
let nombre = 4;
let estPair = nombre % 2 === 0; // true
```

#### 4. null - "Rien"

`null` signifie **vous avez explicitement assigné "rien"** à une variable.

```javascript
let valeur = null;
console.log(valeur); // null
console.log(typeof null); // "object" (c'est une quirk bizarre de JavaScript)
```

**Quand l'utiliser ?**

```javascript
// Chercher un élément dans le DOM
let element = document.getElementById("inexistant");
console.log(element); // null (n'existe pas)

// Une fonction qui peut ne pas retourner de valeur
function trouverPersonne(nom) {
  if (nom === "Alice") {
    return { nom: "Alice", age: 25 };
  }
  return null; // Pas trouvée
}

let personne = trouverPersonne("Bob");
console.log(personne); // null
```

#### 5. undefined - "Pas initialisé"

`undefined` signifie **la variable existe mais n'a pas reçu de valeur**.

```javascript
let x; // Créer sans valeur
console.log(x); // undefined

let y = undefined; // Assigner explicitement (rarement fait)
console.log(y); // undefined

console.log(typeof undefined); // "undefined"
```

**Quand on obtient undefined ?**

```javascript
// Variable non initialisée
let nom;
console.log(nom); // undefined

// Fonction sans return
function test() {
  console.log("Bonjour");
  // Pas de return
}
console.log(test()); // undefined

// Propriété qui n'existe pas
let obj = { nom: "Ali" };
console.log(obj.age); // undefined (pas de propriété age)
```

**Différence null vs undefined** :

| | null | undefined |
|---|------|-----------|
| Signification | "Rien intentionnellement" | "Pas initialisé" |
| Type | "object" | "undefined" |
| Usage | Vous l'assignez | JavaScript l'assigne |

```javascript
let a = null; // Vous décidez que c'est rien
let b; // JavaScript dit que c'est undefined
```

#### 6. Les Objets (object) et Tableaux (array)

```javascript
// Objet
let personne = { nom: "Ali", age: 25 };
console.log(typeof personne); // "object"

// Tableau
let fruits = ["pomme", "banane"];
console.log(typeof fruits); // "object" (les tableaux sont des objets spéciaux)
```

Ces deux types avancés seront expliqués en détail plus tard !

### Vérifier le type d'une variable

```javascript
let nom = "Ali";
console.log(typeof nom); // Affiche : string

let age = 25;
console.log(typeof age); // Affiche : number

let estAdulte = true;
console.log(typeof estAdulte); // Affiche : boolean

let x;
console.log(typeof x); // Affiche : undefined

let y = null;
console.log(typeof y); // Affiche : object (c'est une quirk de JavaScript)
```

### console.log() - Afficher des messages - OUTIL INDISPENSABLE

`console.log()` est votre **meilleur ami** en programmation. C'est comment vous **voyez ce qui se passe** dans votre code.

#### Pourquoi console.log() existe ?

Sans console.log(), vous ne pourriez pas savoir si votre code fonctionne !

```javascript
let age = 25;
age = age + 1;
// Qu'est-ce que age est maintenant ? Il n'y a aucun moyen de savoir sans afficher !
console.log(age); // Affiche : 26
```

#### Les différentes façons d'utiliser console.log()

```javascript
// Afficher une chaîne simple
console.log("Bonjour"); // Affiche : Bonjour

// Afficher une variable
let nom = "Ali";
console.log(nom); // Affiche : Ali

// Afficher un nombre
console.log(42); // Affiche : 42

// Afficher un booléen
console.log(true); // Affiche : true

// Afficher un tableau
let fruits = ["pomme", "banane"];
console.log(fruits); // Affiche : ["pomme", "banane"]

// Afficher un objet
let personne = { nom: "Alice", age: 25 };
console.log(personne); // Affiche : {nom: "Alice", age: 25}
```

#### Afficher plusieurs choses à la fois

```javascript
// Avec +
let nom = "Ali";
let age = 25;
console.log("Nom : " + nom + ", Age : " + age);
// Affiche : Nom : Ali, Age : 25

// Avec des virgules (plus lisible)
console.log("Nom :", nom, "Age :", age);
// Affiche : Nom : Ali Age : 25

// Avec backticks (le MEILLEUR)
console.log(`Nom : ${nom}, Age : ${age}`);
// Affiche : Nom : Ali, Age : 25
```

#### Autres méthodes de console

```javascript
// console.warn() - Avertissements (texte orange)
console.warn("Attention !");

// console.error() - Erreurs (texte rouge)
console.error("Une erreur s'est produite !");

// console.table() - Afficher un tableau en forme de table
let personnes = [
  { nom: "Ali", age: 25 },
  { nom: "Sara", age: 30 }
];
console.table(personnes);

// console.clear() - Effacer la console
console.clear();
```

#### Comment ouvrir la console du navigateur ?

**Sur Chrome/Edge** :
1. Appuyez sur **F12** (ou Ctrl+Maj+I)
2. Cliquez sur l'onglet **"Console"**

**Sur Firefox** :
1. Appuyez sur **F12**
2. Cliquez sur l'onglet **"Console"**

**Sur Safari** :
1. Menu → Développement → Afficher la console web

#### Debugging avec console.log()

`console.log()` est votre **outil de débogage** principal.

```javascript
let nom = "Ali";
let age = 25;

// Afficher ce qui se passe étape par étape
console.log("Étape 1 : nom =", nom); // Étape 1 : nom = Ali
console.log("Étape 2 : age =", age); // Étape 2 : age = 25

age = age + 10;
console.log("Étape 3 : age après +10 =", age); // Étape 3 : age après +10 = 35

// Si quelque chose ne fonctionne pas, utilisez console.log() pour voir ce qui se passe
```

### Les Commentaires - Notes pour vous-même et autres programmeurs

Un **commentaire** est du **texte que le navigateur ignore complètement**. Vous l'écrivez pour expliquer votre code.

#### Commentaire sur une ligne

```javascript
// Ceci est un commentaire sur une ligne
let age = 25; // Initialiser la variable age

// Afficher le résultat
console.log(age);
```

#### Commentaire sur plusieurs lignes

```javascript
/*
  Ceci est un commentaire
  sur plusieurs lignes.
  Vous pouvez l'utiliser pour de
  longues explications.
*/

console.log("Bonjour");
```

#### Quand écrire des commentaires ?

**✅ BON** : Commentaires utiles

```javascript
// Calculer le prix total avec taxes (20%)
let prix = 100;
let taxes = prix * 0.20;
let total = prix + taxes;
console.log(total); // 120
```

**❌ MAUVAIS** : Commentaires inutiles

```javascript
let age = 25; // Assigner 25 à age (évidemment !)
let nom = "Ali"; // Mettre "Ali" dans nom (c'est évident !)

// Cette boucle fait une boucle (vraiment ?)
for (let i = 0; i < 5; i++) {
  console.log(i);
}
```

**Règle** : Le code doit être clair. Les commentaires expliquent le **POURQUOI**, pas le **QUOI**.

### Noms de Variables : Les Bonnes Pratiques

**MAUVAIS noms** ❌
```javascript
let x = 25; // Qu'est ce que x ?
let val = "Ali"; // Trop court
let V = "Paris"; // MajusculeName magie
```

**BONS noms** ✅
```javascript
let age = 25; // Clair
let nom = "Ali"; // Clair
let prix = 19.99; // Clair
let estAdulte = true; // Clair
```

**Règles** :
- Utilisez **camelCase** : `monNom`, `maVille`, `monAge`
- Commencez par **une lettre**
- Utilisez **a-z, A-Z, 0-9, _, $**
- N'utilisez **PAS** d'espaces

---

## Les Opérations

### Opérateurs Arithmétiques - Les Mathématiques (Pourquoi et Comment)

#### Pourquoi les opérateurs arithmétiques existent

C'est comment vous faites des **calculs** en JavaScript.

```javascript
// Acheter 3 pommes à 2€ chacune
let prix = 3 * 2; // 6€

// Partager 20€ entre 4 personnes
let part = 20 / 4; // 5€ par personne

// Vérifier si un nombre est pair
let est_pair = 10 % 2 === 0; // true (car 10 % 2 = 0)
```

#### Addition (+) - Joindre

```javascript
let a = 5;
let b = 3;
let resultat = a + b;
console.log(resultat); // 8

// Application : prix total
let prix1 = 20;
let prix2 = 15;
let total = prix1 + prix2;
console.log(total); // 35

// Piège courant : Addition avec textes
let nombre = 5;
let texte = "3";
console.log(nombre + texte); // "53" (colle les textes !)
console.log(nombre + Number(texte)); // 8 (opération mathématique)
```

#### Soustraction (-) - Enlever

```javascript
let solde = 100;
let depense = 30;
let nouveau_solde = solde - depense;
console.log(nouveau_solde); // 70

// Application : temps restant
let duree_totale = 60; // minutes
let temps_ecoule = 15;
let temps_restant = duree_totale - temps_ecoule;
console.log(temps_restant); // 45 minutes

// Nombres négatifs
let temperature = 5;
let refroidissement = 10;
let temp_finale = temperature - refroidissement;
console.log(temp_finale); // -5
```

#### Multiplication (*) - Répéter/Augmenter

```javascript
// 3 articles à 20€ chacun
let prix_unitaire = 20;
let quantite = 3;
let prix_total = prix_unitaire * quantite;
console.log(prix_total); // 60

// Application : Augmenter une valeur de 50%
let prix_original = 100;
let prix_augmente = prix_original * 1.5;
console.log(prix_augmente); // 150

// Application : Zone d'un carré
let cote = 5;
let aire = cote * cote; // ou cote ** 2
console.log(aire); // 25
```

#### Division (/) - Partager/Diviser

```javascript
// Partager 100€ entre 4 personnes
let total = 100;
let personnes = 4;
let part = total / personnes;
console.log(part); // 25€

// Application : Réduction de 50%
let prix = 100;
let prix_reduit = prix / 2;
console.log(prix_reduit); // 50

// Attention : division par zéro
console.log(10 / 0); // Infinity (pas d'erreur, mais résultat spécial)
console.log(0 / 0); // NaN (Not a Number)
```

#### Modulo (%) - Reste de la division - TRÈS UTILE

Le modulo retourne le **reste** après une division.

```javascript
// 15 divisé par 4 = 3 reste 3
console.log(15 % 4); // 3

// 20 divisé par 5 = 4 reste 0
console.log(20 % 5); // 0

// 7 divisé par 3 = 2 reste 1
console.log(7 % 3); // 1
```

**Cas d'usage 1 : Vérifier si un nombre est pair**

```javascript
let nombre = 10;
if (nombre % 2 === 0) {
  console.log("C'est un nombre pair");
} else {
  console.log("C'est un nombre impair");
}

// Tous les nombres pairs : 2, 4, 6, 8, ...
// (nombre % 2 === 0)
```

**Cas d'usage 2 : Tourner en boucle (modulo de grille)**

```javascript
// Imaginez une grille 3x3 (9 éléments, indices 0-8)
// Élément 5 → Ligne ? Colonne ?
let index = 5;
let colonnes_par_ligne = 3;

let ligne = Math.floor(index / colonnes_par_ligne); // 5 / 3 = 1
let colonne = index % colonnes_par_ligne; // 5 % 3 = 2

console.log(`Ligne: ${ligne}, Colonne: ${colonne}`); // Ligne: 1, Colonne: 2
```

**Cas d'usage 3 : Vérifier la divisibilité**

```javascript
// Un nombre est divisible par 5 si reste = 0
let nombre = 25;
console.log(nombre % 5 === 0); // true

nombre = 23;
console.log(nombre % 5 === 0); // false (reste = 3)
```

#### Puissance (**) - Exposants

```javascript
// 2 à la puissance 3 = 2 * 2 * 2 = 8
console.log(2 ** 3); // 8

// Carré d'un nombre
let cote = 5;
let aire = cote ** 2; // 5 * 5 = 25
console.log(aire);

// Cube d'un nombre
let volume = cote ** 3; // 5 * 5 * 5 = 125
console.log(volume);

// Racine carrée (utiliser Math.sqrt)
let nombre = 16;
console.log(Math.sqrt(nombre)); // 4
```

#### Ordre des opérations - PEMDAS/Priorité - TRÈS IMPORTANT

JavaScript utilise la **même priorité que les mathématiques**.

```javascript
// Multiplication avant addition
let resultat = 2 + 3 * 4;
console.log(resultat); // 14 (PAS 20 !)
// Pourquoi ? 3 * 4 = 12 d'abord, puis 2 + 12 = 14

// Utiliser les () pour changer l'ordre
let resultat = (2 + 3) * 4;
console.log(resultat); // 20 (2 + 3 = 5 d'abord, puis 5 * 4 = 20)

// Ordre de priorité : ** > * / % > + -
console.log(2 + 3 * 4 ** 2); 
// Étapes : 4 ** 2 = 16
//          3 * 16 = 48
//          2 + 48 = 50

// Utilisez () pour clarifier
console.log(((2 + 3) * 4) ** 2); // 2500
```

### Opérateurs d'Assignation - Modifier les variables (Pourquoi et Comment)

#### Pourquoi les opérateurs d'assignation existent

Vous modifiez les variables **tout le temps**. Les opérateurs d'assignation sont des **raccourcis** pour le faire plus vite.

```javascript
// Sans raccourci (long)
let score = 10;
score = score + 5;
console.log(score); // 15

// Avec raccourci (court)
let score = 10;
score += 5;
console.log(score); // 15
// Les deux donnent le même résultat, mais le deuxième est plus court !
```

#### = Assignation simple

**Donner une valeur à une variable**.

```javascript
let age = 25;
let nom = "Ali";
let estConnecte = true;

// Changer la valeur
age = 26;
nom = "Ahmed";
estConnecte = false;
```

#### += Ajouter à la variable (Addition rapide)

```javascript
// Version longue
let score = 10;
score = score + 5; // 10 + 5 = 15
console.log(score); // 15

// Version courte (même résultat)
let score = 10;
score += 5;
console.log(score); // 15

// Cas réel : Compter les points
let points = 0;
points += 10; // points = 10
points += 5;  // points = 15
points += 3;  // points = 18
console.log(points); // 18
```

#### -= Soustraire de la variable

```javascript
// Version longue
let solde = 100;
solde = solde - 25;
console.log(solde); // 75

// Version courte (même résultat)
let solde = 100;
solde -= 25;
console.log(solde); // 75

// Cas réel : Dépenser de l'argent
let budget = 1000;
budget -= 200; // Achat 1 (budget = 800)
budget -= 150; // Achat 2 (budget = 650)
budget -= 50;  // Achat 3 (budget = 600)
console.log(budget); // 600
```

#### *= Multiplier la variable

```javascript
// Version longue
let prix = 10;
prix = prix * 2;
console.log(prix); // 20

// Version courte
let prix = 10;
prix *= 2;
console.log(prix); // 20

// Cas réel : Augmentation de prix (inflation)
let prix_initial = 100;
prix_initial *= 1.1; // +10% = 110
prix_initial *= 1.1; // +10% = 121
console.log(prix_initial); // 121

// Cas réel : Augmentation de taille (zoom)
let taille = 16; // pixels
taille *= 1.5; // Plus grand de 50%
console.log(taille); // 24 pixels
```

#### /= Diviser la variable

```javascript
// Version longue
let total = 100;
total = total / 4;
console.log(total); // 25

// Version courte
let total = 100;
total /= 4;
console.log(total); // 25

// Cas réel : Réduction de prix
let prix = 100;
prix /= 2; // Moitié prix (50% de réduction)
console.log(prix); // 50

// Cas réel : Diminuer la taille (dézoom)
let zoom = 100; // %
zoom /= 2; // 50%
console.log(zoom); // 50
```

#### ++ Incrémenter (Ajouter 1)

**Ajoute 1 à la variable. Très courant dans les boucles.**

```javascript
let compteur = 0;
compteur++; // compteur = 1
compteur++; // compteur = 2
compteur++; // compteur = 3
console.log(compteur); // 3

// Équivalent à
let compteur = 0;
compteur += 1;
compteur += 1;
compteur += 1;
console.log(compteur); // 3

// Cas réel : Compter les visites
let visites = 0;
// Un visiteur arrive
visites++;
console.log(visites); // 1
// Un autre arrive
visites++;
console.log(visites); // 2
```

**Différence : ++ avant vs après** (pour avancés)

```javascript
let a = 5;
console.log(a++); // Affiche 5, puis a devient 6
console.log(a); // 6

let b = 5;
console.log(++b); // b devient 6, puis affiche 6
console.log(b); // 6

// En pratique, dans les boucles, ça ne change pas grand-chose
for (let i = 0; i < 3; i++) {
  console.log(i); // 0, 1, 2
}
```

#### -- Décrémenter (Enlever 1)

**Enlève 1 à la variable.**

```javascript
let age = 30;
age--; // age = 29
age--; // age = 28
console.log(age); // 28

// Équivalent à
let age = 30;
age -= 1;
age -= 1;
console.log(age); // 28

// Cas réel : Décompte
let temps = 10; // secondes
temps--; // 9
temps--; // 8
temps--; // 7
console.log(temps); // 7

// Cas réel : Réduire une ressource
let munitions = 30;
munitions--; // 29 (après un tir)
munitions--; // 28 (après un tir)
console.log(munitions); // 28
```

#### Tous les raccourcis (résumé)

```javascript
let x = 10;

x += 5;  // x = 15  (x = x + 5)
x -= 3;  // x = 12  (x = x - 3)
x *= 2;  // x = 24  (x = x * 2)
x /= 4;  // x = 6   (x = x / 4)
x %= 5;  // x = 1   (x = x % 5 = 6 % 5 = 1)
x++;     // x = 2   (x = x + 1)
x--;     // x = 1   (x = x - 1)

console.log(x); // 1
```

### Opérateurs de Comparaison - Comparer les valeurs (Pourquoi et Comment)

#### Pourquoi les opérateurs de comparaison existent

**Comparer** deux valeurs est fondamental en programmation. Vous avez besoin de poser des questions comme :
- "L'utilisateur est-il adulte ?" (age >= 18)
- "Le mot de passe est-il correct ?" (password === "monMotDePasse")
- "Le score est-il meilleur que le record ?" (score > record)

#### Le résultat : TOUJOURS true ou false

```javascript
// Ces expressions retournent TOUJOURS true ou false
console.log(5 > 3);      // true
console.log(5 === 5);    // true
console.log(5 === "5");  // false
console.log(5 !== 5);    // false

// Vous pouvez les stocker dans une variable
let estMajeur = age >= 18;    // true ou false
let estCorrect = password === "secret"; // true ou false
```

#### === Strictement égal (RECOMMANDÉ - Toujours utiliser celui-ci !)

**Vérifie que la valeur ET le type sont identiques.**

```javascript
console.log(5 === 5);       // true (même valeur, même type)
console.log(5 === "5");     // false ❌ (type différent ! nombre vs texte)
console.log(true === 1);    // false ❌ (type différent)
console.log(true === true); // true (même valeur, même type)
console.log(null === null); // true
console.log(undefined === undefined); // true
```

**Pourquoi === ?**
- C'est **prévisible** et **sûr**
- Pas de conversion bizarre
- C'est la **meilleure pratique** en JavaScript moderne

```javascript
// Cas réel : Vérifier le mot de passe
let motdepasse_saisi = "123456";
let motdepasse_correct = "123456";

if (motdepasse_saisi === motdepasse_correct) {
  console.log("Connecté !"); // S'affiche (les deux sont des textes)
}

// Cas réel : Vérifier un type
let age = 25;
if (age === 25) {
  console.log("Vous avez 25 ans");
}

// Cas réel : Vérifier un booléen
let estConnecte = true;
if (estConnecte === true) {
  console.log("L'utilisateur est connecté");
}
```

#### !== Strictement différent

**Vérife que la valeur OU le type sont différents.**

```javascript
console.log(5 !== "5");     // true ✅ (types différents)
console.log(5 !== 5);       // false (même valeur et type)
console.log(true !== 1);    // true ✅ (types différents)
console.log(null !== undefined); // true (types différents)
```

**Cas réel**

```javascript
// Vérifier que ce n'est pas un enfant
let age = 25;
if (age !== 0) {
  console.log("Pas un âge 0");
}

// Vérifier un statut
let statut = "actif";
if (statut !== "suspendu") {
  console.log("Le compte est utilisable");
}
```

#### == Égal (DÉCONSEILLÉ - À ÉVITER !)

**Vérifie SEULEMENT la valeur, pas le type. JavaScript le convertit automatiquement.**

```javascript
console.log(5 == "5");   // true ⚠️ (convertit "5" en nombre)
console.log(5 == 5);     // true
console.log(true == 1);  // true ⚠️ (convertit true en 1)
console.log(0 == false); // true ⚠️ (convertit false en 0)
console.log(null == undefined); // true ⚠️ (bizare !)
```

**Problème** : Ces conversions sont **imprévisibles** et causent des bugs.

```javascript
// Bug potentiel avec ==
let utilisateur = "0"; // L'utilisateur a entré "0"
if (utilisateur) {
  console.log("Utilisateur ID: " + utilisateur); // ✅ S'affiche
}

// Mais avec comparison bizarre
if (utilisateur == 0) {
  console.log("C'est un admin ?"); // ⚠️ S'affiche aussi ! Danger !
}
```

**Règle** : N'utilisez **JAMAIS** `==`. Toujours utiliser `===`.

#### != Différent (DÉCONSEILLÉ - À ÉVITER !)

**Comme `==` mais en négatif. Même problèmes de conversion.**

```javascript
console.log(5 != "5");   // false ⚠️ (les convertit, les trouve égaux)
console.log(5 != 5);     // false
console.log(true != 1);  // false ⚠️ (les convertit, les trouve égaux)
```

**Toujours utiliser `!==` à la place.**

#### < et > Inférieur et Supérieur

**Comparaison de nombres.**

```javascript
console.log(5 < 10);  // true
console.log(15 > 10); // true
console.log(5 > 10);  // false
console.log(10 > 10); // false (pas égal, c'est >=)
```

**Cas réels**

```javascript
// Vérifier si adulte
let age = 25;
if (age > 18) {
  console.log("Vous êtes adulte");
}

// Vérifier si le score est bon
let score = 85;
if (score > 80) {
  console.log("Bonne performance !");
}

// Vérifier une limite inférieure
let temperature = -5;
if (temperature < 0) {
  console.log("Attention : gel !");
}
```

#### <= et >= Inférieur ou égal / Supérieur ou égal

**Inclut l'égalité.**

```javascript
console.log(5 <= 10);  // true
console.log(10 <= 10); // true ✅ (égal compte)
console.log(15 <= 10); // false

console.log(15 >= 10); // true
console.log(10 >= 10); // true ✅ (égal compte)
console.log(5 >= 10);  // false
```

**Cas réels**

```javascript
// Être majeur : déjà 18 ou plus
let age = 18;
if (age >= 18) {
  console.log("Vous pouvez voter");
}

// Score passant : 60 ou plus
let note = 60;
if (note >= 60) {
  console.log("Vous avez réussi");
} else {
  console.log("Vous avez échoué");
}

// Dans une plage : entre 0 et 100
let score = 75;
if (score >= 0 && score <= 100) {
  console.log("Score valide");
}
```

#### Récapitulatif - Quelle comparaison utiliser ?

| Opérateur | À utiliser ? | Raison |
|-----------|-------------|--------|
| `===` | ✅ **OUI** | Sûr, prévisible, pas de conversion |
| `!==` | ✅ **OUI** | Inverse de === |
| `==` | ❌ **NON** | Conversions bizarres |
| `!=` | ❌ **NON** | Conversions bizarres |
| `>` | ✅ **OUI** | Clair et prévisible |
| `<` | ✅ **OUI** | Clair et prévisible |
| `>=` | ✅ **OUI** | Clair et prévisible |
| `<=` | ✅ **OUI** | Clair et prévisible |

**Au résumé** : Utilisez `===`, `!==`, `>`, `<`, `>=`, `<=`. Oubliez `==` et `!=`.

### Opérateurs Logiques - Combiner les conditions (Pourquoi et Comment)

#### Pourquoi les opérateurs logiques existent

**La vraie vie** requiert des conditions complexes :
- "Je peux acheter ce jeu" = Mon argent >= prix ET l'âge >= 12 (&&)
- "Je peux loger ici" = J'ai un appartement OU je peux dormir chez un ami (||)
- "Je peux compétir" = NOT (suis-je blessé ?) (!)

Sans opérateurs logiques, vous seriez bloqué.

#### && (ET/AND) - Toutes les conditions doivent être vraies

**Tous les conditions DOIVENT être true** pour que le résultat soit true.

```javascript
// Vrai ET Vrai = Vrai
console.log(true && true); // true

// Vrai ET Faux = Faux
console.log(true && false); // false

// Faux ET Faux = Faux
console.log(false && false); // false
```

**Tableau complet**

```
Condition1 | Condition2 | Result
-----------|------------|--------
true       | true       | true ✅
true       | false      | false ❌
false      | true       | false ❌
false      | false      | false ❌
```

**Cas réel 1 : Accès à un niveau du jeu**

```javascript
let argent = 500;
let prix_acces = 400;
let possede_clef = true;

// Conditions séparées
let assez_argent = argent >= prix_acces;    // true
let a_clef = possede_clef;                  // true

// Les deux conditions DOIVENT être vraies
if (assez_argent && a_clef) {
  console.log("Accès accordé !");
}
// S'affiche car argent (✅) ET clef (✅)

// Contre-exemple : pas assez d'argent
let argent = 300; // Trop peu
let prix_acces = 400;
let possede_clef = true;

if (argent >= prix_acces && possede_clef) {
  console.log("Accès accordé !"); // N'affiche PAS
}
// N'affiche pas car argent (❌) bien que clef (✅)
```

**Cas réel 2 : Vérifier un mot de passe**

```javascript
let motdepasse = "secret123";
let username = "ali";

// Vérifier QUE les deux sont corrects
if (username === "ali" && motdepasse === "secret123") {
  console.log("Connecté !");
}
// S'affiche car username (✅) ET motdepasse (✅)

// Si un seul est correct
if (username === "ali" && motdepasse === "incorrect") {
  console.log("Connecté !"); // N'affiche PAS
}
// N'affiche pas car username (✅) mais motdepasse (❌)
```

**Cas réel 3 : Vérifier une plage (entre deux nombres)**

```javascript
// Est-ce qu'une note est entre 70 et 100 ?
let note = 85;

if (note >= 70 && note <= 100) {
  console.log("Note valide"); // S'affiche
}
// note >= 70 (✅) ET note <= 100 (✅) = true

// Note trop basse
let note = 50;
if (note >= 70 && note <= 100) {
  console.log("Note valide"); // N'affiche PAS
}
// note >= 70 (❌) ET note <= 100 (✅) = false
```

#### || (OU/OR) - Au moins UNE condition doit être vraie

**Au MOINS une condition DOIT être true** pour que le résultat soit true.

```javascript
// Vrai OU Vrai = Vrai
console.log(true || true); // true

// Vrai OU Faux = Vrai
console.log(true || false); // true ✅ (une seule suffit !)

// Faux OU Faux = Faux
console.log(false || false); // false
```

**Tableau complet**

```
Condition1 | Condition2 | Result
-----------|------------|--------
true       | true       | true ✅
true       | false      | true ✅ (suffit d'une)
false      | true       | true ✅ (suffit d'une)
false      | false      | false ❌
```

**Cas réel 1 : Est-ce le weekend ?**

```javascript
let jour = "samedi";

// Jour = samedi OU jour = dimanche
if (jour === "samedi" || jour === "dimanche") {
  console.log("C'est le weekend !"); // S'affiche
}
// S'affiche car jour = "samedi" (✅)
// Pas besoin que ce soit dimanche aussi

// Jour = lundi
let jour = "lundi";
if (jour === "samedi" || jour === "dimanche") {
  console.log("C'est le weekend !"); // N'affiche PAS
}
// N'affiche pas car lundi est ni samedi (❌) ni dimanche (❌)
```

**Cas réel 2 : Qui peut regarder ce film ?**

```javascript
let age = 15;
let parentAutorisation = true;

// Condition : vous avez 18+ OU parent dit oui
if (age >= 18 || parentAutorisation) {
  console.log("Vous pouvez regarder"); // S'affiche
}
// S'affiche car age >= 18 (❌) mais parentAutorisation (✅)
// Un seul "oui" suffit !

// Cas : enfant SANS autorisation
let age = 15;
let parentAutorisation = false;

if (age >= 18 || parentAutorisation) {
  console.log("Vous pouvez regarder"); // N'affiche PAS
}
// N'affiche pas car age >= 18 (❌) ET parentAutorisation (❌)
```

**Cas réel 3 : Authentification (multiple façons)**

```javascript
let motdepasse_correct = false;
let tokenValide = true;
let sessionActive = false;

// On peut se connecter si : (mot de passe correct) OU (token valide) OU (session)
if (motdepasse_correct || tokenValide || sessionActive) {
  console.log("Authentification réussie"); // S'affiche
}
// S'affiche car tokenValide (✅)
// Les autres n'importent pas !
```

#### ! (NON/NOT) - Inverse la valeur

**`!true` = `false`, `!false` = `true`. C'est tout.**

```javascript
console.log(!true);  // false
console.log(!false); // true

// C'est l'inverse
console.log(!true === false);  // true
console.log(!false === true);  // true
```

**Cas réel 1 : Verificar si connecté**

```javascript
let estConnecte = false;

// Montrer le bouton login si NOT connecté
if (!estConnecte) {
  console.log("Afficher le bouton 'Se connecter'"); // S'affiche
}

// Montrer le profil si connecté
let estConnecte = true;
if (!estConnecte) {
  console.log("Afficher le bouton 'Se connecter'"); // N'affiche PAS
}
```

**Cas réel 2 : Existe-t-il ?**

```javascript
let email = ""; // Vide (falsy)

// Cas long
if (email !== "") {
  console.log("Email fourni");
}

// Cas court avec !
if (email) {
  console.log("Email fourni");
} else {
  console.log("Pas d'email"); // S'affiche (email = "")
}

// Ou directement
if (!email) {
  console.log("Pas d'email"); // S'affiche
}
```

**Cas réel 3 : Nier une condition complexe**

```javascript
let age = 10;

// Long
if (!(age >= 18)) {
  console.log("Vous êtes mineur");
}

// Court (meilleur)
if (age < 18) {
  console.log("Vous êtes mineur");
}
```

#### Combiner les trois : &&, ||, !

**Il est courant de combiner plusieurs opérateurs logiques.**

```javascript
let age = 25;
let emploi = true;
let ssEndettement = false;

// Pour acheter une maison : 
// age >= 18 ET emploi = true ET ssEndettement = false
if (age >= 18 && emploi && !ssEndettement) {
  console.log("Prêt accordé !"); // S'affiche
}

// Expliqué
// age >= 18       → true (✅)
// emploi          → true (✅)
// !ssEndettement  → !false = true (✅)
// true && true && true = true
```

**Cas complexe : Jouer un jeu**

```javascript
let suis_en_vie = true;
let munitions = 5;
let ai_pas_drame = false; // un drame = événement spécial

// Peux-je jouer ?
// Je suis vivant ET (j'ai des munitions OU pas de drame)
if (suis_en_vie && (munitions > 0 || ai_pas_drame)) {
  console.log("Partie en cours"); // S'affiche
}

// Expliqué
// suis_en_vie                    → true (✅)
// munitions > 0                  → 5 > 0 = true (✅)
// ai_pas_drame                   → false (❌)
// (munitions > 0 || ai_pas_drame) → (true || false) = true (✅)
// true && true = true (✅)
```

#### Résumé - Quand utiliser quoi

| Opérateur | Signifie | Quand l'utiliser |
|-----------|----------|-----------------|
| `&&` | Toutes les conditions | Exigences strictes (age 18+ ET avoir une pièce d'ID) |
| `\|\|` | Au moins une | Options (weekend OU vacances) |
| `!` | Inverse | Négation (pas connecté = !connecté) |

### Opérateur Ternaire (? :) - if/else en une ligne

#### Pourquoi l'opérateur ternaire

C'est une **façon courte** d'écrire `if/else` quand vous devez choisir entre deux valeurs.

```javascript
// Façon longue (if/else)
let age = 25;
let message;

if (age >= 18) {
  message = "Adulte";
} else {
  message = "Mineur";
}
console.log(message); // Adulte

// Façon courte (ternaire)
let age = 25;
let message = age >= 18 ? "Adulte" : "Mineur";
console.log(message); // Adulte
// Même résultat, une seule ligne !
```

#### Syntaxe

```
condition ? valeur_si_vraie : valeur_si_fausse
```

**Comment ça fonctionne** :
1. Évaluer la `condition`
2. Si `true` → utiliser la valeur avant `:`
3. Si `false` → utiliser la valeur après `:`

#### Exemples simples

```javascript
// Exemple 1 : Vérifier un booléen
let estConnecte = true;
let bouton = estConnecte ? "Déconnecter" : "Connecter";
console.log(bouton); // Déconnecter

// Exemple 2 : Vérifier une plage
let temperature = 25;
let climat = temperature > 20 ? "Chaud" : "Froid";
console.log(climat); // Chaud

// Exemple 3 : Pluriel
let nombre = 5;
let message = nombre === 1 ? "article" : "articles";
console.log(`${nombre} ${message}`); // 5 articles

// Exemple 4 : Vérifier un paiement
let prix = 100;
let solde = 150;
let peut_acheter = solde >= prix ? "Oui" : "Non";
console.log(peut_acheter); // Oui
```

#### Cas réels d'utilisation

**Cas 1 : Note avec classe CSS**

```javascript
let score = 85;
let couleur = score >= 80 ? "vert" : "rouge";
console.log(`Score: ${score} (${couleur})`); // Score: 85 (vert)
```

**Cas 2 : Attribuer un rôle**

```javascript
let age = 16;
let role = age >= 18 ? "Voter" : "Attendre";
console.log(role); // Attendre
```

**Cas 3 : Image de profile**

```javascript
let photo = utilisateur ? utilisateur.photo : "default.png";
```

**Cas 4 : Diminutif vs pluriel**

```javascript
let emails = 0;
let texte = emails === 1 ? "email" : "emails";
console.log(`${emails} ${texte}`); // 0 emails

emails = 1;
let texte = emails === 1 ? "email" : "emails";
console.log(`${emails} ${texte}`); // 1 email
```

#### Ternaire imbriqué (pour les cas plus complexes)

**Vous pouvez imbriquer les ternaires pour plus de trois choix.**

```javascript
// Attribuer une note
let score = 85;
let note = score >= 90 ? "A" : 
           score >= 80 ? "B" : 
           score >= 70 ? "C" : 
           score >= 60 ? "D" : "F";
console.log(note); // B

// Expliqué
// score >= 90 ? "A" → 85 >= 90 ? false, passage au suivant
// : score >= 80 ? "B" → 85 >= 80 ? true, retourne "B"
```

**Cas réel : État d'un utilisateur**

```javascript
let estConnecte = true;
let estModerateu = false;
let affiché;

if (!estConnecte) {
  affiché = "Bouton Login";
} else if (estModerateu) {
  affiché = "Tableau de bord Admin";
} else {
  affiché = "Profil utilisateur";
}

// Avec ternaire imbriquée
let affiché = !estConnecte ? "Bouton Login" : 
              estModerateu ? "Tableau de bord Admin" : 
              "Profil utilisateur";

console.log(affiché); // Profil utilisateur
```

#### Quand le PAS utiliser

**Le ternaire devient difficile à lire avec trop de conditions. Utilisez `if/else` à la place.**

```javascript
// ❌ Trop complexe avec ternaire
let resultat = cond1 ? val1 : cond2 ? val2 : cond3 ? val3 : cond4 ? val4 : val5;

// ✅ Meilleur avec if/else
if (cond1) {
  resultat = val1;
} else if (cond2) {
  resultat = val2;
} else if (cond3) {
  resultat = val3;
} else if (cond4) {
  resultat = val4;
} else {
  resultat = val5;
}
```

**RÈGLE** : Utilisez le ternaire pour **2 choix simples**. Pour plus, utilisez `if/else`.

---

## Les Structures de Contrôle

Les structures de contrôle permettent d'**exécuter du code conditionnellement** ou **plusieurs fois**.

### Conditions : if, else if, else - Exécuter du code CONDITIONNELLEMENT

#### Pourquoi les conditions existent

**La vraie vie est pleine de conditions** :
- "Je prends un parapluie SI il pleut"
- "Je peux conduire SI j'ai une licence ET je suis sobre"
- "Je paye tarif réduit SI j'ai moins de 12 ans"

Sans conditions, votre code exécuterait TOUT, toujours.

#### La condition if (SI)

**Exécuter du code SEULEMENT si une condition est vraie.**

```javascript
let age = 25;

// Si age >= 18, afficher le message
if (age >= 18) {
  console.log("Vous êtes adulte");
}
// S'affiche car age = 25, et 25 >= 18 est true

// Contre-exemple : age = 15
let age = 15;
if (age >= 18) {
  console.log("Vous êtes adulte");
}
// N'affiche PAS car age = 15, et 15 >= 18 est false
```

**Syntaxe**

```javascript
if (condition) {
  // Ce code n'exécute que si condition = true
}

// Exemple avec opérateur logique complexe
if (age >= 18 && solde >= 50) {
  console.log("Vous pouvez acheter");
}
```

**Cas réels**

```javascript
// Cas 1 : Vérifier un login
let motdepasse_saisi = "secret123";
let motdepasse_correct = "secret123";

if (motdepasse_saisi === motdepasse_correct) {
  console.log("Connecté !"); // S'affiche
}

// Cas 2 : Vérifier une limite d'âge
let age = 18;
if (age >= 18) {
  console.log("Vous pouvez voter"); // S'affiche
}

// Cas 3 : Vérifier une relation
let amis = ["Ali", "Bob", "Carol"];
let nom_recherche = "Bob";

if (amis.includes(nom_recherche)) {
  console.log(nom_recherche + " est dans la liste"); // S'affiche
}
```

**Important : Indentation et clarté**

```javascript
// ❌ Difficile à lire
if(age>=18)console.log("Adulte");

// ✅ Bien (clair et lisible)
if (age >= 18) {
  console.log("Adulte");
}

// ✅ Si une seule ligne, peut être accepté
if (age >= 18) console.log("Adulte");
```

#### if ... else (SI ... SINON)

**Si la condition est vraie : faire A. Sinon : faire B.**

```javascript
let age = 15;

if (age >= 18) {
  console.log("Adulte");
} else {
  console.log("Mineur");
}
// Affiche "Mineur" (car 15 < 18)
```

**Cas réels**

```javascript
// Cas 1 : Afficher différents boutons
let estConnecte = false;

if (estConnecte) {
  console.log("Afficher: Déconnecter");
} else {
  console.log("Afficher: Se connecter");
}
// Affiche "Afficher: Se connecter" (car estConnecte = false)

// Cas 2 : Message de panier vide
let nb_articles = 0;

if (nb_articles > 0) {
  console.log(`${nb_articles} articles`);
} else {
  console.log("Panier vide");
}
// Affiche "Panier vide"

// Cas 3 : Approbation d'un paiement
let solde = 100;
let montant = 50;

if (solde >= montant) {
  console.log("Paiement approuvé");
} else {
  console.log("Solde insuffisant");
}
// Affiche "Paiement approuvé"
```

#### if ... else if ... else (conditions multiples)

**Quand vous avez 3 choix ou plus.**

```javascript
let note = 85;

if (note >= 90) {
  console.log("A");
} else if (note >= 80) {
  console.log("B");
} else if (note >= 70) {
  console.log("C");
} else {
  console.log("F");
}
// Affiche "B" (car 85 >= 80)
```

**Important : Seul le PREMIER condition vraie s'exécute !**

Les autres `else if` et `else` ne s'exécutent PAS, même s'ils sont vrais.

```javascript
let age = 25;

if (age > 18) {           // true ✅
  console.log("Plus de 18");
} else if (age > 20) {    // true, mais n'exécute PAS (car if précédent était déjà true)
  console.log("Plus de 20");
} else if (age > 15) {    // true, mais n'exécute PAS
  console.log("Plus de 15");
}

// Résultat : Affiche SEULEMENT "Plus de 18"
```

**Cas réel : Système de prix**

```javascript
let nb_items = 100;
let prix;

if (nb_items >= 100) {
  prix = 5; // reduction de 50%
} else if (nb_items >= 50) {
  prix = 7; // reduction de 30%
} else if (nb_items >= 20) {
  prix = 8; // reduction de 20%
} else {
  prix = 10; // prix normal
}

console.log(prix); // 5 (car 100 >= 100 est true)
```

**Cas réel : Système de niveaux de jeu**

```javascript
let experience = 5000;
let niveau;

if (experience >= 10000) {
  niveau = 5;
} else if (experience >= 7000) {
  niveau = 4;
} else if (experience >= 4000) {
  niveau = 3;
} else if (experience >= 1000) {
  niveau = 2;
} else {
  niveau = 1;
}

console.log(niveau); // 3 (car 5000 >= 4000)
```

#### Blocs imbriqués (conditions dans les conditions)

**Vous pouvez mettre un `if` à l'intérieur d'un autre `if`.**

```javascript
let age = 25;
let solde = 100;

if (age >= 18) {
  console.log("Vous êtes adulte");
  
  if (solde >= 50) {
    console.log("Vous avez assez d'argent");
  } else {
    console.log("Solde insuffisant");
  }
} else {
  console.log("Vous êtes mineur");
}

// Résultat (age=25, solde=100):
// Vous êtes adulte
// Vous avez assez d'argent
```

**Important : Utilisez l'indentation pour montrer la nidification !**

```javascript
// ✅ Bon (indentation claire)
if (age >= 18) {
  if (solde >= 50) {
    console.log("OK");
  }
}

// ❌ Mauvais (pas d'indentation)
if (age >= 18) {
if (solde >= 50) {
console.log("OK");
}
}
```

**Cas réel : Validation d'un formulaire**

```javascript
let email = "test@example.com";
let password = "secure123";

if (email !== "") {
  console.log("Email fourni");
  
  if (password.length >= 8) {
    console.log("Mot de passe sûr");
  } else {
    console.log("Mot de passe trop court");
  }
} else {
  console.log("Email requis");
}

// Résultat:
// Email fourni
// Mot de passe sûr
```

### L'instruction switch - Choisir parmi BEAUCOUP de cas

#### Pourquoi switch existe

`switch` est une **alternative à if/elseif** quand vous avez **beaucoup de conditions avec la même variable**.

**Exemple sans switch (long et répétitif)** :

```javascript
let jour = "lundi";

if (jour === "lundi") {
  console.log("Début de semaine");
} else if (jour === "mardi") {
  console.log("Deuxième jour");
} else if (jour === "mercredi") {
  console.log("Milieu de semaine");
} else if (jour === "jeudi") {
  console.log("Presque weekend");
} else if (jour === "vendredi") {
  console.log("Fin de semaine");
} else if (jour === "samedi") {
  console.log("Weekend !");
} else if (jour === "dimanche") {
  console.log("Weekend !");
}
// Long, répétitif, difficile à lire
```

**Même chose avec switch (court)** :

```javascript
let jour = "lundi";

switch (jour) {
  case "lundi":
    console.log("Début de semaine");
    break;
  case "mardi":
    console.log("Deuxième jour");
    break;
  case "mercredi":
    console.log("Milieu de semaine");
    break;
  case "jeudi":
    console.log("Presque weekend");
    break;
  case "vendredi":
    console.log("Fin de semaine");
    break;
  case "samedi":
  case "dimanche":
    console.log("Weekend !");
    break;
  default:
    console.log("Jour inconnu");
}
// Plus lisible et concis
```

#### Syntaxe de base

```javascript
switch (expression) {
  case valeur1:
    // Code si expression === valeur1
    break;
  
  case valeur2:
    // Code si expression === valeur2
    break;
  
  default:
    // Code si aucun case ne correspond
}
```

#### Partie 1 : Les cas (case)

Chaque `case` teste UNE valeur.

```javascript
let fruit = "pomme";

switch (fruit) {
  case "pomme":
    console.log("Pomme trouvée");
    break;
  
  case "banane":
    console.log("Banane trouvée");
    break;
}

// Affiche "Pomme trouvée"
```

**Important : L'égalité utilise `===` (pas `==`)**

```javascript
let fruit = "pomme";

switch (fruit) {
  case "pomme": // ✅ fruit === "pomme" ? true
    console.log("C'est une pomme");
    break;
}
```

#### Partie 2 : break (TRÈS IMPORTANT !)

**`break` arrête le switch. SANS BREAK, le code continue au cas suivant !**

```javascript
// ❌ SANS break : Cas "fall-through" (continuer)
let fruit = "pomme";

switch (fruit) {
  case "pomme":
    console.log("Pomme");
    // OUPS ! Pas de break
  
  case "banane":
    console.log("Banane");
    break;
  
  case "orange":
    console.log("Orange");
    break;
}

// Affiche :
// Pomme
// Banane (même si ce n'est pas une banane !)
```

**Pourquoi ?** Sans `break`, JavaScript continue au **prochain cas**, peu importe.

```javascript
// ✅ AVEC break : Comportement normal
let fruit = "pomme";

switch (fruit) {
  case "pomme":
    console.log("Pomme");
    break; // ✅ Arrête le switch
  
  case "banane":
    console.log("Banane");
    break;
}

// Affiche SEULEMENT :
// Pomme
```

**Règle** : Toujours mettre un `break` après chaque `case` (sauf si vous faites un "fall-through" intentionnel).

#### Partie 3 : default (si aucun case ne correspond)

**Comme un `else` pour switch : exécuté si aucun case ne correspond.**

```javascript
let couleur = "violet";

switch (couleur) {
  case "rouge":
    console.log("Rouge");
    break;
  
  case "bleu":
    console.log("Bleu");
    break;
  
  default:
    console.log("Couleur inconnue");
}

// Affiche "Couleur inconnue" (car violet n'existe pas)
```

**Cas réel : Convertir un code en message**

```javascript
let code_erreur = 404;

switch (code_erreur) {
  case 200:
    console.log("OK");
    break;
  case 404:
    console.log("Pas trouvé");
    break;
  case 500:
    console.log("Erreur serveur");
    break;
  default:
    console.log("Code inconnu");
}

// Affiche "Pas trouvé"
```

#### Cas spécial : Grouper les cases (fall-through intentionnel)

Quand plusieurs cas doivent faire la **même chose**, groupez-les.

```javascript
let jour = "samedi";

switch (jour) {
  case "samedi":
  case "dimanche":
    console.log("C'est le weekend !");
    break;
  
  case "lundi":
  case "mardi":
  case "mercredi":
  case "jeudi":
  case "vendredi":
    console.log("C'est un jour de semaine");
    break;
}

// Affiche "C'est le weekend !"
// (exécute le code du "dimanche" même si jour = "samedi")
```

**Comment ça fonctionne** :
- jour = "samedi"
- JavaScript teste case "samedi" → c'est vrai
- Pas de `break`, alors le code continue...
- Exécute le code du case "dimanche"
- Rencontre `break` → arrête

#### Cas réel complet : Système de rôles

```javascript
let role = "admin";
let permissions;

switch (role) {
  case "admin":
    permissions = ["lire", "écrire", "supprimer", "gérer_utilisateurs"];
    break;
  
  case "modérateur":
    permissions = ["lire", "écrire", "supprimer"];
    break;
  
  case "utilisateur":
    permissions = ["lire", "écrire"];
    break;
  
  case "invité":
    permissions = ["lire"];
    break;
  
  default:
    permissions = [];
}

console.log(permissions);
// Affiche : ["lire", "écrire", "supprimer", "gérer_utilisateurs"]
```

#### Quand utiliser switch vs if/else

| Situation | À utiliser |
|-----------|-----------|
| 1-2 conditions simples | **if/else** |
| 3+ comparaisons avec LA MÊME variable | **switch** |
| Conditions complexes | **if/else** |
| Tester plusieurs variables | **if/else** |

```javascript
// ✅ Bon switch (une seule variable testée)
switch (jour) {
  case "samedi":
  case "dimanche":
    console.log("Weekend");
    break;
}

// ❌ Mauvais switch (variable différente)
switch (age) {
  case age >= 18:  // ❌ Ce n'est pas une valeur, c'est une expression
    console.log("Adulte");
    break;
}

// ✅ Utiliser if/else pour ça
if (age >= 18) {
  console.log("Adulte");
}
```

### Les Boucles : Répéter du Code - EXTRÊMEMENT IMPORTANT

#### Pourquoi les boucles existent

Imaginez que vous devez afficher les nombres 1 à 1000. Sans boucles, vous écririez :

```javascript
console.log(1);
console.log(2);
console.log(3);
// ... 997 autres lignes ...
console.log(1000);
```

**AVEC UNE BOUCLE** :

```javascript
for (let i = 1; i <= 1000; i++) {
  console.log(i);
}
```

3 lignes au lieu de 1000 ! Les boucles **éliminent la répétition**.

#### La boucle for (la plus courante)

**Répéter du code un nombre de fois CONNU.**

```javascript
// Afficher les nombres 0, 1, 2, 3, 4
for (let i = 0; i < 5; i++) {
  console.log(i);
}

// Affichage :
// 0
// 1
// 2
// 3
// 4
```

**Syntaxe complète** :

```javascript
for (initialisation ; condition ; incrémentation) {
  // Code à répéter
}
```

| Partie | Raison | Exemple |
|--------|--------|---------|
| **Initialisation** | Créer le compteur | `let i = 0` |
| **Condition** | Quand arrêter | `i < 5` |
| **Incrémentation** | Modifier le compteur | `i++` |

**Étapes détaillées** :

```javascript
for (let i = 0; i < 3; i++) {
  console.log("i = " + i);
}

// Exécution :
// 1. Initialisation : i = 0
// 2. Vérifier condition : 0 < 3 ? OUI
// 3. Exécuter code : console.log("i = 0")
// 4. Incrémenter : i++ → i = 1
// 5. Vérifier condition : 1 < 3 ? OUI
// 6. Exécuter code : console.log("i = 1")
// 7. Incrémenter : i++ → i = 2
// 8. Vérifier condition : 2 < 3 ? OUI
// 9. Exécuter code : console.log("i = 2")
// 10. Incrémenter : i++ → i = 3
// 11. Vérifier condition : 3 < 3 ? NON
// 12. Sortir de la boucle

// Affichage :
// i = 0
// i = 1
// i = 2
```

**Variantes courantes** :

```javascript
// De 1 à 5 (inclusive)
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
// 1, 2, 3, 4, 5

// De 10 à 0 (compte à rebours)
for (let i = 10; i >= 0; i--) {
  console.log(i);
}
// 10, 9, 8, ..., 1, 0

// Sauter de 2 en 2
for (let i = 0; i < 10; i += 2) {
  console.log(i);
}
// 0, 2, 4, 6, 8

// Sauter de 3 en 3
for (let i = 0; i <= 20; i += 3) {
  console.log(i);
}
// 0, 3, 6, 9, 12, 15, 18
```

**Cas réels de for** :

```javascript
// Cas 1 : Afficher une table de multiplication
let nombre = 7;
for (let i = 1; i <= 10; i++) {
  console.log(`${nombre} x ${i} = ${nombre * i}`);
}
// 7 x 1 = 7
// 7 x 2 = 14
// ...
// 7 x 10 = 70

// Cas 2 : Créer un tableau de nombres pairs
let pairs = [];
for (let i = 1; i <= 10; i++) {
  if (i % 2 === 0) {
    pairs.push(i);
  }
}
console.log(pairs); // [2, 4, 6, 8, 10]

// Cas 3 : Calculer la somme 1+2+3+...+100
let somme = 0;
for (let i = 1; i <= 100; i++) {
  somme = somme + i;
  // ou : somme += i;
}
console.log(somme); // 5050
```

#### La boucle while (Répéter TANT QUE)

**Répéter tant qu'une condition est vraie (nombre de fois INCONNU).**

```javascript
let nombre = 1;

while (nombre < 5) {
  console.log(nombre);
  nombre++; // IMPORTANT : augmenter pour éviter l'infini
}

// Affichage :
// 1
// 2
// 3
// 4
```

**Différence for vs while** :

```javascript
// FOR : Vous savez COMBIEN DE FOIS
for (let i = 0; i < 5; i++) {
  console.log(i); // 5 fois exactement
}

// WHILE : Vous savez JUSQU'À QUAND (condition)
let i = 0;
while (i < 5) {  // Répéter tant que i < 5
  console.log(i);
  i++;
}
```

**Cas réels de while** :

```javascript
// Cas 1 : Jeu de devinette - répéter jusqu'à bonne réponse
let secret = 42;
let essai = prompt("Devinez le nombre");

while (essai != secret) {
  essai = prompt("Mauvais, réessayez");
}
console.log("Bravo !");

// Cas 2 : Trouver le premier nombre divisible
let numero = 1;
while (numero % 7 !== 0) {
  numero++;
}
console.log(numero); // 7 (premiers nombre divisible par 7)

// Cas 3 : Attendre qu'un utilisateur appuie sur Arrêt
let continuer = true;
while (continuer) {
  let reponse = prompt("Continuer ? (oui/non)");
  if (reponse === "non") {
    continuer = false;
  }
}
```

#### La boucle do...while (Faire AU MOINS une fois)

**Exécute le code AU MOINS UNE FOIS, même si la condition est fausse.**

```javascript
let nombre = 0;

do {
  console.log(nombre);
  nombre++;
} while (nombre < 3);

// Affichage :
// 0
// 1
// 2
```

**Différence while vs do...while** :

```javascript
// WHILE : teste la condition AVANT
let x = 10;
while (x < 5) {
  console.log(x); // N'EXÉCUTE PAS (10 < 5 est false)
}

// DO WHILE : teste APRÈS, donc exécute au moins une fois
let y = 10;
do {
  console.log(y); // EXÉCUTE UNE FOIS (10)
} while (y < 5);
```

**Cas réels de do...while** :

```javascript
// Cas 1 : Jeu où on veut au moins une tentative
let score = 0;

do {
  let reponse = prompt("Quelle est la capitale de la France ?");
  if (reponse === "Paris") {
    score++;
    console.log("Correct !");
  } else {
    console.log("Faux");
  }
} while (score < 3); // Continuer jusqu'à 3 bonnes réponses

// Cas 2 : Menu qui s'affiche au moins une fois
let choix;
do {
  choix = prompt("1:Start 2:Options 3:Quit");
  if (choix === "1") console.log("Jeu lancé");
  if (choix === "2") console.log("Options ouvertes");
} while (choix !== "3");
```

#### Boucler sur un tableau avec forEach

**Une boucle spéciale pour les tableaux (vous verrez plus tard).**

```javascript
let couleurs = ["rouge", "bleu", "vert"];

// Ancienne façon (avec for et indice)
for (let i = 0; i < couleurs.length; i++) {
  console.log(couleurs[i]);
}

// Nouvelle façon (forEach)
couleurs.forEach(couleur => {
  console.log(couleur);
});

// Les deux affichent :
// rouge
// bleu
// vert
```

#### Choisir la bonne boucle

| Boucle | Quand l'utiliser | Exemple |
|--------|------------------|---------|
| **for** | Nombre d'itérations CONNU | Afficher 1 à 100 |
| **while** | Nombre d'itérations INCONNU | Copier tant que true |
| **do...while** | Au moins UNE exécution garantie | Menu (affiche au moins une fois) |
| **forEach** | Itérer sur un tableau | Pour chaque élément d'une liste |

### break et continue - Contrôler les boucles

#### break : Sortir IMMÉDIATEMENT de la boucle

**`break` arrête la boucle avant qu'elle ne finisse normalement.**

```javascript
// Afficher 0 à 10, mais arrêter à 5
for (let i = 0; i <= 10; i++) {
  if (i === 5) {
    break; // Arrête la boucle
  }
  console.log(i);
}

// Affichage :
// 0
// 1
// 2
// 3
// 4
// (5 et les suivants ne s'affichent PAS)
```

**Pourquoi utiliser break ?**
- **Chercher une valeur** et arrêter dès qu'on la trouve
- **Éviter le traitement inutile** quand le résultat est déjà trouvé
- **Économiser les ressources** au lieu de continuer inutilement

**Cas réel 1 : Chercher dans une liste**

```javascript
let utilisateurs = ["Alice", "Bob", "Carol", "David"];
let cherche = "Carol";
let trouve = false;

for (let i = 0; i < utilisateurs.length; i++) {
  if (utilisateurs[i] === cherche) {
    console.log("Trouvé à l'indice " + i);
    trouve = true;
    break; // Arrête, pas besoin de continuer
  }
}

// Affichage :
// Trouvé à l'indice 2
// (N'a pas besoin de vérifier David)
```

**Cas réel 2 : Trouver la première occurrence**

```javascript
let nombres = [1, 3, 5, 2, 7, 4, 6];
let premier_pair;

for (let num of nombres) {
  if (num % 2 === 0) { // Si pair
    premier_pair = num;
    console.log("Premier pair : " + num);
    break; // Arrête dès trouvé
  }
}

// Affichage :
// Premier pair : 2
```

**Cas réel 3 : Jeu - gagner et arrêter**

```javascript
let objectif = 100;
let points = 0;

for (let i = 0; i < 1000; i++) { // Boucle jusqu'à 1000
  points += Math.random() * 50;
  console.log("Points : " + Math.floor(points));
  
  if (points >= objectif) {
    console.log("VICTOIRE !");
    break; // Arrête si on a 100 points
  }
}
// Une fois 100 points atteints, la boucle s'arrête
```

#### continue : Sauter CETTE itération

**`continue` saute le reste du code POUR CETTE ITÉRATION SEULEMENT, puis continue la boucle.**

```javascript
// Afficher les nombres, sauf 2
for (let i = 0; i < 5; i++) {
  if (i === 2) {
    continue; // Saute cette itération
  }
  console.log(i);
}

// Affichage :
// 0
// 1
// 3
// 4
// (2 est skippé)
```

**Pourquoi utiliser continue ?** 
- **Ignorer les cas inutiles** (ex: les nombres impairs si on veut les pairs)
- **Éviter l'imbrication trop profonde** de conditions
- **Clarifier le code** (plus facile à lire)

**Cas réel 1 : Afficher seulement les pairs**

```javascript
// Mauvais : imbrication profonde
for (let i = 1; i <= 10; i++) {
  if (i % 2 === 0) {
    console.log(i);
  }
}

// Meilleur : utiliser continue
for (let i = 1; i <= 10; i++) {
  if (i % 2 !== 0) { // Si impair
    continue; // Saute
  }
  console.log(i); // Affiche seulement les pairs
}

// Affichage :
// 2
// 4
// 6
// 8
// 10
```

**Cas réel 2 : Ignorer les utilisateurs inactifs**

```javascript
let utilisateurs = [
  { nom: "Alice", actif: true },
  { nom: "Bob", actif: false },
  { nom: "Carol", actif: true },
  { nom: "David", actif: false }
];

for (let user of utilisateurs) {
  if (!user.actif) { // Si inactif
    continue; // Saute ce user
  }
  console.log(user.nom + " est actif");
}

// Affichage :
// Alice est actif
// Carol est actif
// (Bob et David sont skippés)
```

**Cas réel 3 : Traitement avec filtrage**

```javascript
let prix_articles = [5, 0, 10, 0, 8, 0, 15];
let total = 0;

for (let prix of prix_articles) {
  if (prix === 0) { // Ignorer les articles vides
    continue;
  }
  total += prix;
  console.log("Prix : " + prix);
}

console.log("Total : " + total); // 38

// Affichage :
// Prix : 5
// Prix : 10
// Prix : 8
// Prix : 15
// Total : 38
```

#### break vs continue vs fin normale

| Situation | Résultat |
|-----------|----------|
| **Fin normale de boucle** | Boucle finit quand condition = false |
| **break** | Arrête immédiatement, sort de la boucle |
| **continue** | Saute le reste du code CETTE itération, puis continue |

```javascript
for (let i = 0; i < 5; i++) {
  if (i === 2) continue; // Saute l'itération i=2
  if (i === 4) break;    // Arrête quand i=4
  console.log(i);
}

// Affichage :
// 0
// 1
// 3
// (2 est skippé avec continue,
//  4 arrête avec break - donc 4 ne s'affiche pas)
```

#### Différence avec return (avancé)

⚠️ Ne confondez pas `break`/`continue` avec `return` :
- **break** : Sort de la BOUCLE SEULEMENT
- **continue** : Saute cette ITÉRATION de la boucle
- **return** : Arrête la FONCTION ENTIÈRE (vous verrez plus tard)

```javascript
function exemple() {
  for (let i = 0; i < 5; i++) {
    if (i === 3) {
      return; // Arrête la FONCTION, pas juste la boucle
    }
    console.log(i);
  }
  console.log("Code après boucle"); // N'exécute PAS (à cause du return)
}

// Affichage :
// 0
// 1
// 2
```

### Les Boucles Infinies (À ÉVITER)

Une boucle infinie s'exécute **pour toujours** et fige le navigateur.

```javascript
// ❌ BOUCLE INFINIE
while (true) {
  console.log("Pour toujours !");
  // Pas de break à la fin
}

// ❌ BOUCLE INFINIE
for (let i = 0; ; i++) {
  console.log(i);
  // Pas de condition de fin
}
```

**Comment s'échapper d'une boucle infinie** ?
Appuyez sur `Ctrl + C` dans le terminal (ou fermez la tab du navigateur).

---


---

## Les Fonctions

### Qu'est-ce qu'une fonction ?

Une fonction est un **bloc de code réutilisable** qui effectue une tâche spécifique. C'est comme une "recette" que vous pouvez appeler plusieurs fois sans la réécrire.

**Analogie du monde réel** :
Imaginez une recette de gâteau. Vous l'écrivez une seule fois, puis chaque fois que vous voulez faire un gâteau, vous suivez cette recette. Vous ne réécrivez pas les instructions à chaque fois.

```javascript
// Recette (fonction)
function faireDuCafe() {
  console.log("1. Mettre de l'eau");
  console.log("2. Mettre du café");
  console.log("3. Verser la'eau chaude");
  console.log("4. Le café est prêt !");
}

// Utiliser la recette plusieurs fois
faireDuCafe(); // Affiche les 4 lignes
faireDuCafe(); // Affiche les 4 lignes encore
faireDuCafe(); // Affiche les 4 lignes encore
```

**Pourquoi utiliser des fonctions ?**
1. **Réutilisabilité** : Écrivez une fois, utilisez plusieurs fois
2. **Clarté** : Organisez votre code en morceaux logiques
3. **Maintenance** : Changer la fonction = changer tous les appels
4. **Modularité** : Chaque fonction fait UNE chose

### Les 3 Façons de Déclarer une Fonction

#### 1. Fonction Déclaration (function)

C'est la façon "classique" et **la plus lisible**.

```javascript
// Déclaration
function saluer() {
  console.log("Bonjour !");
}

// Appel
saluer(); // Affiche : Bonjour !
saluer(); // Affiche : Bonjour !
```

**Syntaxe complète** :
```javascript
function nomDeLaFonction(parametre1, parametre2) {
  // Code à exécuter
  return valeur; // Optionnel
}
```

**Points clés** :
- Commence par le mot-clé `function`
- Le nom doit décrire ce qu'elle fait
- Les parenthèses `()` contiennent les paramètres
- Les accolades `{}` contiennent le code
- `return` est optionnel

#### 2. Fonction Expression

Une fonction stockée dans une variable.

```javascript
// Expression : elle est stockée dans une variable
const carre = function(x) {
  return x * x;
};

console.log(carre(5)); // Affiche : 25
```

**Différence avec la déclaration** :
```javascript
// Déclaration : accessible AVANT d'être déclarée (hoisting)
console.log(addition(5, 3)); // Affiche : 8

function addition(a, b) {
  return a + b;
}

// Expression : NON accessible avant d'être déclarée
console.log(multiplication(5, 3)); // ❌ ERREUR

const multiplication = function(a, b) {
  return a * b;
};
```

**Pourquoi ?** Les déclarations saut ("hoisting") sont hissées au top, mais pas les expressions.

#### 3. Fonctions Fléchées (Arrow Functions) - ES6

Une syntaxe plus **courte** et **moderne**.

```javascript
// Syntaxe complète
const dire = (message) => {
  console.log(message);
};

dire("Bonjour"); // Affiche : Bonjour

// Syntaxe courte (une seule ligne)
const carre = (x) => x * x;
console.log(carre(5)); // Affiche : 25

// Sans paramètres
const saluer = () => console.log("Coucou");
saluer(); // Affiche : Coucou

// Un seul paramètre (parenthèses optionnelles)
const double = x => x * 2;
console.log(double(10)); // Affiche : 20
```

**Comparaison des 3 syntaxes** :

```javascript
// 1. Déclaration (classique)
function additionner(a, b) {
  return a + b;
}

// 2. Expression (variable + function)
const additionner = function(a, b) {
  return a + b;
};

// 3. Arrow function (moderne)
const additionner = (a, b) => a + b;

// Les 3 fonctionnent identiquement
console.log(additionner(5, 3)); // 8
```

**Quand les utiliser ?**
- **Déclaration** : Fonctions principales, lisibilité maximale
- **Expression** : Fonctions anonymes, callbacks
- **Arrow** : Callbacks courtes, moderne, équipes expertes

**Important sur this dans les arrow functions** :
```javascript
let voiture = {
  marque: "Tesla",
  afficherMarque: function() {
    console.log(this.marque); // Affiche : Tesla
  },
  afficherMarqueArrow: () => {
    console.log(this.marque); // Affiche : undefined (this != voiture)
  }
};

voiture.afficherMarque(); // Bon
voiture.afficherMarqueArrow(); // Pas bon - don't use arrow for methods
```

### Paramètres et Arguments : Les Bases

**Différence importante** :
- **Paramètres** : Variables dans la définition de la fonction
- **Arguments** : Valeurs passées quand on l'appelle

```javascript
// a et b = PARAMÈTRES
function ajouter(a, b) {
  return a + b;
}

// 5 et 3 = ARGUMENTS
ajouter(5, 3);
```

### Paramètres : Tous les Cas Possibles

#### Pas de paramètres

```javascript
function crier() {
  console.log("AAAAAAH !");
}

crier(); // Affiche : AAAAAAH !
```

#### Un paramètre

```javascript
function crier(texte) {
  console.log(texte + " !");
}

crier("HELLO"); // Affiche : HELLO !
crier("AU REVOIR"); // Affiche : AU REVOIR !
```

#### Plusieurs paramètres

```javascript
function presenter(nom, age, ville) {
  console.log("Je suis " + nom);
  console.log("J'ai " + age + " ans");
  console.log("J'habite à " + ville);
}

presenter("Ali", 25, "Paris");
// Affiche :
// Je suis Ali
// J'ai 25 ans
// J'habite à Paris
```

**⚠️ Attention** : L'ordre est IMPORTANT !

```javascript
presenter("Alice", 30, "Lyon");  // Correct : nom, age, ville
presenter(30, "Alice", "Lyon");  // ❌ Faux : l'âge est mis dans le nom !
```

#### Paramètres par défaut

Si un paramètre n'est pas passé, utiliser une valeur par défaut.

```javascript
function saluer(nom = "Ami", emoji = "😊") {
  console.log("Bonjour " + nom + " " + emoji);
}

saluer("Alice", "❤️"); // Affiche : Bonjour Alice ❤️
saluer("Bob");         // Affiche : Bonjour Bob 😊
saluer();              // Affiche : Bonjour Ami 😊
```

**Cas réel** :
```javascript
function login(email, password, rememberMe = false) {
  if (rememberMe) {
    // Sauvegarder les données
    console.log("Données sauvegardées");
  }
  // Logique de connexion
}

login("ali@email.com", "pass123", true);  // Sauvegarde
login("bob@email.com", "pass456");        // Pas de sauvegarde (false défaut)
```

#### Rest Parameters (...) - Nombre illimité de paramètres

Parfois, vous ne savez pas combien de paramètres vous aurez.

```javascript
// Additionner n'importe combien de nombres
function additionner(...nombres) {
  let total = 0;
  nombres.forEach(nombre => {
    total += nombre;
  });
  return total;
}

console.log(additionner(1, 2, 3));          // Affiche : 6
console.log(additionner(10, 20));           // Affiche : 30
console.log(additionner(5, 10, 15, 20, 25)); // Affiche : 75
```

**Mélanger paramètres réguliers et rest** :

```javascript
function creerMessage(titre, ...paragraphes) {
  console.log("=== " + titre + " ===");
  paragraphes.forEach(para => {
    console.log(para);
  });
}

creerMessage(
  "Mon Article",
  "Le premier paragraphe",
  "Le deuxième paragraphe",
  "Le troisième paragraphe"
);

// Affiche :
// === Mon Article ===
// Le premier paragraphe
// Le deuxième paragraphe
// Le troisième paragraphe
```

**À l'intérieur, `nombres` est un tableau !** Vous pouvez utiliser `.forEach()`, `.map()`, etc.

### Return : Retourner une Valeur

Le mot-clé `return` :
1. **Envoie une valeur** en retour
2. **Sort immédiatement** de la fonction

#### Sans return (undefined)

```javascript
function afficher() {
  console.log("Coucou");
  // Pas de return
}

let resultat = afficher(); // Affiche : Coucou
console.log(resultat);     // Affiche : undefined
```

#### Avec return

```javascript
function doubler(x) {
  return x * 2; // Envoie la value
}

let resultat = doubler(5);
console.log(resultat); // Affiche : 10
```

#### Return arrête la fonction

```javascript
function verifier(age) {
  if (age >= 18) {
    return "Adulte"; // Sort ici
  }
  console.log("Mineur"); // Cette ligne NE S'EXÉCUTE PAS si age >= 18
  return "Info affichée";
}

console.log(verifier(25)); // Affiche à l'écran: "Adulte", console.log ne s'exécute pas
console.log(verifier(15)); // Affiche "Mineur" ET retourne "Info affichée"
```

#### Return peut être complexe

```javascript
// Retourner un calcul
function calculerPrix(montant, taxe) {
  return montant + (montant * taxe / 100);
}

console.log(calculerPrix(100, 20)); // Affiche : 120

// Retourner un objet
function creerPersonne(nom, age) {
  return {
    nom: nom,
    age: age,
    presentation: function() {
      return "Je suis " + this.nom + " et j'ai " + this.age + " ans";
    }
  };
}

let p = creerPersonne("Alice", 30);
console.log(p.presentation()); // J'habite Alice et j'ai 30 ans

// Retourner un tableau
function genererNombres(n) {
  let tableau = [];
  for (let i = 1; i <= n; i++) {
    tableau.push(i);
  }
  return tableau;
}

console.log(genererNombres(5)); // [1, 2, 3, 4, 5]

// Retourner une autre fonction (avancé)
function calculatrice(operation) {
  if (operation === "addition") {
    return (a, b) => a + b;
  } else if (operation === "multiplication") {
    return (a, b) => a * b;
  }
}

let additionner = calculatrice("addition");
console.log(additionner(5, 3)); // 8
```

### Scope (Portée) - FONDAMENTAL À COMPRENDRE

#### Pourquoi la portée existe ?

Sans portée, TOUS les noms de variables se chaperaient.

```javascript
// ❌ CAUCHEMAR  (sans scope)
var nom = "Alice"; // Globale
function afficher() {
  var nom = "Bob"; // Locale (mais ils se confondent)
}

// Qui est `nom` ? Alice ou Bob ?
// C'est un désastre !
```

La **portée** sépare les variables. Chaque fonction a son propre **contexte**.

#### Scope Global

Une variable créée **en dehors** d'une fonction est accessible **partout** (attention : mauvaise pratique).

```javascript
// Global scope
let nom = "Alice"; // Accessible partout

function afficher() {
  console.log(nom); // Alice (accès OK)
}

afficher(); // Affiche : Alice
console.log(nom); // Affiche : Alice

// ⚠️ PROBLÈME : N'importe qui peut modifier nom
nom = "Bob"; // Oups ! Changé par accident
afficher(); // Affiche : Bob
```

**MAUVAISE PRATIQUE** : Utiliser les variables globales crée de la confusion et des bugs.

```javascript
// ❌ MAUVAIS : Trop de globales
var compteur = 0;
var resultat = "";
var total = 0;

function faireUnTruc() {
  compteur++;
  resultat = "OK";
  total += compteur;
}

// N'importe où dans le code
compteur = -999; // Bug !
```

#### Scope Local (Function Scope)

Une variable créée **à l'intérieur** d'une fonction n'existe que dans cette fonction.

```javascript
function maFonction() {
  // Local scope
  let secret = "Mon secret";
  console.log(secret); // OK
}

maFonction(); // Affiche : Mon secret
console.log(secret); // ❌ ERREUR : ReferenceError: secret is not defined
```

**Avantage** : Chaque fonction a ses propres variables. Pas de conflit.

```javascript
function creerCompteur1() {
  let count = 0; // Locale à creerCompteur1
  count++;
  console.log(count); // 1
}

function creerCompteur2() {
  let count = 0; // Locale à creerCompteur2 (DIFFÉRENTE !)
  count += 10;
  console.log(count); // 10
}

creerCompteur1(); // 1
creerCompteur2(); // 10

// Les deux count sont DIFFÉRENTES !
```

#### Block Scope (let et const)

Les variables `let` et `const` sont limitées au **bloc** (entre `{}`).

```javascript
function exemple() {
  let x = 1; // Function scope
  
  if (true) {
    let y = 2; // Block scope : accessible seulement dans le if
    console.log(x); // 1 OK
    console.log(y); // 2 OK
  }
  
  console.log(x); // 1 OK
  console.log(y); // ❌ ERREUR : y n'existe pas ici
}
```

**IMPORTANT** : `var` NE RESPECTE PAS le block scope !

```javascript
function exemple() {
  if (true) {
    var x = 1; // var ignore les blocs !
    let y = 2; // let respecte les blocs
  }
  
  console.log(x); // 1 (var "remonte" au scope de la fonction)
  console.log(y); // ReferenceError (let est limité au if)
}
```

**RÈGLE** : Utilisez TOUJOURS `let` et `const`, jamais `var` !

```javascript
// ❌ MAUVAIS : var
function mauvais() {
  var count = 0;
  // var remonte au scope de la fonction
}

// ✅ BON : let
function bon() {
  let count = 0;
  // let est limité au bloc
}
```

#### Scope Imbriqué (Nested Scope)

Les fonctions internes peuvent accéder aux variables externes. C'est l'essence des **closures**.

```javascript
let x = 10; // Scope 1 : Global

function externe() {
  let y = 20; // Scope 2 : Fonction externe
  
  function interne() {
    let z = 30; // Scope 3 : Fonction interne
    
    console.log(x); // OK (remonte 2 niveaux)
    console.log(y); // OK (remonte 1 niveau)
    console.log(z); // OK (local)
  }
  
  interne();
  
  console.log(z); // ❌ ERREUR : z n'existe que dans interne()
  console.log(y); // OK (local)
}

externe();
```

**Hiérarchie de portées** :

```
Scope global
  └─ Fonction externe
      ├─ Accès à : x
      └─ Fonction interne
          ├─ Accès à : x, y
          └─ Variables locales : z
```

#### Shadowing (Masquage de variables)

Quand une variable locale a le même nom qu'une variable externe.

```javascript
let nom = "Globale";

function test() {
  let nom = "Locale"; // Masque (shadow) la variable globale
  console.log(nom); // Globale
}

test(); // Affiche : Locale
console.log(nom); // Affiche : Globale (la variable globale n'est pas changée)
```

**Pourquoi ?** Quand JavaScript cherche une variable, il commence par le scope local, puis remonte.

```javascript
let x = 1;

function f1() {
  let x = 2; // Masque x global
  
  function f2() {
    let x = 3; // Masque x de f1
    console.log(x); // 3
  }
  
  f2();
  console.log(x); // 2
}

f1();
console.log(x); // 1

// Chaque niveau a sa propre version de x
```

#### Temporal Dead Zone (TDZ) - Piège courant avec let/const

```javascript
// ❌ ERREUR
console.log(x); // ReferenceError: Cannot access 'x' before initialization
let x = 5;

// Au lieu de :
// ✅ OK
var x = 5;
console.log(x); // undefined (var remonte, initialisé à undefined)
```

**Pourquoi ?** `let` et `const` ne sont pas initialisés avant d'être déclarés.

```javascript
console.log(typeof x); // undefined (var)
var x = 5;

console.log(typeof y); // ReferenceError (let)
let y = 5;
```

#### Cas pratique : Éviter les erreurs avec le scope

```javascript
// ❌ MAUVAIS : Portée floue
let total = 0; // Global

function additionner(a, b) {
  total = a + b; // Modifie la variable globale (dangereux)
  return total;
}

function afficher() {
  console.log(total); // Dépend ce que d'autres ont fait
}

// ✅ BON : Portée claire
function additionner(a, b) {
  let resultat = a + b; // Local (encapsulé)
  return resultat;
}

function afficher(nombre) {
  console.log(nombre); // Reçoit les données en paramètre
}

let resultat = additionner(5, 3);
afficher(resultat);
```

**RÈGLES** :
1. Minimiser les variables globales
2. Utiliser les variables locales
3. Passer les données en **paramètres**
4. Retourner les résultats
5. Utiliser `let` et `const` (jamais `var`)


### Closures (Fonction qui "capture" les variables) - TRÈS IMPORTANT

#### Qu'est-ce qu'une closure ?

Une **closure** est une fonction qui **se souvient** des variables du contexte dans lequel elle a été créée.

C'est l'un des concepts les PLUS PUISSANTS de JavaScript.

#### Le problème qu'elle résout

```javascript
// ❌ MAUVAIS
let count = 0; // Variable globale (dangereuse !)

function incrementer() {
  count++;
  return count;
}

console.log(incrementer()); // 1
console.log(incrementer()); // 2
count = 999; // N'importe qui peut changer cette variable
console.log(incrementer()); // 1000
```

N'importe qui peut modifier `count` ! C'est dangereux.

```javascript
// ✅ BON : Utiliser une closure
function creerCompteur() {
  let count = 0; // Variable PRIVÉE (encapsulée)
  
  return function() {
    count++;
    return count;
  };
}

let compteur = creerCompteur();
console.log(compteur()); // 1
console.log(compteur()); // 2
console.log(compteur()); // 3

// Personne ne peut accéder à count directement !
console.log(count); // undefined (n'existe pas en dehors)
```

**CRUCIAL** : `count` est privée. Personne n'y a accès sauf la fonction retournée.

#### Comment ça marche au niveau mémoire ?

```javascript
function creerCompteur() {
  let count = 0; // Un espace en mémoire
  
  // Cette fonction "capture" count
  return function() {
    count++;
    return count;
  };
}

let compteur = creerCompteur();

// Qu'est-ce que compteur ?
// ➜ Une fonction qui a ACCÈS à count
// ➜ count est "capturé" dans la closure

console.log(compteur()); // 1
// À ce moment :
// ✓ compteur a accès à count
// ✓ Incrémente count (0 → 1)
// ✓ Retourne 1
// ✓ count est GARDÉ en mémoire (pas supprimé !)

console.log(compteur()); // 2
// À ce moment :
// ✓ compteur a TOUJOURS accès à count
// ✓ count est toujours 1 (depuis avant)
// ✓ Incrémente count (1 → 2)
// ✓ Retourne 2
```

**Pourquoi count n'est pas supprimé ?** Normalement, une variable locale est supprimée quand la fonction finit. MAIS si une fonction retourne une autre fonction qui l'utilise, la variable est **gardée en mémoire**.

#### Cas pratique 1 : Plusieurs compteurs indépendants

```javascript
function creerCompteur() {
  let count = 0;
  
  return function() {
    count++;
    return count;
  };
}

// Créer deux compteurs
let compteur1 = creerCompteur();
let compteur2 = creerCompteur();

console.log(compteur1()); // 1
console.log(compteur1()); // 2

console.log(compteur2()); // 1
console.log(compteur2()); // 2

// Chaque compteur a sa PROPRE variable count !
```

**IMPORTANT** : Chaque appel à `creerCompteur()` crée une NOUVELLE variable `count` en mémoire. Les deux compteurs ne partagent pas la même `count`.

```
compteur1 :  count = 0 (en mémoire 1)
compteur2 :  count = 0 (en mémoire 2)

Ce sont deux closures DIFFÉRENTES !
```

#### Cas pratique 2 : Créer une fonction "spécialisée"

```javascript
// Créer une fonction qui crée des multiplicateurs
function creerMultiplicateur(facteur) {
  return function(nombre) {
    return nombre * facteur;
  };
}

// Créer des fonctions spécialisées
let doubler = creerMultiplicateur(2);
let tripler = creerMultiplicateur(3);
let quadrupler = creerMultiplicateur(4);

console.log(doubler(5)); // 10 (5 * 2)
console.log(tripler(5)); // 15 (5 * 3)
console.log(quadrupler(5)); // 20 (5 * 4)

// doubler "capture" facteur = 2
// tripler "capture" facteur = 3
// quadrupler "capture" facteur = 4
```

C'est très utile pour créer des **versions partielles** de fonctions.

#### Cas pratique 3 : Garder des données privées

```javascript
// Créer un objet avec des données privées
function creerPersonne(nom, age) {
  // Ces variables sont PRIVÉES
  let dateNaissance = new Date().getFullYear() - age;
  let secret = "Je suis privé !";
  
  // Retourner un objet avec des méthodes
  return {
    getNom() {
      return nom;
    },
    
    getAge() {
      return age;
    },
    
    afficherInfo() {
      console.log(nom + " a " + age + " ans");
    },
    
    // Personne ne peut accéder directement à secret
    // Seule cette méthode peut le révéler
    revelerSecret() {
      return secret;
    }
  };
}

let alice = creerPersonne("Alice", 25);

console.log(alice.getNom()); // Alice
console.log(alice.getAge()); // 25
alice.afficherInfo(); // Alice a 25 ans

// Impossible d'accéder à secret directement
console.log(alice.secret); // undefined

// Seule la méthode peut le révéler
console.log(alice.revelerSecret()); // Je suis privé !

// Impossible de modifier directement
alice.age = 50;
console.log(alice.getAge()); // Toujours 25 ! (pas changé)
```

**C'est l'ENCAPSULATION** ! Les données sont cachées du monde extérieur.

#### Cas pratique 4 : Augmenter une fonction existante (Décorateur)

```javascript
function faireUneTâche() {
  console.log("Tâche en cours...");
}

// Augmenter la fonction sans la modifier
function avecTemps(fonction) {
  return function() {
    let debut = Date.now();
    
    // Exécuter la fonction originale
    fonction();
    
    let temps = Date.now() - debut;
    console.log("Temps : " + temps + "ms");
  };
}

// Créer une version améliorée
let faireUneTacheAvecTemps = avecTemps(faireUneTache);

faireUneTacheAvecTemps();
// Affiche :
// Tâche en cours...
// Temps : 0ms

// La fonction originale n'est pas modifiée
faireUneTâche(); // Affiche seulement "Tâche en cours..."
```

C'est comment les décorateurs fonctionnent dans les frameworks avancés !

#### Cas pratique 5 : Au jeu de mémoire (plus avancé)

```javascript
// Créer un gestionnaire de jeu avec des données privées
function creerJeu() {
  let score = 0;
  let cartesTrouvees = 0;
  let tempsEcoule = 0;
  
  return {
    // Les méthodes peuvent accéder aux variables privées
    augmenterScore() {
      score += 10;
    },
    
    marquerlCarteTrouvee() {
      cartesTrouvees++;
    },
    
    obtenirScore() {
      return score;
    },
    
    afficherProgressions() {
      console.log("Score: " + score);
      console.log("Cartes trouvées: " + cartesTrouvees);
    }
  };
}

let jeu = creerJeu();

jeu.augmenterScore();
jeu.marquerlCarteTrouvee();
console.log(jeu.obtenirScore()); // 10

// Impossible de tricher
jeu.score = 1000;
console.log(jeu.obtenirScore()); // Toujours 10 ! (pas changé)
```

#### Résumé des closures

| Concept | Signification |
|---------|---------------|
| Closure | Une fonction qui capture des variables |
| Capture | La fonction se souvient de ces variables |
| Portée | Les variables sont cachées du monde extérieur |
| Encapsulation | Les données privées ne peuvent être modifiées que par la fonction |

**UTILITÉ** :
- Encapsuler les données (les rendre privées)
- Créer des versions partielles de fonctions
- Éviter la pollution de l'espace global
- Créer des décorateurs et middleware

### Récursion (Fonction qui s'appelle elle-même)

Une fonction peut s'appeler elle-même.

```javascript
// Compter de 5 à 0
function compter(n) {
  if (n === 0) {
    console.log("Fini !");
    return; // Condition d'arrêt
  }
  console.log(n);
  compter(n - 1); // S'appelle elle-même
}

compter(5);
// Affiche :
// 5
// 4
// 3
// 2
// 1
// Fini !
```

**Attention : la condition d'arrêt est IMPORTANTE** sinon boucle infinie !

```javascript
// Calculer la factorielle (5! = 5 * 4 * 3 * 2 * 1 = 120)
function factorielle(n) {
  if (n === 1) {
    return 1; // Condition d'arrêt
  }
  return n * factorielle(n - 1);
}

console.log(factorielle(5)); // 120
```

### Fonctions comme Callbacks

Passer une fonction en paramètre à une autre fonction.

```javascript
// Une fonction qui prend une autre fonction en paramètre
function faireDuTravail(callback) {
  console.log("Travail en cours...");
  // Faire quelque chose
  callback("Travail terminé !"); // Appeler la callback
}

// Passer une fonction en callback
faireDuTravail((message) => {
  console.log(message);
});

// Résultat :
// Travail en cours...
// Travail terminé !
```

**Cas d'usage réel** :
```javascript
function appliqueFonction(tableau, fonctionDApplication) {
  let resultat = [];
  tableau.forEach(element => {
    resultat.push(fonctionDApplication(element));
  });
  return resultat;
}

// Utiliser
let nombres = [1, 2, 3, 4, 5];
let carres = appliqueFonction(nombres, (x) => x * x);
console.log(carres); // [1, 4, 9, 16, 25]

let pairs = appliqueFonction(nombres, (x) => x % 2 === 0);
console.log(pairs); // [false, true, false, true, false]
```

### Les Erreurs Courantes avec les Fonctions

#### Erreur 1 : Oublier les parenthèses

```javascript
function saluer() {
  console.log("Salut");
}

saluer;   // ❌ Rien ne s'affiche - on reference la fonction
saluer(); // ✅ S'affiche - on l'appelle
```

#### Erreur 2 : Oublier return

```javascript
function additionner(a, b) {
  a + b; // ❌ Oups ! Pas de return
}

let resultat = additionner(5, 3);
console.log(resultat); // undefined (pas de return)
```

#### Erreur 3 : Mauvais nombre de paramètres

```javascript
function saluer(nom) {
  console.log("Bonjour " + nom);
}

saluer("Alice", "Bob"); // OK mais "Bob" est ignoré
saluer(); // OK mais nom est undefined
```

#### Erreur 4 : Return dans une arrow function d'une seule ligne

```javascript
// ❌ Mauvais
const carre = x => {
  return x * x  // return obligatoire avec accolades
};

// ✅ Bon
const carre = x => x * x; // return implicite

// ✅ Bon aussi
const carre = x => {
  return x * x;
};
```

### Bonnes Pratiques pour les Fonctions

#### 1. Noms clairs

```javascript
// ❌ Mauvais
function f(x) {
  return x * x;
}

// ✅ Bon
function calculerCarre(nombre) {
  return nombre * nombre;
}
```

#### 2. Une fonction = Une seule responsabilité

```javascript
// ❌ Trop compliqué
function faireTout(liste, prix) {
  let total = 0;
  liste.forEach(x => total += x);
  console.log("Total : " + total);
  console.log("Après taxe : " + (total + prix));
}

// ✅ Séparé en deux
function calculerTotal(liste) {
  let total = 0;
  liste.forEach(x => total += x);
  return total;
}

function afficherCommande(total, taxe) {
  console.log("Total : " + total);
  console.log("Après taxe : " + (total + taxe));
}
```

#### 3. Commentaires pour les fonctions complexes

```javascript
/**
 * Calcule la moyenne de plusieurs nombres
 * @param {...number} nombres - N'importe combien de nombres
 * @returns {number} La moyenne
 */
function calculerMoyenne(...nombres) {
  let total = nombres.reduce((a, b) => a + b, 0);
  return total / nombres.length;
}
```

#### 4. Éviter de modifier les inputs

```javascript
// ❌ Modifie le tableau original
function trirerTableau(tableau) {
  tableau.sort(); // ⚠️ Modifie l'original !
  return tableau;
}

// ✅ Crée une copie
function trirerTableau(tableau) {
  let copie = [...tableau]; // Copier
  copie.sort();
  return copie;
}
```

### Application au Jeu de Mémoire

C'est comment les fonctions sont utilisées dans le vrai jeu :

```javascript
// Fonction 1 : Mélanger les cartes
function melangerCartes() {
  // Boucler sur chaque carte
  cartes.forEach(carte => {
    // Générer un nombre aléatoire
    let random = Math.floor(Math.random() * 16);
    // Modifier l'ordre CSS de la carte
    carte.style.order = random;
  });
}

// Fonction 2 : Retourner une carte
function retournerCarte() {
  // 'this' est la carte cliquée
  if (verrouillerPlateau) return; // Sortir si verrouillé
  
  this.classList.add("retournee");
  
  if (!premiereCarte) {
    premiereCarte = this;
    return;
  }
  
  deuxiemeCarte = this;
  verifierPaire(); // Appeler une autre fonction
}

// Fonction 3 : Vérifier la paire
function verifierPaire() {
  // Comparer les valeurs data-photo
  let estPaire = premiereCarte.dataset.photo === deuxiemeCarte.dataset.photo;
  
  if (estPaire) {
    desactiverCartes(); // Fonction qui désactive les cartes
  } else {
    retournerCartes(); // Fonction qui referme les cartes
  }
}

// Fonction 4 : Déactiver les cartes
function desactiverCartes() {
  premiereCarte.removeEventListener("click", retournerCarte);
  deuxiemeCarte.removeEventListener("click", retournerCarte);
  
  pairesAssociees++;
  
  premiereCarte = null;
  deuxiemeCarte = null;
}

// Fonction 5 : Retourner les cartes (les refermer)
function retournerCartes() {
  verrouillerPlateau = true;
  
  setTimeout(() => {
    premiereCarte.classList.remove("retournee");
    deuxiemeCarte.classList.remove("retournee");
    
    premiereCarte = null;
    deuxiemeCarte = null;
    verrouillerPlateau = false;
  }, 1000);
}

// Fonction 6 : Démarrer le timer
function demarrerTemps() {
  let tempsRestant = 60;
  
  let interval = setInterval(() => {
    tempsRestant--;
    timerDisplay.textContent = tempsRestant;
    
    if (tempsRestant === 0) {
      clearInterval(interval);
      alert("Temps écoulé !");
    }
    
    if (pairesAssociees === 8) {
      clearInterval(interval);
      alert("Vous avez gagné !");
    }
  }, 1000);
}

// Utilisation au démarrage
startBtn.addEventListener("click", () => {
  melangerCartes();
  demarrerTemps();
  
  cartes.forEach(carte => {
    carte.addEventListener("click", retournerCarte);
  });
});
```

**Comment ça fonctionne ensemble** :
1. `melangerCartes()` : Au démarrage, mélange l'affichage
2. `demarrerTemps()` : Lance le timer
3. `addEventListener` : Écoute chaque clic
4. `retournerCarte()` : Retourne la carte cliquée
5. `verifierPaire()` : Vérifie si c'est une paire
6. `desactiverCartes()` ou `retournerCartes()` : Termine le coup

---



## Les Tableaux

### Pourquoi les tableaux existent-ils ?

Imaginez que vous devez stocker 100 noms. Feriez-vous ça ?

```javascript
let nom1 = "Alice";
let nom2 = "Bob";
let nom3 = "Charlie";
// ... 97 autres variables
let nom100 = "Zoe";
```

C'est ridicule ! Les **tableaux** permettent de stocker plusieurs valeurs dans une SEULE variable.

```javascript
let noms = ["Alice", "Bob", "Charlie", ..., "Zoe"];
```

Beaucoup plus simple ! C'est comme un tiroir avec des compartiments numérotés.

### Qu'est-ce qu'un tableau au niveau mémoire ?

Un tableau est une **liste ORDONNÉE** d'éléments. Chaque élément a une **position** (indice) qui commence à **0**.

```
Indice:   0         1        2
         [Alice]  [Bob]  [Charlie]
```

**IMPORTANT** : JavaScript **mémorise l'ordre**. L'ordre est GARANTI !

### Création d'un tableau - Les 3 façons

```javascript
// FAÇON 1 : Syntaxe littérale (la meilleure)
let fruits = ["pomme", "banane", "orange"];
// Résultat : ["pomme", "banane", "orange"]

// FAÇON 2 : Syntaxe avec new Array()
let nombres = new Array(1, 2, 3, 4, 5);
// Résultat : [1, 2, 3, 4, 5]

// ⚠️ ATTENTION : Piège courant !
let tab = new Array(5);
// Résultat : [ <5 empty slots> ]  (PAS [5] !)
// Si vous passez UN nombre, ça crée un tableau vide avec ce nombre de places

// FAÇON 3 : Tableau vide
let panier = [];
// Résultat : []
```

**Pourquoi utiliser la syntaxe littérale ?** Parce que c'est:
- Plus lisible
- Plus rapide
- Moins d'erreurs

### Accéder aux éléments - Comprendre l'indexation

Les indices commencent à **0**, pas 1 !

```javascript
let fruits = ["pomme", "banane", "orange"];

console.log(fruits[0]); // Affiche : pomme    ← premier élément
console.log(fruits[1]); // Affiche : banane   ← deuxième élément
console.log(fruits[2]); // Affiche : orange   ← troisième élément
console.log(fruits[3]); // Affiche : undefined ← N'existe pas !
```

**POURQUOI c'est confus ?**
Les humains comptent 1, 2, 3. Les ordinateurs comptent 0, 1, 2. C'est une différence historique qu'il faut accepter.

```
Position humaine :  1       2        3
Indice JS :         0       1        2
Valeur :        "pomme"  "banane"  "orange"
```

### Propriété length - Combien d'éléments ?

`length` donne le **nombre total d'éléments** du tableau.

```javascript
let fruits = ["pomme", "banane", "orange"];
console.log(fruits.length); // 3

// Cas limites
let vide = [];
console.log(vide.length); // 0

let unElement = ["seul"];
console.log(unElement.length); // 1
```

**Cas pratique** : Accéder au dernier élément

```javascript
let fruits = ["pomme", "banane", "orange"];

// Le dernier élément est toujours à l'indice (length - 1)
console.log(fruits[fruits.length - 1]); // orange

// En résumé :
// Indice du premier élément : 0
// Indice du dernier élément : fruits.length - 1
```

### Accès par indice négatif - CE QUE JavaScript N'ACCEPTE PAS

```javascript
let fruits = ["pomme", "banane", "orange"];

// En Python, ça marche
// fruits[-1] = "orange"

// En JavaScript, ça NE marche PAS
console.log(fruits[-1]); // undefined
```

Utilisez plutôt `fruits[fruits.length - 1]` pour accéder au dernier élément.

### Modifier les éléments - Changer une valeur

```javascript
let fruits = ["pomme", "banane", "orange"];

// Modifier l'élément à l'indice 1
fruits[1] = "fraise";
console.log(fruits); // ["pomme", "fraise", "orange"]

// Vous pouvez aussi ajouter des indices non-consécutifs
fruits[5] = "raisin";
console.log(fruits); // ["pomme", "fraise", "orange", <2 empty>, "raisin"]
console.log(fruits.length); // 6 (length s'ajuste automatiquement!)

// Mais c'est une MAUVAISE PRATIQUE
// Ça crée des "trous" dans le tableau
```

### Les méthodes de transformation - MUTANTES vs NON-MUTANTES

C'est TRÈS IMPORTANT à comprendre !

**Tableau MUTANT** = Modifie le tableau original
**Tableau NON-MUTANT** = Crée UN NOUVEAU tableau, l'original ne change pas

#### push() - Ajouter à la fin (MUTANT)

```javascript
let fruits = ["pomme", "banane"];

// push() MODIFIE le tableau ET retourne la nouvelle longueur
let resultat = fruits.push("orange");

console.log(fruits); // ["pomme", "banane", "orange"]  ← CHANGÉ !
console.log(resultat); // 3

// Ajouter plusieurs éléments
fruits.push("raisin", "kiwi");
console.log(fruits); // ["pomme", "banane", "orange", "raisin", "kiwi"]
```

#### pop() - Supprimer le dernier (MUTANT)

```javascript
let fruits = ["pomme", "banane", "orange"];

// pop() SUPPRIME le dernier ET retourne cet élément
let supprime = fruits.pop();

console.log(fruits); // ["pomme", "banane"]  ← CHANGÉ !
console.log(supprime); // "orange"
```

#### unshift() - Ajouter au début (MUTANT)

```javascript
let fruits = ["pomme", "banane"];

// unshift() ajoute au DÉBUT ET retourne la nouvelle longueur
let resultat = fruits.unshift("kiwi");

console.log(fruits); // ["kiwi", "pomme", "banane"]  ← CHANGÉ !
console.log(resultat); // 3
```

#### shift() - Supprimer le premier (MUTANT)

```javascript
let fruits = ["pomme", "banane", "orange"];

// shift() supprime le PREMIER ET retourne cet élément
let supprime = fruits.shift();

console.log(fruits); // ["banane", "orange"]  ← CHANGÉ !
console.log(supprime); // "pomme"
```

#### concat() - Joindre deux tableaux (NON-MUTANT)

```javascript
let fruits1 = ["pomme", "banane"];
let fruits2 = ["orange", "raisin"];

// concat() crée UN NOUVEAU tableau sans modifier les originaux
let tous = fruits1.concat(fruits2);

console.log(tous); // ["pomme", "banane", "orange", "raisin"]
console.log(fruits1); // ["pomme", "banane"]  ← INCHANGÉ !
console.log(fruits2); // ["orange", "raisin"]  ← INCHANGÉ !

// Vous pouvez concatener autant de tableaux que vous voulez
let mega = fruits1.concat(fruits2, ["pêche"], ["abricot"]);
console.log(mega); // 6 éléments
```

#### slice() - Extraire une portion (NON-MUTANT)

```javascript
let nombres = [1, 2, 3, 4, 5];

// slice(début, fin) extrait du début (inclus) au fin (exclus)
let portion = nombres.slice(1, 4);

console.log(portion); // [2, 3, 4]
console.log(nombres); // [1, 2, 3, 4, 5]  ← INCHANGÉ !

// slice() sans paramètres = copie complète
let copie = nombres.slice();
console.log(copie); // [1, 2, 3, 4, 5]

// Indices négatifs marchent aussi
console.log(nombres.slice(-2)); // [4, 5]  derniers 2 éléments
console.log(nombres.slice(0, -1)); // [1, 2, 3, 4]  tout sauf le dernier
```

#### splice() - Ajouter/Supprimer au milieu (MUTANT)

```javascript
let nombres = [1, 2, 3, 4, 5];

// splice(indice, nombre à supprimer, éléments à ajouter)
let supprimés = nombres.splice(2, 1, 30, 40);

console.log(nombres); // [1, 2, 30, 40, 4, 5]  ← CHANGÉ !
console.log(supprimés); // [3]  ← ce qui a été supprimé

// Supprimer 2 éléments en indice 1
nombres.splice(1, 2);
// Avant : [1, 2, 30, 40, 4, 5]
// Après : [1, 40, 4, 5]
```

### Boucles sur les tableaux - Les différentes façons

#### forEach() - Exécuter une fonction pour chaque élément

```javascript
let fruits = ["pomme", "banane", "orange"];

// Syntaxe complète
fruits.forEach(function(fruit, indice, tableau) {
  console.log(indice + ": " + fruit);
});
// Affiche :
// 0: pomme
// 1: banane
// 2: orange

// Avec arrow function (plus moderne)
fruits.forEach((fruit, indice) => {
  console.log(indice + ": " + fruit);
});

// **IMPORTANT** : forEach() ne retourne RIEN
// Vous l'utilisez juste pour les EFFETS de bord (afficher, modifier le DOM, etc)
let resultat = fruits.forEach(fruit => {
  console.log(fruit);
});
console.log(resultat); // undefined
```

**POURQUOI forEach() ?** C'est la façon la PLUS LISIBLE pour les boucles simples.

#### map() - Transformer chaque élément et créer un NOUVEAU tableau

```javascript
let nombres = [1, 2, 3, 4];

// map() appelle une fonction sur CHAQUE élément
// et retourne UN NOUVEAU TABLEAU avec les résultats
let doubles = nombres.map(n => n * 2);

console.log(doubles); // [2, 4, 6, 8]
console.log(nombres); // [1, 2, 3, 4]  ← INCHANGÉ !

// Cas pratique : extraire les noms de personnes
let personnes = [
  { nom: "Alice", age: 25 },
  { nom: "Bob", age: 30 },
  { nom: "Charlie", age: 35 }
];

let noms = personnes.map(p => p.nom);
console.log(noms); // ["Alice", "Bob", "Charlie"]

// map() retourne TOUJOURS un tableau de la même longueur
let tab = [1, 2, 3];
let double = tab.map(x => x * 2);
console.log(double.length === tab.length); // true
```

**POURQUOI map() ?** Quand vous voulez **transformer** les données et créer un nouveau tableau.

#### filter() - Garder seulement les éléments qui satisfont une condition

```javascript
let nombres = [1, 2, 3, 4, 5, 6, 7, 8];

// filter() appelle une fonction sur chaque élément
// Si elle retourne true, l'élément est gardé
// Si elle retourne false, l'élément est supprimé
let pairs = nombres.filter(n => n % 2 === 0);

console.log(pairs); // [2, 4, 6, 8]
console.log(nombres); // [1, 2, 3, 4, 5, 6, 7, 8]  ← INCHANGÉ !

// Les éléments non-gardés disparaissent
let gros = nombres.filter(n => n > 5);
console.log(gros); // [6, 7, 8]

// Cas pratique : trouver les personnes majeures
let personnes = [
  { nom: "Alice", age: 25 },
  { nom: "Bob", age: 17 },
  { nom: "Charlie", age: 35 },
  { nom: "Diana", age: 16 }
];

let majeurs = personnes.filter(p => p.age >= 18);
console.log(majeurs); 
// [
//   { nom: "Alice", age: 25 },
//   { nom: "Charlie", age: 35 }
// ]
```

**POURQUOI filter() ?** Quand vous voulez **sélectionner** seulement certains éléments.

#### reduce() - Combiner tous les éléments en une SEULE valeur

```javascript
let nombres = [1, 2, 3, 4];

// reduce() prend une fonction avec 2 paramètres : accumulator et valeur actuelle
// et une valeur initiale pour l'accumulator
let somme = nombres.reduce((acc, n) => acc + n, 0);

console.log(somme); // 10

// Voyons étape par étape :
// Étape 1 : acc=0,  n=1  →  acc = 0+1 = 1
// Étape 2 : acc=1,  n=2  →  acc = 1+2 = 3
// Étape 3 : acc=3,  n=3  →  acc = 3+3 = 6
// Étape 4 : acc=6,  n=4  →  acc = 6+4 = 10
// Résultat final : 10

// Cas pratique 2 : Combiner un tableau de mots
let mots = ["Bonjour", "le", "monde"];
let phrase = mots.reduce((acc, mot) => acc + " " + mot, "");
console.log(phrase); // Bonjour le monde

// Cas pratique 3 : Compter les votes
let votes = ["A", "B", "A", "C", "A", "B"];
let comptage = votes.reduce((acc, vote) => {
  acc[vote] = (acc[vote] || 0) + 1;
  return acc;
}, {});
console.log(comptage); // { A: 3, B: 2, C: 1 }
```

**POURQUOI reduce() ?** C'est le plus puissant ! Vous pouvez faire PRESQUE N'IMPORTE QUOI avec.

#### find() et findIndex() - Trouver un élément spécifique

```javascript
let nombres = [1, 5, 9, 12, 15];

// find() retourne le PREMIER élément qui satisfait la condition
// Si rien ne correspond, retourne undefined
let resultat = nombres.find(n => n > 10);
console.log(resultat); // 12

// findIndex() retourne l'INDICE de cet élément
let indice = nombres.findIndex(n => n > 10);
console.log(indice); // 3 (12 est à l'indice 3)

// Cas pratique : trouver une personne par nom
let personnes = [
  { id: 1, nom: "Alice" },
  { id: 2, nom: "Bob" },
  { id: 3, nom: "Charlie" }
];

let alice = personnes.find(p => p.nom === "Alice");
console.log(alice); // { id: 1, nom: "Alice" }

let indexBob = personnes.findIndex(p => p.nom === "Bob");
console.log(indexBob); // 1
```

#### some() et every() - Vérifier une condition

```javascript
let nombres = [2, 4, 6, 8, 10];

// some() = Y a-t-il AU MOINS UN élément qui satisfait ?
let yaUn5 = nombres.some(n => n === 5);
console.log(yaUn5); // false

let yaUnPair = nombres.some(n => n % 2 === 0);
console.log(yaUnPair); // true

// every() = TOUS les éléments satisfont-ils ?
let tousPairs = nombres.every(n => n % 2 === 0);
console.log(tousPairs); // true

let tousGros = nombres.every(n => n > 5);
console.log(tousGros); // false

// Cas pratique : valider un formulaire
let champs = [
  { nom: "email", rempli: true },
  { nom: "password", rempli: true },
  { nom: "bio", rempli: false }
];

let tousRemplis = champs.every(champ => champ.rempli);
console.log(tousRemplis); // false
```

### Chercher dans un tableau - Les méthodes de recherche

#### indexOf() - Position d'un élément

```javascript
let fruits = ["pomme", "banane", "orange"];

// indexOf() retourne l'INDICE du premier élélément trouvé
console.log(fruits.indexOf("banane")); // 1
console.log(fruits.indexOf("orange")); // 2

// Si ne trouve pas, retourne -1
console.log(fruits.indexOf("raisin")); // -1

// Cas pratique : vérifier si un élément existe
if (fruits.indexOf("pomme") !== -1) {
  console.log("La pomme existe !");
}
```

#### includes() - Vérifier si existe (meilleur que indexOf)

```javascript
let fruits = ["pomme", "banane", "orange"];

// includes() retourne true ou false
console.log(fruits.includes("pomme")); // true
console.log(fruits.includes("raisin")); // false

// C'est plus lisible que indexOf !== -1
if (fruits.includes("pomme")) {
  console.log("La pomme existe !");
}
```

#### lastIndexOf() - Position du DERNIER élément

```javascript
let fruits = ["pomme", "banane", "pomme"];

console.log(fruits.indexOf("pomme")); // 0  (le PREMIER)
console.log(fruits.lastIndexOf("pomme")); // 2  (le DERNIER)
```

### Spread operator (...) - Vrai super pouvoir !

Le spread operator `...` EXPANSE un tableau.

```javascript
let fruits1 = ["pomme", "banane"];
let fruits2 = ["orange", "raisin"];

// Fusionner deux tableaux
let tous = [...fruits1, ...fruits2];
console.log(tous); // ["pomme", "banane", "orange", "raisin"]

// Ajouter un élément au début
let avecKiwi = ["kiwi", ...fruits1];
console.log(avecKiwi); // ["kiwi", "pomme", "banane"]

// Copier un tableau
let copie = [...fruits1];
console.log(copie); // ["pomme", "banane"]
console.log(copie === fruits1); // false (deux tableaux différents)

// Convertir une NodeList en Array
const cartes = document.querySelectorAll(".carte");
const cartesArray = [...cartes];
// Maintenant vous avez une vraie Array avec TOUTES les méthodes !
```

### Destructuring - Extraire des éléments facilement

```javascript
let fruits = ["pomme", "banane", "orange"];

// Au lieu de ça
let premier = fruits[0];
let deuxieme = fruits[1];

// Vous pouvez faire ça
const [premier, deuxieme, troisieme] = fruits;

console.log(premier); // pomme
console.log(deuxieme); // banane
console.log(troisieme); // orange

// Ignorer des éléments
const [p, , o] = fruits; // banane est ignoré
console.log(p, o); // pomme orange

// Avec des noms plus significatifs
const [fruit1, fruit2, fruit3] = fruits;
```

### Tableaux multidimensionnels - Tableaux de tableaux

```javascript
// Une matrice (grille)
let grille = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];

// Accéder à un élément
console.log(grille[0][0]); // 1  (première ligne, première colonne)
console.log(grille[1][2]); // 6  (deuxième ligne, troisième colonne)
console.log(grille[2][1]); // 8  (troisième ligne, deuxième colonne)

// Modifier un élément
grille[1][1] = 100;
console.log(grille); 
// [
//   [1, 2, 3],
//   [4, 100, 6],
//   [7, 8, 9]
// ]
```

### Application au jeu de mémoire

```javascript
// document.querySelectorAll() retourne une NodeList (comme un tableau)
const cartes = document.querySelectorAll(".carte");

// Boucler sur chaque carte
cartes.forEach((carte, indice) => {
  // Ajouter un écouteur d'événement à chaque carte
  carte.addEventListener("click", retournerCarte);
  
  // Ajouter un attribut data avec l'indice
  carte.setAttribute("data-index", indice);
});

// Filtrer : garder seulement les cartes trouvées
const cartesArray = [...cartes];
const cartesTrouvees = cartesArray.filter(carte => 
  carte.classList.contains("trouvee")
);

console.log("Paires trouvées :", cartesTrouvees.length / 2);

// Utiliser reduce pour compter les points
let points = cartesArray.reduce((acc, carte) => {
  if (carte.classList.contains("trouvee")) {
    acc += 1;
  }
  return acc;
}, 0);
```

---

---

## Les Objets

### Pourquoi les objets existent-ils ?

Les tableaux sont fantastiques pour les LISTES ORDONNÉES. Mais que faire si vous voulez **stocker des informations STRUCTURÉES** ?

Imaginez une personne :
- Elle a un **nom**
- Elle a un **age**
- Elle a une **ville**

```javascript
// Avec un tableau, c'est confus
let alice = ["Alice", 25, "Paris"];

let bob = ["Bob", 30, "Lyon"];

// Quel indice est le nom ? Quel indice est l'âge ?
console.log(alice[0]); // Alice... est-ce vraiment le nom ?
```

C'est horrible ! C'est pourquoi JavaScript a les **objets**.

Un objet est une **collection de PAIRES clé-valeur**, comme un dictionnaire.

```javascript
let alice = {
  nom: "Alice",
  age: 25,
  ville: "Paris"
};

let bob = {
  nom: "Bob",
  age: 30,
  ville: "Lyon"
};

// Beaucoup plus clair !
console.log(alice.nom); // Alice (on SAIT que c'est le nom)
console.log(alice.age); // 25 (on SAIT que c'est l'âge)
```

### Qu'est-ce qu'un objet au niveau mémoire ?

Un objet est une **structure de données** qui contient :
- **Propriétés** = variables à l'intérieur d'un objet
- **Méthodes** = fonctions à l'intérieur d'un objet

```
let personne = {
  nom: "Alice",        ← propriété
  age: 25,            ← propriété
  saluer: function() {  ← méthode
    console.log("Bonjour");
  }
};
```

### Création d'un objet - Les 3 façons

#### FAÇON 1 : Objet littéral (la meilleure)

```javascript
let personne = {
  nom: "Alice",
  age: 25,
  ville: "Paris"
};
```

#### FAÇON 2 : Syntaxe avec new Object()

```javascript
let personne = new Object();
personne.nom = "Alice";
personne.age = 25;
personne.ville = "Paris";
```

#### FAÇON 3 : Constructeur (pour créer plusieurs objets similaires)

```javascript
function Personne(nom, age, ville) {
  this.nom = nom;
  this.age = age;
  this.ville = ville;
}

let alice = new Personne("Alice", 25, "Paris");
let bob = new Personne("Bob", 30, "Lyon");
```

**Quelle utiliser ?** Utilisez la FAÇON 1 (objet littéral) 99% du temps. C'est la plus simple et moderne.

### Accéder aux propriétés - 2 notations

#### Notation pointée (la plus courante)

```javascript
let personne = {
  nom: "Alice",
  age: 25,
  ville: "Paris"
};

// Notation pointée
console.log(personne.nom); // Alice
console.log(personne.age); // 25

// Modifier
personne.age = 26;
console.log(personne.age); // 26
```

#### Notation crochets (moins commune)

```javascript
let personne = {
  nom: "Alice",
  age: 25,
  "date-naissance": "1998-01-15" // Les tirets obligent à utiliser les crochets
};

// Notation crochets
console.log(personne["nom"]); // Alice
console.log(personne["age"]); // 25

// Avec les tirets
console.log(personne["date-naissance"]); // 1998-01-15

// Modifier
personne["age"] = 26;
console.log(personne["age"]); // 26
```

**QUAND utiliser notation crochets ?**
- Les clés ont des tirets ou espaces
- Les clés sont des chiffres
- Les clés sont stockées dans des variables

```javascript
let propriete = "nom";
console.log(personne[propriete]); // Alice
// C'est comme utiliser une variable en tant que clé
```

### Ajouter des propriétés - Les objets sont flexibles

```javascript
let personne = {
  nom: "Alice"
};

// Ajouter une propriété
personne.age = 25;
personne["ville"] = "Paris";

console.log(personne);
// {
//   nom: "Alice",
//   age: 25,
//   ville: "Paris"  ← ajoutée dynamiquement
// }

// Vous pouvez ajouter n'importe quoi !
personne.email = "alice@mail.com";
personne["telephone"] = "06 12 34 56 78";
```

### Supprimer des propriétés

```javascript
let personne = {
  nom: "Alice",
  age: 25,
  ville: "Paris"
};

// Supprimer une propriété
delete personne.age;

console.log(personne);
// { nom: "Alice", ville: "Paris" }

console.log(personne.age); // undefined
```

### Objets avec méthodes - Les fonctions dans les objets

Une **méthode** est une **fonction à l'intérieur d'un objet**.

```javascript
let voiture = {
  marque: "Tesla",
  annee: 2023,
  
  // Méthode : fonction sans le mot "function"
  demarrer() {
    console.log("La voiture démarre");
  },
  
  // Forme classique : fonction complète
  arreter: function() {
    console.log("La voiture s'arrête");
  }
};

voiture.demarrer(); // Affiche : La voiture démarre
voiture.arreter();  // Affiche : La voiture s'arrête
```

**Pourquoi mettre des fonctions dans les objets ?**
Pour que l'objet puisse faire des choses ! Une voiture doit pouvoir **démarrer** et **s'arrêter**.

### this - L'OBJET LUI-MÊME

C'est un concept difficile. Prenez votre temps.

**`this` = l'objet sur lequel la méthode est appelée**

```javascript
let voiture = {
  marque: "Tesla",
  
  afficherMarque() {
    console.log(this.marque); // "this" = voiture
  }
};

voiture.afficherMarque(); // Affiche : Tesla

// Voyons étape par étape :
// 1. Vous appelez voiture.afficherMarque()
// 2. À l'intérieur, "this" = voiture
// 3. this.marque = voiture.marque = "Tesla"
```

**Cas plus complexe : deux objets**

```javascript
let personne1 = {
  nom: "Alice",
  age: 25,
  
  sePresenter() {
    console.log("Je suis " + this.nom + " et j'ai " + this.age + " ans");
  }
};

let personne2 = {
  nom: "Bob",
  age: 30,
  
  sePresenter() {
    console.log("Je suis " + this.nom + " et j'ai " + this.age + " ans");
  }
};

personne1.sePresenter(); // Je suis Alice et j'ai 25 ans
personne2.sePresenter(); // Je suis Bob et j'ai 30 ans

// "this" change selon l'OBJET QUI APPELLE la méthode !
```

**LE PIÈGE : Arrow functions et "this"**

```javascript
let voiture = {
  marque: "Tesla",
  
  // ❌ MAUVAIS : arrow function ne comprend pas "this"
  demarrer: () => {
    console.log(this.marque); // undefined !
  },
  
  // ✅ BON : fonction classique
  arreter() {
    console.log(this.marque); // Tesla
  }
};

voiture.demarrer(); // undefined
voiture.arreter();  // Tesla
```

**Pourquoi ?** Les arrow functions ne créent pas leur propre `this`. Elles utilisent le `this` du contexte PARENT (généralement `window`).

### Tableaux d'objets - Combiner les deux

La plupart des données réelles sont des **tableaux d'objets**.

```javascript
let personnes = [
  { nom: "Alice", age: 25, ville: "Paris" },
  { nom: "Bob", age: 30, ville: "Lyon" },
  { nom: "Charlie", age: 35, ville: "Marseille" }
];

// Accéder au premier élément (un objet)
console.log(personnes[0]); // { nom: "Alice", age: 25, ville: "Paris" }

// Accéder à une propriété du premier élément
console.log(personnes[0].nom); // Alice

// Boucler sur le tableau
personnes.forEach(personne => {
  console.log(personne.nom + " a " + personne.age + " ans");
});
// Affiche :
// Alice a 25 ans
// Bob a 30 ans
// Charlie a 35 ans

// Utiliser map pour extraire les noms
let noms = personnes.map(p => p.nom);
console.log(noms); // ["Alice", "Bob", "Charlie"]

// Utiliser filter pour trouver les personnes majeures
let majeurs = personnes.filter(p => p.age >= 18);
console.log(majeurs.length); // 3

// Utiliser find pour trouver une personne
let alice = personnes.find(p => p.nom === "Alice");
console.log(alice); // { nom: "Alice", age: 25, ville: "Paris" }
```

### Object.keys(), Object.values(), Object.entries() - Exploser un objet

```javascript
let personne = {
  nom: "Alice",
  age: 25,
  ville: "Paris"
};

// Object.keys() = toutes les CLÉS
console.log(Object.keys(personne));
// ["nom", "age", "ville"]

// Object.values() = toutes les VALEURS
console.log(Object.values(personne));
// ["Alice", 25, "Paris"]

// Object.entries() = paires clé-valeur
console.log(Object.entries(personne));
// [["nom", "Alice"], ["age", 25], ["ville", "Paris"]]

// Cas pratique : boucler sur les clés
Object.keys(personne).forEach(cle => {
  console.log(cle + " = " + personne[cle]);
});
// Affiche :
// nom = Alice
// age = 25
// ville = Paris

// Cas pratique 2 : boucler sur les valeurs
Object.values(personne).forEach(valeur => {
  console.log(valeur);
});
// Affiche :
// Alice
// 25
// Paris
```

### Propriétés imbriquées - Des objets dans des objets

```javascript
let personne = {
  nom: "Alice",
  age: 25,
  adresse: {
    rue: "123 Rue de Paris",
    codePostal: "75001",
    ville: "Paris"
  },
  contacts: [
    { type: "email", valeur: "alice@mail.com" },
    { type: "tel", valeur: "06 12 34 56 78" }
  ]
};

// Accéder à une propriété imbriquée
console.log(personne.adresse.ville); // Paris
console.log(personne.adresse.rue); // 123 Rue de Paris

// Accéder à un tableau imbriqué
console.log(personne.contacts[0].type); // email
console.log(personne.contacts[1].valeur); // 06 12 34 56 78

// Modifier une propriété imbriquée
personne.adresse.codePostal = "75002";
console.log(personne.adresse.codePostal); // 75002

// Destructuring imbriqué
const { adresse: { ville } } = personne;
console.log(ville); // Paris
```

### Destructuring d'objets - Extraire les propriétés

```javascript
let personne = {
  nom: "Alice",
  age: 25,
  ville: "Paris"
};

// Au lieu de ça
let nom = personne.nom;
let age = personne.age;
let ville = personne.ville;

// Vous pouvez faire ça
const { nom, age, ville } = personne;

console.log(nom); // Alice
console.log(age); // 25
console.log(ville); // Paris

// Avec des noms différents
const { nom: prenom, age: années } = personne;
console.log(prenom); // Alice
console.log(années); // 25

// Avec des valeurs par défaut
const { nom, age, metier = "Développeur" } = personne;
console.log(metier); // "Développeur" (n'existe pas, donc valeur par défaut)
```

### Spread operator (...) pour les objets

```javascript
let personne1 = {
  nom: "Alice",
  age: 25
};

let personne2 = {
  ville: "Paris",
  metier: "Développeur"
};

// Fusionner deux objets
let fusion = { ...personne1, ...personne2 };
console.log(fusion);
// { nom: "Alice", age: 25, ville: "Paris", metier: "Développeur" }

// Copier un objet
let copie = { ...personne1 };
console.log(copie); // { nom: "Alice", age: 25 }

// Ajouter une propriété
let enrichi = { ...personne1, email: "alice@mail.com" };
console.log(enrichi); // { nom: "Alice", age: 25, email: "alice@mail.com" }

// Remplacer une propriété
let modifie = { ...personne1, age: 26 };
console.log(modifie); // { nom: "Alice", age: 26 }
```

### Object.assign() - Fusionner des objets

```javascript
let personne1 = {
  nom: "Alice",
  age: 25
};

let personne2 = {
  ville: "Paris",
  age: 30  // Cette valeur remplace celle de personne1
};

// Object.assign(cible, source1, source2, ...)
let resultat = Object.assign({}, personne1, personne2);

console.log(resultat);
// { nom: "Alice", age: 30, ville: "Paris" }

// ATTENTION : Object.assign() modifie la PREMIÈRE argument
let cible = { nom: "Alice" };
Object.assign(cible, { age: 25, ville: "Paris" });
console.log(cible); // { nom: "Alice", age: 25, ville: "Paris" }
```

### Object.freeze() et Object.seal() - Protéger les objets

```javascript
let personne = {
  nom: "Alice",
  age: 25
};

// freeze() = l'objet devient COMPLÈTEMENT immuable
Object.freeze(personne);

personne.age = 26; // Essai d'échanger un propriété
console.log(personne.age); // 25 (pas changé !)

personne.email = "alice@mail.com"; // Essai d'ajouter une propriété
console.log(personne.email); // undefined (pas ajouté !)

delete personne.nom; // Essai de supprimer
console.log(personne.nom); // "Alice" (pas supprimé !)

// seal() = on peut MODIFIER les propriétés existantes
// MAIS pas ajouter ou supprimer
let voiture = {
  marque: "Tesla",
  annee: 2023
};

Object.seal(voiture);

voiture.marque = "BMW"; // OK, modifie
console.log(voiture.marque); // BMW

voiture.couleur = "bleu"; // IMPOSSIBLE, ajouter
console.log(voiture.couleur); // undefined
```

### Cloner un objet - Les 3 façons

```javascript
let original = {
  nom: "Alice",
  adresse: { ville: "Paris" }
};

// FAÇON 1 : Shallow clone avec spread (la plus courante)
let copie1 = { ...original };
copie1.nom = "Bob";
console.log(original.nom); // Alice (pas changé)
console.log(copie1.nom); // Bob

// ⚠️ MAIS les propriétés imbriquées restent LIÉES !
copie1.adresse.ville = "Lyon";
console.log(original.adresse.ville); // Lyon (CHANGÉ !)

// FAÇON 2 : Deep clone avec JSON (marche pas toujours)
let copie2 = JSON.parse(JSON.stringify(original));
copie2.adresse.ville = "Marseille";
console.log(original.adresse.ville); // Paris (pas changé !)

// FAÇON 3 : Bibliothèque comme lodash (pour les cas complexes)
// import _ from 'lodash';
// let copie3 = _.cloneDeep(original);
```

### Objets vs références - Concept très important

```javascript
// Primitifs (number, string, boolean) = copie par VALEUR
let a = 5;
let b = a;
b = 10;
console.log(a); // 5 (pas changé)

// Objets = copie par RÉFÉRENCE
let personne1 = { nom: "Alice" };
let personne2 = personne1; // Les deux pointent vers le MÊME objet
personne2.nom = "Bob";
console.log(personne1.nom); // Bob (CHANGÉ !)

// C'est pourquoi il y a deux variables mises à jour
// Elles POINTENT vers le même objet en mémoire
console.log(personne1 === personne2); // true (même objet !)

// Avec une copie shallow
let personne3 = { ...personne1 };
personne3.nom = "Charlie";
console.log(personne1.nom); // Bob (pas changé)
console.log(personne3.nom); // Charlie
console.log(personne1 === personne3); // false (objets différents)
```

### Application au jeu de mémoire

```javascript
// Objet pour stocker les statistiques du jeu
let jeu = {
  pairesActuelles: 0,
  tempsEcoule: 0,
  cartesCachees: true,
  cartesDuJeu: [
    { id: 1, photo: "pomme", trouvee: false },
    { id: 2, photo: "pomme", trouvee: false },
    { id: 3, photo: "banane", trouvee: false },
    { id: 4, photo: "banane", trouvee: false }
  ],
  
  // Méthode pour augmenter le score
  augmenterScore() {
    this.pairesActuelles++;
  },
  
  // Méthode pour marquer une carte comme trouvée
  marquerlCarteCommeR(id) {
    let carte = this.cartesDuJeu.find(c => c.id === id);
    if (carte) {
      carte.trouvee = true;
    }
  },
  
  // Méthode pour réinitialiser le jeu
  reinitialiser() {
    this.pairesActuelles = 0;
    this.tempsEcoule = 0;
    this.cartesDuJeu.forEach(carte => {
      carte.trouvee = false;
    });
  }
};

// Utiliser les méthodes
jeu.augmenterScore();
console.log(jeu.pairesActuelles); // 1

jeu.marquerlCarteCommeR(1);
console.log(jeu.cartesDuJeu[0].trouvee); // true

// Les cartes du DOM ont aussi des attributs data
let carte = document.querySelector(".carte");
console.log(carte.dataset.photo); // la valeur du data-photo

// Comparer deux cartes
let estPaire = premiereCarte.dataset.photo === deuxiemeCarte.dataset.photo;
if (estPaire) {
  console.log("Les cartes correspondent !");
}
```

---

## Manipulation du DOM

### Qu'est-ce que le DOM ?

Le DOM (Document Object Model) est une **représentation en arbre** de la structure HTML. Le navigateur le crée automatiquement quand il charge la page.

**Le DOM c'est quoi ?**
- Une copie de votre HTML sous forme d'objets JavaScript
- Vous pouvez lire et modifier cette copie
- Les modifications s'affichent instantanément dans le navigateur

```
<html>
  <body>
    <h1>Titre</h1>      ← un nœud (node)
    <button>Cliquer</button> ← un nœud enfant de <body>
  </body>
</html>
```

En JavaScript, vous pouvez accéder à chaque élément et le modifier !

---

## PARTIE 1 : SÉLECTIONNER DES ÉLÉMENTS

Il y a **6 façons principales** de sélectionner des éléments :

### 1. getElementById() - Par ID (UN SEUL)

Sélectionne l'élément qui a un **ID spécifique**.

```html
<button id="startBtn">Jouer</button>
<p id="message">Message ici</p>
```

```javascript
// Sélectionner par ID
let bouton = document.getElementById("startBtn");
console.log(bouton); // <button id="startBtn">Jouer</button>

// Ça retourne directement l'élément (pas une liste)
if (bouton) {
  console.log(bouton.textContent); // Affiche : Jouer
}

// Si le ID n'existe pas
let absent = document.getElementById("inexistant");
console.log(absent); // null
```

**Cas d'usage** :
- Sélectionner UN seul élément spécifique
- Rapide et simple
- Marquer un élément particulier (bouton de démarrage, timer, message)

### 2. querySelector() - Premier élément avec CSS (UN SEUL)

Sélectionne le **PREMIER** élément qui correspond à un sélecteur CSS.

```html
<div class="grille">
  <div class="carte">Carte 1</div>
  <div class="carte">Carte 2</div>
  <div class="carte">Carte 3</div>
</div>
```

```javascript
// Sélectionner par classe
let premiere = document.querySelector(".carte");
console.log(premiere); // <div class="carte">Carte 1</div>

// Sélectionner par ID
let grille = document.querySelector("#grille");

// Sélectionner par type
let titre = document.querySelector("h1");

// Combinaisons CSS
let carteDansGrille = document.querySelector(".grille .carte");
let carteAvecData = document.querySelector("[data-photo]");

// Si rien ne correspond
let absent = document.querySelector(".inexistant");
console.log(absent); // null
```

**Tous les sélecteurs CSS marchent** :
```javascript
// Par classe
document.querySelector(".active");

// Par ID
document.querySelector("#main");

// Par attribut
document.querySelector("[data-id='5']");

// Par type
document.querySelector("button");

// Combinaisons
document.querySelector("div.carte");
document.querySelector(".grille > .carte");
document.querySelector("p:first-child");
```

### 3. querySelectorAll() - TOUS les éléments avec CSS (LISTE)

Sélectionne **TOUS** les éléments qui correspondent.

```html
<div class="carte">Carte 1</div>
<div class="carte">Carte 2</div>
<div class="carte">Carte 3</div>
```

```javascript
// Sélectionner tous les éléments avec la classe "carte"
let cartes = document.querySelectorAll(".carte");
console.log(cartes); // NodeList(3) [div.carte, div.carte, div.carte]

// C'est une NodeList (pas un vrai tableau)
console.log(cartes.length); // 3
console.log(cartes[0]); // <div class="carte">Carte 1</div>
console.log(cartes[1]); // <div class="carte">Carte 2</div>
console.log(cartes[2]); // <div class="carte">Carte 3</div>

// Boucler sur le résultat
cartes.forEach(carte => {
  console.log(carte.textContent);
});
// Affiche :
// Carte 1
// Carte 2
// Carte 3

// Si rien ne correspond
let absent = document.querySelectorAll(".inexistant");
console.log(absent.length); // 0 (liste vide)
```

**Différence NodeList vs Array** :

```javascript
let cartes = document.querySelectorAll(".carte");

// NodeList a certaines méthodes
cartes.forEach(carte => {}); // OK

// Mais pas toutes les méthodes d'Array
cartes.map(carte => carte.textContent); // ❌ ERROR

// Solution : convertir en Array
let cartesArray = Array.from(cartes);
cartesArray.map(carte => carte.textContent); // ✅ OK

// Ou utiliser spread operator
let cartes2 = [...cartes];
cartes2.map(carte => carte.textContent); // ✅ OK
```

### 4. getElementsByClassName() - Par nom de classe (LISTE)

Sélectionne **TOUS** les éléments avec une classe spécifique. C'est similaire à `querySelectorAll(".classe")`.

```html
<p class="active">Paragraphe 1</p>
<p class="active">Paragraphe 2</p>
<p>Paragraphe 3</p>
```

```javascript
// Sélectionner par classe
let actifs = document.getElementsByClassName("active");
console.log(actifs.length); // 2

// C'est une HTMLCollection (similaire à NodeList)
console.log(actifs[0]); // <p class="active">Paragraphe 1</p>
console.log(actifs[1]); // <p class="active">Paragraphe 2</p>

// Boucler
for (let i = 0; i < actifs.length; i++) {
  console.log(actifs[i].textContent);
}
```

**Différence **getElementsByClassName** vs **querySelectorAll** ** :

```javascript
// Ancienne façon (getElementsByClassName)
let items = document.getElementsByClassName("item");

// Moderne (querySelectorAll)
let items = document.querySelectorAll(".item");

// Les deux fonctionnent mais querySelectorAll est plus puissant
// Utiliser querySelectorAll !
```

### 5. getElementsByTagName() - Par type d'étiquette (LISTE)

Sélectionne **TOUS** les éléments d'un certain type (p, div, button, etc).

```html
<p>Paragraphe 1</p>
<p>Paragraphe 2</p>
<button>Bouton</button>
```

```javascript
// Tous les paragraphes
let paragraphes = document.getElementsByTagName("p");
console.log(paragraphes.length); // 2

// Tous les boutons
let boutons = document.getElementsByTagName("button");
console.log(boutons.length); // 1

// Tous les divs
let divs = document.getElementsByTagName("div");

// Boucler
for (let p of paragraphes) {
  console.log(p.textContent);
}
```

**Cas d'usage** :
- Sélectionner tous les éléments d'un certain type
- Mais `querySelectorAll("p")` est plus moderne et flexible

### 6. getElementsByName() - Par attribut name (LISTE)

Sélectionne **TOUS** les éléments avec un **attribut name** spécifique. Utile pour les formulaires !

```html
<input type="text" name="email">
<input type="text" name="email">
<input type="password" name="password">
```

```javascript
// Tous les inputs avec name="email"
let emails = document.getElementsByName("email");
console.log(emails.length); // 2

// Tous les inputs avec name="password"
let motsdepasse = document.getElementsByName("password");
console.log(motsdepasse.length); // 1

// Accéder à la valeur d'un input
emails[0].value = "user@email.com";
```

### Résumé des Sélecteurs

| Méthode | Retourne | Cas d'usage |
|---------|----------|-----------|
| `getElementById()` | 1 élément | UN seul élément par ID |
| `querySelector()` | 1 élément | Un avec CSS (flexible) |
| `querySelectorAll()` | Liste | Tous avec CSS (moderne) |
| `getElementsByClassName()` | Liste | Tous par classe (ancien) |
| `getElementsByTagName()` | Liste | Tous par type (ancien) |
| `getElementsByName()` | Liste | Formulaires (name attribute) |

**CONSEIL** : Utilisez `querySelector` et `querySelectorAll` - c'est la façon moderne !

---

## PARTIE 2 : PARCOURIR LE DOM (Traversal)

Une fois que vous avez un élément, vous pouvez en accéder aux éléments voisins.

```
    <body>
      ↓ parent
    <div class="grille">
      ↓ children (enfants)
    <div class="carte"></div>  ← previousSibling / nextSibling
    <div class="carte"></div>
    <div class="carte"></div>
    </div>
    </body>
```

### Accès aux Enfants (children)

```html
<div id="parent">
  <p>Enfant 1</p>
  <p>Enfant 2</p>
  <p>Enfant 3</p>
</div>
```

```javascript
let parent = document.getElementById("parent");

// Tous les enfants directs (HTMLCollection)
let enfants = parent.children;
console.log(enfants.length); // 3
console.log(enfants[0]); // <p>Enfant 1</p>
console.log(enfants[1]); // <p>Enfant 2</p>

// Le premier enfant
console.log(parent.firstElementChild); // <p>Enfant 1</p>

// Le dernier enfant
console.log(parent.lastElementChild); // <p>Enfant 3</p>

// Boucler sur les enfants
for (let enfant of parent.children) {
  console.log(enfant.textContent);
}
```

### Accès aux Nœuds Frères (siblings)

```html
<div>
  <p id="target">Je suis la cible</p>
</div>
```

```javascript
let cible = document.getElementById("target");

// Élément avant
console.log(cible.previousElementSibling); // <p>Avant</p>

// Élément après
console.log(cible.nextElementSibling); // <p>Après</p>

// La différence : Element vs Node
// previousSibling inclut les nœuds de texte (espaces, retours à la ligne)
// previousElementSibling inclut seulement les éléments
```

### Accès au Parent (parent)

```html
<div id="parent">
  <p id="enfant">Je suis l'enfant</p>
</div>
```

```javascript
let enfant = document.getElementById("enfant");

// Le parent direct
console.log(enfant.parentElement); // <div id="parent">

// Le parent du parent
console.log(enfant.parentElement.parentElement); // <body>

// Chercher le parent le plus proche qui a une classe
let carteParent = enfant.closest(".carte");

// Vérifier si un élément contient un autre
let parent = document.getElementById("parent");
console.log(parent.contains(enfant)); // true
```

### Cas Pratique : Traverser l'Arbre

```html
<div class="container">
  <div class="item">
    <h3>Titre</h3>
    <p>Description</p>
    <button class="delete">X</button>
  </div>
</div>
```

```javascript
// Quand on clique sur le bouton delete
let deleteBtn = document.querySelector(".delete");

deleteBtn.addEventListener("click", function() {
  // Trouver le parent .item qui contient ce bouton
  let item = this.closest(".item");
  
  // Accéder aux éléments du même item
  let titre = item.querySelector("h3");
  let description = item.querySelector("p");
  
  console.log(titre.textContent); // Titre
  console.log(description.textContent); // Description
});
```

---

## PARTIE 3 : MODIFIER LE CONTENU TEXTE

### textContent - Texte simple

Change le **texte** à l'intérieur d'un élément.

```html
<p id="message">Ancien texte</p>
```

```javascript
let p = document.getElementById("message");

// Lire le texte
console.log(p.textContent); // Ancien texte

// Modifier le texte
p.textContent = "Nouveau texte";
console.log(p.textContent); // Nouveau texte

// Ça supprime les balises HTML !
p.textContent = "<h1>Titre</h1>"; // Affiche : <h1>Titre</h1> (du texte)

// Ajouter du texte (sans supprimer l'existant)
p.textContent += " - ajouté";
```

### innerHTML - Contenu HTML

Change le **contenu HTML** complet d'un élément.

```html
<div id="container">
  <p>Ancien contenu</p>
</div>
```

```javascript
let div = document.getElementById("container");

// Lire le HTML
console.log(div.innerHTML);
// Affiche : <p>Ancien contenu</p>

// Modifier avec du HTML
div.innerHTML = "<h1>Nouveau titre</h1><p>Nouveau paragraphe</p>";
// La div contient maintenant les deux nouveaux éléments

// Ajouter du HTML (sans supprimer)
div.innerHTML += "<button>Cliquer</button>";

// ⚠️ ATTENTION ! C'est dangereux avec les données utilisateur !
let input = document.querySelector("input").value;
div.innerHTML = input; // Peut exécuter du code malveillant !
```

**Différence textContent vs innerHTML** :

```javascript
let div = document.querySelector("div");

// Avec innerHTML
div.innerHTML = "<b>Gras</b>";
// La div contient une balise <b> réelle

// Avec textContent
div.textContent = "<b>Gras</b>";
// La div affiche littéralement : <b>Gras</b>
```

### innerText - Texte visible

Similaire à `textContent` mais respecte le CSS (!). À éviter généralement.

```javascript
let p = document.querySelector("p");

// Si le texte est caché en CSS, innerText l'ignore
p.style.display = "none";
console.log(p.textContent); // Affiche quand même le texte
console.log(p.innerText); // Vide !
```

### value - Pour les inputs et textarea

Obtient ou modifie la valeur d'un input.

```html
<input type="text" id="nom">
<textarea id="message"></textarea>
<select id="couleur">
  <option>Rouge</option>
  <option>Bleu</option>
</select>
```

```javascript
// Input text
let nom = document.getElementById("nom");
nom.value = "Alice"; // Écrire dans l'input
console.log(nom.value); // Lire la valeur

// Textarea
let message = document.getElementById("message");
message.value = "Mon message";

// Select
let couleur = document.getElementById("couleur");
couleur.value = "Bleu"; // Changer l'option sélectionnée
console.log(couleur.value); // Bleu

// Input checkbox et radio
let checkbox = document.querySelector("input[type='checkbox']");
console.log(checkbox.checked); // true ou false
checkbox.checked = true; // Cocher
```

---

## PARTIE 4 : MODIFIER LES ATTRIBUTS

### Attributs Standard (accès direct)

Pour les attributs courants, accédez-les directement :

```html
<img id="image" src="photo.jpg" alt="Photo" title="Ma photo">
<a id="lien" href="https://example.com">Cliquer</a>
<button id="btn" disabled>Bouton</button>
```

```javascript
// IMG
let img = document.getElementById("image");
console.log(img.src); // photo.jpg
console.log(img.alt); // Photo
img.src = "nouvelle-photo.jpg"; // Changer
img.alt = "Nouvelle photo";

// Lien
let lien = document.getElementById("lien");
console.log(lien.href);
lien.href = "https://autre.com";

// Booléans
let btn = document.getElementById("btn");
console.log(btn.disabled); // true
btn.disabled = false; // Activer
```

### setAttribute() / getAttribute() - Tous les attributs

Pour tous les attributs (y compris custom) :

```html
<div id="boite" data-id="123" custom="valeur"></div>
```

```javascript
let boite = document.getElementById("boite");

// Lire un attribut
console.log(boite.getAttribute("data-id")); // 123
console.log(boite.getAttribute("custom")); // valeur

// Modifier un attribut
boite.setAttribute("data-id", "456");
boite.setAttribute("custom", "nouvelle");

// Ajouter un attribut (s'il n'existe pas)
boite.setAttribute("data-new", "data");

// Vérifier si un attribut existe
if (boite.hasAttribute("custom")) {
  console.log("L'attribut existe");
}

// Supprimer un attribut
boite.removeAttribute("custom");
```

### Attributs data-* (Dataset)

Accédez aux attributs `data-*` facilement :

```html
<div id="item" data-id="123" data-name="Alice" data-age="25"></div>
```

```javascript
let item = document.getElementById("item");

// Accéder via .dataset
console.log(item.dataset.id); // 123
console.log(item.dataset.name); // Alice
console.log(item.dataset.age); // 25

// Les tirets deviennent camelCase
// data-user-id → dataset.userId
let element = document.querySelector("[data-user-id]");
console.log(element.dataset.userId);

// Modifier un data-*
item.dataset.id = "456";
item.dataset.name = "Bob";

// Ajouter un nouveau data-*
item.dataset.newData = "valeur";
// Maintenant : <div ... data-new-data="valeur">

// Supprimer un data-*
delete item.dataset.id;
```

---

## PARTIE 5 : MODIFIER LES CLASSES CSS

### Ajouter, Supprimer, Basculer

```html
<div id="boite" class="active">Boîte</div>
```

```javascript
let boite = document.getElementById("boite");

// Vérifier si a une classe
console.log(boite.classList.contains("active")); // true

// Ajouter une classe
boite.classList.add("highlight");
// Maintenant : class="active highlight"

// Ajouter plusieurs classes
boite.classList.add("focus", "important");

// Supprimer une classe
boite.classList.remove("active");
// Maintenant : class="highlight focus important"

// Supprimer plusieurs
boite.classList.remove("focus", "important");

// Basculer une classe (ajouter si absent, supprimer sinon)
boite.classList.toggle("important");

// Basculer avec force (true = ajouter, false = supprimer)
boite.classList.toggle("active", true); // Ajoute
boite.classList.toggle("active", false); // Supprime

// Remplacer une classe
boite.classList.replace("highlight", "focus");

// Lire toutes les classes
console.log(boite.classList); // DOMTokenList
console.log([...boite.classList]); // ["focus"]
```

### Cas Pratique : Animation de Carte

```javascript
// Quand on clique sur une carte
let carte = document.querySelector(".carte");

carte.addEventListener("click", function() {
  // Si la carte était fermée, l'ouvrir
  if (!this.classList.contains("retournee")) {
    this.classList.add("retournee");
  } else {
    this.classList.remove("retournee");
  }
  
  // Ou plus simplement :
  this.classList.toggle("retournee");
});
```

---

## PARTIE 6 : MODIFIER LES STYLES INLINE

### Propriétés de style

```html
<div id="boite">Boîte</div>
```

```javascript
let boite = document.getElementById("boite");

// Modifier un style
boite.style.width = "200px";
boite.style.height = "100px";
boite.style.backgroundColor = "blue";
boite.style.borderRadius = "10px";

// Les tirets deviennent camelCase
// background-color → backgroundColor
boite.style.marginTop = "20px";
boite.style.fontSize = "18px";

// Lire un style inline
console.log(boite.style.width); // 200px

// Supprimer un style
boite.style.backgroundColor = ""; // Revenir au CSS
```

### Modifier plusieurs styles à la fois

```javascript
let boite = document.getElementById("boite");

// Façon 1 : Ajouter une classe
boite.classList.add("active"); // CSS fait le travail

// Façon 2 : Object.assign
Object.assign(boite.style, {
  width: "200px",
  height: "100px",
  backgroundColor: "blue",
  color: "white",
  padding: "20px"
});

// Façon 3 : cssText (remplace tout)
boite.style.cssText = "width: 200px; height: 100px; background: blue;";
```

### Lire les styles calculés (computed styles)

```javascript
let element = document.querySelector("p");

// Styles appliqués par CSS
let styles = window.getComputedStyle(element);
console.log(styles.color); // rgb(0, 0, 0)
console.log(styles.fontSize); // 16px
console.log(styles.backgroundColor); // rgba(0, 0, 0, 0)

// Accéder à une propriété spécifique
let hauteur = styles.getPropertyValue("height");
```

---

## PARTIE 7 : CRÉER ET AJOUTER DES ÉLÉMENTS

### Créer des éléments

```javascript
// Créer un nouvel élément
let nouveau = document.createElement("div");
nouveau.className = "carte";
nouveau.textContent = "Nouvelle carte";
nouveau.id = "carte-5";

// Créer du texte
let texte = document.createTextNode("Mon texte");

// Créer un élément complexe
let btn = document.createElement("button");
btn.textContent = "Cliquer";
btn.className = "btn-primary";
btn.setAttribute("data-action", "submit");
```

### Ajouter au DOM

#### appendChild() - Ajouter à la fin

```html
<div id="conteneur">
  <p>Paragraphe 1</p>
</div>
```

```javascript
let conteneur = document.getElementById("conteneur");
let nouveau = document.createElement("p");
nouveau.textContent = "Nouveau paragraphe";

// Ajouter à la fin du conteneur
conteneur.appendChild(nouveau);
// Maintenant : <div>
//   <p>Paragraphe 1</p>
//   <p>Nouveau paragraphe</p>
// </div>

// appendChild retourne l'élément ajouté
let resultat = conteneur.appendChild(nouveau);
console.log(resultat === nouveau); // true
```

#### insertBefore() - Ajouter avant un élément

```javascript
let conteneur = document.getElementById("conteneur");
let premier = document.querySelector("p");
let nouveau = document.createElement("p");
nouveau.textContent = "Premier paragraphe";

// Ajouter avant le premier
conteneur.insertBefore(nouveau, premier);
// Maintenant : <div>
//   <p>Premier paragraphe</p>
//   <p>Paragraphe 1</p>
// </div>
```

#### insertAdjacentHTML() - Insérer du HTML HTML

```html
<div id="boite">Contenu</div>
```

```javascript
let boite = document.getElementById("boite");

// Ajouter avant (ouverture)
boite.insertAdjacentHTML("beforebegin", "<p>Avant</p>");

// Ajouter dedans (début)
boite.insertAdjacentHTML("afterbegin", "<span>Début</span>");

// Ajouter dedans (fin)
boite.insertAdjacentHTML("beforeend", "<span>Fin</span>");

// Ajouter après (fermeture)
boite.insertAdjacentHTML("afterend", "<p>Après</p>");

// Résultat :
// <p>Avant</p>
// <div id="boite">
//   <span>Début</span>
//   Contenu
//   <span>Fin</span>
// </div>
// <p>Après</p>
```

### Cas Pratique : Créer une Liste Dynamique

```html
<ul id="liste"></ul>
```

```javascript
let liste = document.getElementById("liste");
let items = ["Alice", "Bob", "Charlie"];

items.forEach(nom => {
  // Créer un <li>
  let li = document.createElement("li");
  li.textContent = nom;
  li.className = "item";
  
  // Ajouter à la liste
  liste.appendChild(li);
});

// Résultat : <ul>
//   <li class="item">Alice</li>
//   <li class="item">Bob</li>
//   <li class="item">Charlie</li>
// </ul>
```

---

## PARTIE 8 : SUPPRIMER DES ÉLÉMENTS

### remove() - Supprimer l'élément

```html
<div id="parent">
  <p id="cible">Paragraphe à supprimer</p>
</div>
```

```javascript
let cible = document.getElementById("cible");

// Supprimer
cible.remove();
// Le paragraphe a disparu

// C'est la façon moderne et simple
```

### removeChild() - Supprimer un enfant depuis le parent

```javascript
let parent = document.getElementById("parent");
let cible = document.getElementById("cible");

// Supprimer depuis le parent
parent.removeChild(cible);
```

### Supprimer le Contenu

```javascript
let element = document.querySelector("div");

// Supprimer tout le contenu (mais pas l'élément)
element.innerHTML = "";

// Ou
element.textContent = "";

// Supprimer tous les enfants
while (element.firstChild) {
  element.removeChild(element.firstChild);
}
```

### Cas Pratique : Supprimer avec Confirmation

```html
<ul id="liste">
  <li>Item 1 <button class="delete">X</button></li>
  <li>Item 2 <button class="delete">X</button></li>
</ul>
```

```javascript
// Délégation d'événements
let liste = document.getElementById("liste");

liste.addEventListener("click", function(e) {
  if (e.target.classList.contains("delete")) {
    // Trouver le <li> parent
    let item = e.target.closest("li");
    
    // Supprimer
    item.remove();
  }
});
```

---

## PARTIE 9 : CLONER DES ÉLÉMENTS

### cloneNode() - Copier un élément

```html
<div id="original">
  <h3>Titre</h3>
  <p>Description</p>
</div>
```

```javascript
let original = document.getElementById("original");

// Cloner sans enfants
let copie1 = original.cloneNode(false);
console.log(copie1); // <div id="original"></div> vide

// Cloner avec enfants (deep clone)
let copie2 = original.cloneNode(true);
console.log(copie2); // <div id="original">
                     //   <h3>Titre</h3>
                     //   <p>Description</p>
                     // </div>

// ⚠️ Attention : les IDs sont aussi clonés !
// Si vous ajoutez la copie au DOM, deux éléments auront le même ID
copie2.id = "copie"; // Changer l'ID
document.body.appendChild(copie2);
```

---

## PARTIE 10 : REMPLACER DES ÉLÉMENTS

### replaceChild() - Remplacer un enfant

```html
<div id="parent">
  <p id="ancien">Ancien texte</p>
</div>
```

```javascript
let parent = document.getElementById("parent");
let ancien = document.getElementById("ancien");

// Créer un nouvel élément
let nouveau = document.createElement("p");
nouveau.textContent = "Nouveau texte";

// Remplacer
parent.replaceChild(nouveau, ancien);
// Maintenant : <div>
//   <p>Nouveau texte</p>
// </div>
```

---

## PARTIE 11 : EXEMPLE COMPLET - GESTIONNAIRE DE TÂCHES

```html
<div id="app">
  <input type="text" id="input" placeholder="Nouvelle tâche">
  <button id="ajouter">Ajouter</button>
  
  <ul id="liste">
    <li data-id="1">
      Tâche 1
      <button class="delete">X</button>
    </li>
  </ul>
</div>
```

```javascript
let input = document.getElementById("input");
let boutonAjouter = document.getElementById("ajouter");
let liste = document.getElementById("liste");
let id = 2;

// Ajouter une tâche
boutonAjouter.addEventListener("click", () => {
  if (input.value === "") return;
  
  // Créer un <li>
  let li = document.createElement("li");
  li.setAttribute("data-id", id++);
  
  // Créer le texte
  let span = document.createElement("span");
  span.textContent = input.value;
  
  // Créer le bouton supprimer
  let btn = document.createElement("button");
  btn.textContent = "X";
  btn.className = "delete";
  
  // Assembler
  li.appendChild(span);
  li.appendChild(btn);
  
  // Ajouter à la liste
  liste.appendChild(li);
  
  // Réinitialiser l'input
  input.value = "";
  input.focus();
});

// Supprimer une tâche (délégation)
liste.addEventListener("click", (e) => {
  if (e.target.classList.contains("delete")) {
    let li = e.target.closest("li");
    li.remove();
  }
});

// Marquer comme complétée
liste.addEventListener("click", (e) => {
  if (e.target.tagName === "SPAN") {
    let li = e.target.closest("li");
    li.classList.toggle("completed");
  }
});
```

---

## APPLICATION AU JEU DE MÉMOIRE

```javascript
// Sélectionner tous les éléments
const grille = document.querySelector(".grille");
const cartes = document.querySelectorAll(".carte");
const startBtn = document.getElementById("startBtn");
const timerDisplay = document.getElementById("timer");
const scoreDisplay = document.getElementById("score");

// Mélanger les cartes (changer l'ordre CSS)
cartes.forEach(carte => {
  carte.style.order = Math.floor(Math.random() * 16);
});

// Ajouter des écouteurs
cartes.forEach(carte => {
  carte.addEventListener("click", function() {
    // Retourner la carte
    this.classList.toggle("retournee");
    
    // Obtenir la valeur
    let valeur = this.dataset.photo;
    
    // Obtenir l'image de l'avant
    let image = this.querySelector(".avant img");
  });
});

// Mettre à jour le timer
function mettreAJourTimer(secondes) {
  timerDisplay.textContent = secondes;
}

// Mettre à jour le score
function mettreAJourScore(paires) {
  scoreDisplay.textContent = paires + "/8";
}

// Réinitialiser le jeu
function reinitialiserJeu() {
  cartes.forEach(carte => {
    carte.classList.remove("retournee", "trouvee");
    carte.style.order = Math.floor(Math.random() * 16);
  });
  
  mettreAJourTimer(60);
  mettreAJourScore(0);
}
```

---

---

## Gestion des Événements

### Pourquoi les événements existent-ils ?

Les pages web sont **réactives**. L'utilisateur fait une ACTION (clic, tape du texte, bouge la souris), et vous voulez y RÉAGIR.

Sans événements, le JavaScript entièrement saisi impossible :
- Impossible de savoir quand quelqu'un clique
- Impossible de savoir quand on change un formulaire
- Impossible de réagir à la saisie de l'utilisateur

Les **événements** permettent de "écouter" les actions de l'utilisateur et de réagir.

### Qu'est-ce qu'un événement ?

Un **événement** est une action que l'utilisateur fait ou que le navigateur déclenche automatiquement.

**Exemples d'événements utilisateur** :
- Cliquer sur un élément (`click`)
- Taper sur le clavier (`keydown`, `keyup`, `keypress`)
- Bouger la souris (`mouseover`, `mouseout`, `mousemove`)
- Soumettre un formulaire (`submit`)
- Changer la valeur d'un input (`change`, `input`)

**Exemples d'événements du navigateur** :
- La page a fini de charger (`load`)
- La page s'apprête à décharger (`beforeunload`)
- Un ressource a fini de charger (`loadend`)

### addEventListener() - La meilleure pratique

`addEventListener()` est le **seul** façon moderne d'ajouter des écouteurs.

```javascript
// Syntaxe : element.addEventListener(type, fonction)
let bouton = document.getElementById("startBtn");

// Ajouter un écouteur
bouton.addEventListener("click", function() {
  console.log("Bouton cliqué !");
});

// Avec une arrow function
bouton.addEventListener("click", () => {
  console.log("Bouton cliqué !");
});

// Vous pouvez ajouter plusieurs écouteurs au même élément
bouton.addEventListener("click", () => {
  console.log("Premier écouteur");
});

bouton.addEventListener("click", () => {
  console.log("Deuxième écouteur");
});

// Les deux s'exécutent quand on clique !
```

**POURQUOI `addEventListener` est meilleur que `onclick` ?**

```javascript
// ❌ MAUVAIS : onclick (ancien)
bouton.onclick = () => {
  console.log("Cliqué");
};

// ❌ PIRE : onclick direct en HTML
// <button onclick="console.log('Cliqué')">Cliquer</button>

// ✅ BON : addEventListener
bouton.addEventListener("click", () => {
  console.log("Cliqué");
});

// Raison : si vous avez plusieurs écouteurs, addEventListener les COMBINE
// Avec onclick, le dernier REMPLACE les précédents
```

### Paramètre : l'objet Event

Quand un écouteur est déclenché, une fonction `event` (ou `e`) est passée **automatiquement**.

```javascript
let bouton = document.querySelector("button");

bouton.addEventListener("click", (event) => {
  console.log(event); // Affiche l'objet event complet
  console.log(event.type); // "click"
  console.log(event.target); // L'élément cliqué
  console.log(event.timeStamp); // Moment du clic
});
```

**Propriétés importantes de event** :

| Propriété | Sens |
|-----------|------|
| `event.type` | Type d'événement ("click", "keydown", etc) |
| `event.target` | L'élément qui a DÉCLENCHÉ l'événement |
| `event.currentTarget` | L'élément qui ÉCOUTE l'événement |
| `event.timeStamp` | Le moment (en millisecondes) |
| `event.key` | La touche appuyée (pour keyboard) |
| `event.code` | Le code de la touche |
| `event.clientX/Y` | Position de la souris |

```javascript
// Cas pratique : savoir quelle touche a été appuyée
document.addEventListener("keydown", (event) => {
  if (event.key === "Enter") {
    console.log("La touche Entrée a été appuyée");
  }
  
  if (event.key === "Escape") {
    console.log("La touche Échap a été appuyée");
  }
});

// Cas pratique : obtenir la position de la souris
document.addEventListener("mousemove", (event) => {
  console.log("Position : (" + event.clientX + ", " + event.clientY + ")");
});
```

### this dans les événements - Très important !

Quand vous utilisez `function()` (pas arrow), **`this` = l'élément qui a déclenché l'événement**.

```javascript
let bouton = document.querySelector("button");

// ✅ BON : function() → this fonctionne
bouton.addEventListener("click", function() {
  console.log(this); // Le bouton
  this.style.backgroundColor = "red"; // Changer la couleur du bouton
});

// ❌ MAUVAIS : arrow function → this ne fonctionne pas
bouton.addEventListener("click", () => {
  console.log(this); // L'objet global (window)
  // this.style.backgroundColor = "red"; // ERROR !
});
```

**Pourquoi cette différence ?**
- Les fonctions classiques créent leur propre `this`
- Les arrow functions héritent le `this` du contexte parent

```javascript
// Cas pratique au jeu de mémoire
const cartes = document.querySelectorAll(".carte");

cartes.forEach(carte => {
  carte.addEventListener("click", function() {
    // 'this' = la carte cliquée
    console.log(this); // <div class="carte">
    
    // Retourner cette carte
    this.classList.add("retournee");
    
    // Obtenir l'attribut data de CETTE carte
    let photo = this.dataset.photo;
  });
});
```

### Les types d'événements principaux

#### Événements SOURIS

```javascript
let element = document.querySelector(".box");

// click = clic du bouton gauche
element.addEventListener("click", () => console.log("Clic !"));

// dblclick = double-clic
element.addEventListener("dblclick", () => console.log("Double-clic !"));

// mousedown = bouton appuyé
element.addEventListener("mousedown", () => console.log("Bouton appuyé"));

// mouseup = bouton relâché
element.addEventListener("mouseup", () => console.log("Bouton relâché"));

// mousemove = souris se déplace
element.addEventListener("mousemove", () => console.log("Souris se déplace"));

// mouseover = souris rentre sur l'élément
element.addEventListener("mouseover", () => console.log("Souris sur l'élément"));

// mouseout = souris sort de l'élément
element.addEventListener("mouseout", () => console.log("Souris hors l'élément"));

// mouseenter = souris rentre (pas bubblie)
element.addEventListener("mouseenter", () => console.log("Souris entre"));

// mouseleave = souris sort (pas bubble)
element.addEventListener("mouseleave", () => console.log("Souris quitte"));

// contextmenu = clic droit
element.addEventListener("contextmenu", (event) => {
  event.preventDefault(); // Empêcher le menu
  console.log("Menu contextuel bloqué");
});
```

#### Événements CLAVIER

```javascript
// keydown = touche appuyée (avant texte)
document.addEventListener("keydown", (event) => {
  console.log(event.key); // La touche : "a", "Enter", "ArrowUp"
  console.log(event.code); // Le code : "KeyA", "Enter", "ArrowUp"
});

// keyup = touche relâchée
document.addEventListener("keyup", (event) => {
  console.log("Touche relâchée : " + event.key);
});

// keypress = touche ayant un caractère (DÉSUÈTE, utiliser keydown)
document.addEventListener("keypress", (event) => {
  console.log(event.key);
});

// Cas pratique : vérifier les touches
document.addEventListener("keydown", (event) => {
  if (event.key === "Enter") {
    console.log("Entrée appuyée");
  }
  
  if (event.key === "Escape") {
    console.log("Échap appuyée");
  }
  
  if (event.code === "Space") {
    console.log("Espace appuyée");
  }
  
  // Touches spéciales
  if (event.ctrlKey && event.key === "s") {
    console.log("Ctrl+S");
  }
  
  if (event.altKey && event.key === "l") {
    console.log("Alt+L");
  }
});
```

#### Événements FORMULAIRES

```javascript
// change = la valeur change ET on sort du champ
let input = document.querySelector("input");
input.addEventListener("change", (event) => {
  console.log("Valeur finale : " + event.target.value);
});

// input = chaque fois qu'on tape (EN DIRECT)
input.addEventListener("input", (event) => {
  console.log("Valeur actuelle : " + event.target.value);
});

// submit = on soumet le formulaire
let form = document.querySelector("form");
form.addEventListener("submit", (event) => {
  event.preventDefault(); // Empêcher l'envoi par défaut
  console.log("Formulaire soumis (sans recharger la page)");
});

// focus = le champ est actif
input.addEventListener("focus", () => {
  console.log("Champ focus");
  input.style.borderColor = "blue";
});

// blur = on sort du champ
input.addEventListener("blur", () => {
  console.log("Champ défocus");
  input.style.borderColor = "gray";
});

// reset = le formulaire est réinitialisé
form.addEventListener("reset", (event) => {
  event.preventDefault(); // Empêcher la réinitialisation
  console.log("Formulaire réinitialisé");
});
```

#### Événements DOCUMENT

```javascript
// load = toute la page a fini de charger
window.addEventListener("load", () => {
  console.log("Page chargée !");
});

// DOMContentLoaded = le HTML a fini de charger (plus rapide que load)
document.addEventListener("DOMContentLoaded", () => {
  console.log("DOM chargé !");
  // C'est ici que vous devriez initialiser votre JavaScript
});

// scroll = on scroll la page
window.addEventListener("scroll", () => {
  console.log("Scroll : " + window.scrollY + "px");
});

// resize = la fenêtre est redimensionnée
window.addEventListener("resize", () => {
  console.log("Taille : " + window.innerWidth + "x" + window.innerHeight);
});

// beforeunload = avant de quitter la page
window.addEventListener("beforeunload", (event) => {
  event.preventDefault();
  console.log("Attention, vous allez quitter la page !");
  return "Êtes-vous sûr ?";
});
```

### Event Bubbling (propagation d'événements)

C'est un concept CRUCIAL à comprendre.

**Les événements "remontent" l'arbre du DOM.**

```html
<div id="parent" style="border: 1px solid; padding: 20px;">
  Parent
  <div id="enfant" style="border: 1px solid; padding: 20px;">
    Enfant
  </div>
</div>
```

```javascript
let parent = document.getElementById("parent");
let enfant = document.getElementById("enfant");

parent.addEventListener("click", () => {
  console.log("Parent cliqué !");
});

enfant.addEventListener("click", () => {
  console.log("Enfant cliqué !");
});

// Vous cliquez sur l'enfant :
// Affiche :
// Enfant cliqué !
// Parent cliqué !   ← L'événement "remonte" !
```

**POURQUOI ?** Parce que l'événement est d'abord géré par l'enfant, puis il "remonte" vers le parent, le grand-parent, etc.

```
Clic sur enfant ?
  ↓
Événement sur enfant (affiche "Enfant cliqué !")
  ↓
Remonte à parent
  ↓
Événement sur parent (affiche "Parent cliqué !")
  ↓
Remonte à document
  ↓
Remonte à window
```

### stopPropagation() - Arrêter la remontée

```javascript
let parent = document.getElementById("parent");
let enfant = document.getElementById("enfant");

parent.addEventListener("click", () => {
  console.log("Parent cliqué !");
});

enfant.addEventListener("click", (event) => {
  event.stopPropagation(); // STOP ! Ne pas remonter
  console.log("Enfant cliqué !");
});

// Vous cliquez sur l'enfant :
// Affiche seulement :
// Enfant cliqué !   ← Parent n'est jamais appelé
```

### preventDefault() - Empêcher l'action par défaut

```javascript
// Cas 1 : Empêcher la navigation d'un lien
let lien = document.querySelector("a");
lien.addEventListener("click", (event) => {
  event.preventDefault(); // Le lien ne navigue pas
  console.log("Navigation annulée !");
});

// Cas 2 : Empêcher l'envoi d'un formulaire
let form = document.querySelector("form");
form.addEventListener("submit", (event) => {
  event.preventDefault(); // Le formulaire n'envoie pas
  console.log("Envoi annulé !");
});

// Cas 3 : Empêcher le menu contextuel
document.addEventListener("contextmenu", (event) => {
  event.preventDefault(); // Le menu droit n'apparaît pas
  console.log("Menu contextuel bloqué");
});

// Différence important :
// stopPropagation() = empêche la PROPAGATION (les événements parents)
// preventDefault() = empêche le COMPORTEMENT PAR DÉFAUT du navigateur
```

### Event Delegation (délégation d'événements) - SUPER PUISSANT

**Le problème** : Et si vous avez 100 éléments ? Ajouter 100 écouteurs c'est inefficace.

**La solution** : Ajouter UN SEUL écouteur au parent, et trouver QUEL enfant a été cliqué.

```html
<ul id="liste">
  <li>Item 1 <button class="delete">X</button></li>
  <li>Item 2 <button class="delete">X</button></li>
  <li>Item 3 <button class="delete">X</button></li>
  <!-- 97 autres items -->
</ul>
```

```javascript
// ❌ MAUVAIS : 100 écouteurs
const items = document.querySelectorAll(".delete");
items.forEach(item => {
  item.addEventListener("click", () => {
    console.log("Supprimé !");
    item.remove();
  });
});

// ✅ BON : UN SEUL écouteur au parent
let liste = document.getElementById("liste");
liste.addEventListener("click", (event) => {
  // Vérifier si c'est un bouton delete qui a été cliqué
  if (event.target.classList.contains("delete")) {
    // Trouver le <li> parent
    let item = event.target.closest("li");
    console.log("Supprimé !");
    item.remove();
  }
});
```

**POURQUOI c'est mieux** :
1. Moins de code
2. Plus rapide (1 écouteur au lieu de 100)
3. Marche AUSSI pour les nouveaux éléments ajoutés dynamiquement !

```javascript
// Si vous AJOUTEZ un nouvel item, l'écouteur marche TOUJOURS
let newItem = document.createElement("li");
newItem.innerHTML = 'Item 4 <button class="delete">X</button>';
liste.appendChild(newItem);

// L'écouteur couvre aussi ce nouvel élément !
// (Tandis qu'avec la première méthode, il ne serait pas couvert)
```

### Supprimer un écouteur

```javascript
function gererClic() {
  console.log("Cliqué !");
}

let bouton = document.querySelector("button");

// Ajouter
bouton.addEventListener("click", gererClic);

// Pour supprimer, il faut la MÊME RÉFÉRENCE
bouton.removeEventListener("click", gererClic);

// ❌ Ça ne fonctionne PAS
bouton.addEventListener("click", () => console.log("Cliqué"));
bouton.removeEventListener("click", () => console.log("Cliqué"));
// Chaque () => ... crée une NOUVELLE fonction

// ✅ Ça fonctionne
const maFonction = () => console.log("Cliqué");
bouton.addEventListener("click", maFonction);
bouton.removeEventListener("click", maFonction);
```

### Application au jeu de mémoire

```javascript
// Sélectionner les éléments
const cartes = document.querySelectorAll(".carte");
const startBtn = document.getElementById("startBtn");
const timerDisplay = document.getElementById("timer");

// IMPORTANT : déclarer en scope global (pour pouvoir les modifier)
let premiereCarte = null;
let deuxiemeCarte = null;
let verrouillerPlateau = false;

// === ÉVÉNEMENT : Démarrer le jeu ===
startBtn.addEventListener("click", () => {
  // Réinitialiser
  premiereCarte = null;
  deuxiemeCarte = null;
  verrouillerPlateau = false;
  
  // Lancer les actions
  melangerCartes();
  demarrerTemps();
});

// === ÉVÉNEMENT : Cliquer sur une carte ===
cartes.forEach(carte => {
  carte.addEventListener("click", function() {
    // Ne pas faire plusieurs clics en même temps
    if (verrouillerPlateau) return;
    
    // Ne pas cliquer sur la même carte deux fois
    if (this === premiereCarte) return;
    
    // Retourner la carte
    this.classList.add("retournee");
    
    // Si c'est la première carte
    if (!premiereCarte) {
      premiereCarte = this;
      return;
    }
    
    // C'est la deuxième carte
    deuxiemeCarte = this;
    
    // Vérifier si c'est une paire
    verifierPaire();
  });
});

// Fonction helper
function verifierPaire() {
  // Verrouiller le plateau
  verrouillerPlateau = true;
  
  // Attendre 500ms avant de vérifier
  setTimeout(() => {
    if (premiereCarte.dataset.photo === deuxiemeCarte.dataset.photo) {
      // Paire trouvée !
      premiereCarte.classList.add("trouvee");
      deuxiemeCarte.classList.add("trouvee");
      
      // Réinitialiser
      [premiereCarte, deuxiemeCarte] = [null, null];
      verrouillerPlateau = false;
    } else {
      // Paire non trouvée
      premiereCarte.classList.remove("retournee");
      deuxiemeCarte.classList.remove("retournee");
      
      // Réinitialiser
      [premiereCarte, deuxiemeCarte] = [null, null];
      verrouillerPlateau = false;
    }
  }, 500);
}

// === ÉVÉNEMENT : Clavier pour redémarrer ===
document.addEventListener("keydown", (event) => {
  if (event.key === "r" || event.key === "R") {
    startBtn.click(); // Simuler un clic
  }
});
```

---

## Structure HTML pour JavaScript

### Comprendre la relation HTML ↔ JavaScript

Le HTML crée la **structure** (une liste d'éléments), et le JavaScript les **contrôle** (ajoute/retire des classes, change du texte, réagit aux clics).

```html
<!-- HTML : Structure -->
<button id="bouton">Cliquez-moi</button>

<!-- JavaScript : Contrôle -->
<script>
  let bouton = document.getElementById("bouton");
  bouton.addEventListener("click", () => {
    console.log("Cliqué !");
  });
</script>
```

### Les attributs HTML essentiels pour JavaScript

#### id (identifiant unique)

L'`id` identifie **uniquement** un élément. Chaque `id` doit être différent.

```html
<h1 id="titre">Mon Titre</h1>
<button id="startBtn">Démarrer</button>
<span id="timer">60</span>
```

```javascript
// Sélectionner par id
let titre = document.getElementById("titre");

// Modifier
titre.textContent = "Nouveau Titre";
```

**Important** : Un id = un seul élément. Ne pas utiliser le même id deux fois.

```html
<!-- ✅ Correct -->
<div id="message1">Message 1</div>
<div id="message2">Message 2</div>

<!-- ❌ Incorrect -->
<div id="message">Message 1</div>
<div id="message">Message 2</div> <!-- id dupliqué -->
```

#### class (classe CSS et JavaScript)

La `class` peut être appliquée à **plusieurs** éléments.

```html
<div class="carte">Carte 1</div>
<div class="carte">Carte 2</div>
<div class="carte">Carte 3</div>
```

```javascript
// Sélectionner tous les éléments avec la classe "carte"
let cartes = document.querySelectorAll(".carte");

// Ajouter une classe à toutes
cartes.forEach(carte => {
  carte.classList.add("active");
});
```

**Cas d'usage** :
- `id` : Un élément spécifique (bouton de démarrage, timer, titre)
- `class` : Plusieurs éléments similaires (cartes, messages, items de liste)

#### data-* (attributs personnalisés)

Les attributs `data-*` servent à **stocker des informations** dans le HTML.

```html
<!-- Stocker le numéro de la paire -->
<div class="carte" data-photo="1">Carte 1</div>
<div class="carte" data-photo="2">Carte 2</div>
<div class="carte" data-photo="1">Carte 3</div> <!-- Même paire -->

<!-- Stocker l'index -->
<div class="item" data-index="0">Item 1</div>
<div class="item" data-index="1">Item 2</div>

<!-- Stocker plusieurs informations -->
<div class="produit" data-id="123" data-prix="29.99" data-nom="Livre">Produit</div>
```

```javascript
// Accéder aux attributs data-*
let carte = document.querySelector(".carte");
console.log(carte.dataset.photo); // Affiche : 1

// Comparer les attributs
let carte1 = document.querySelectorAll(".carte")[0];
let carte2 = document.querySelectorAll(".carte")[2];
console.log(carte1.dataset.photo === carte2.dataset.photo); // Affiche : true

// Accéder à plusieurs données
let produit = document.querySelector(".produit");
console.log(produit.dataset.id); // 123
console.log(produit.dataset.prix); // 29.99
console.log(produit.dataset.nom); // Livre
```

### Organisation basique du HTML

Un fichier HTML pour JavaScript doit avoir cette structure :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mon Application</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- Contenu visible -->
  <div id="app">
    <!-- Les éléments à contrôler avec JavaScript -->
  </div>

  <!-- JavaScript TOUJOURS à la fin du body -->
  <script src="script.js"></script>
</body>
</html>
```

**Pourquoi JavaScript à la fin ?** Parce que le HTML est lu du haut vers le bas. Si le JavaScript est au début, les éléments n'existent pas encore.

```html
<!-- ❌ Mauvais : Script avant les éléments -->
<head>
  <script src="script.js"></script> <!-- Erreur ! Les éléments n'existent pas -->
</head>
<body>
  <button id="bouton">Cliquer</button>
</body>

<!-- ✅ Bon : Script après les éléments -->
<head>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <button id="bouton">Cliquer</button>
  <script src="script.js"></script> <!-- OK, le bouton existe -->
</body>
```

### Exemple complet : Bouton avec JavaScript

#### Étape 1 : Créer la structure HTML

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Mon App</title>
</head>
<body>
  <!-- L'élément à contrôler -->
  <button id="monBouton">Cliquez-moi</button>
  <p id="message"></p>

  <!-- JavaScript pour le contrôler -->
  <script src="script.js"></script>
</body>
</html>
```

#### Étape 2 : Écrire le JavaScript (script.js)

```javascript
// Sélectionner les éléments
let bouton = document.getElementById("monBouton");
let message = document.getElementById("message");

// Ajouter un écouteur
bouton.addEventListener("click", () => {
  message.textContent = "Bouton cliqué !";
  message.style.color = "green";
});
```

**Résultat** : Quand vous cliquez sur le bouton, un message vert apparaît.

### Le processus : HTML → JavaScript → DOM

```
1. HTML crée la structure :
   <button id="bouton">Cliquez-moi</button>

2. JavaScript le sélectionne :
   let bouton = document.getElementById("bouton");

3. JavaScript ajoute un écouteur :
   bouton.addEventListener("click", () => { ... });

4. Utilisateur clique :
   → L'écouteur se déclenche
   → La fonction s'exécute
   → Les modifications s'appliquent au DOM
   → Le navigateur affiche les changements
```

### Structure du jeu de mémoire en détail

Voici comment le HTML, CSS et JavaScript travaillent ensemble dans le jeu :

#### HTML (la structure)

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jeu de Mémoire</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Jeu de Mémoire</h1>
  
  <!-- Timer : JavaScript mettra à jour ce nombre -->
  <p>Temps : <span id="timer">60</span>s</p>
  
  <!-- Bouton : JavaScript y ajoute un écouteur -->
  <button id="startBtn">Jouer</button>
  
  <!-- Grille : JavaScript boucle sur chaque carte -->
  <div class="grille">
    <!-- Chaque carte a :
         - id ou class pour la sélectionner
         - data-photo pour identifier la paire
         - structure interne pour l'animation 3D -->
    
    <div class="carte" data-photo="1">
      <div class="interieur">
        <div class="avant">
          <img src="image/image1.jpg" alt="">
        </div>
        <div class="arriere">
          <img src="image/derrier.png" alt="">
        </div>
      </div>
    </div>
    
    <div class="carte" data-photo="2">
      <div class="interieur">
        <div class="avant">
          <img src="image/image2.jpg" alt="">
        </div>
        <div class="arriere">
          <img src="image/derrier.png" alt="">
        </div>
      </div>
    </div>
    
    <!-- ... autres cartes ... -->
  </div>

  <script src="script.js"></script>
</body>
</html>
```

#### Ce que JavaScript fait avec cette structure

```javascript
// 1. Sélectionner tous les éléments
const cartes = document.querySelectorAll(".carte");      // Toutes les cartes
const startBtn = document.getElementById("startBtn");    // Le bouton
const timerDisplay = document.getElementById("timer");   // Le timer

// 2. Boucler sur les cartes et ajouter des écouteurs
cartes.forEach(carte => {
  carte.addEventListener("click", function() {
    // Quand on clique sur une carte :
    // 1. Ajouter la classe "retournee" (CSS applique la rotation)
    this.classList.add("retournee");
    
    // 2. Récupérer la valeur data-photo pour vérifier la paire
    let valeur = this.dataset.photo;
    console.log("Carte cliquée : " + valeur);
  });
});

// 3. Écouter le bouton de démarrage
startBtn.addEventListener("click", () => {
  // Quand on clique :
  // 1. Mélanger les cartes
  // 2. Démarrer le timer
  // 3. Afficher les cartes
  melangerCartes();
  demarrerTemps();
});

// 4. Mettre à jour le timer
function demarrerTemps() {
  setInterval(() => {
    temps--;
    timerDisplay.textContent = temps; // Changer le nombre affiché
  }, 1000);
}
```

### Exemple simplifié : À quoi sert le data-* ?

Imaginez que vous ne faites que lire le `textContent` :

```html
<!-- ❌ Mauvais : Les infos différentes ne sont pas stockées -->
<div class="carte">Chat</div>
<div class="carte">Chat</div>
<div class="carte">Chien</div>
<div class="carte">Chien</div>
```

JavaScript ne peut pas savoir que les deux premiers sont la "même paire" :

```javascript
let carte1 = document.querySelectorAll(".carte")[0];
let carte2 = document.querySelectorAll(".carte")[1];
console.log(carte1.textContent === carte2.textContent); // true, mais c'est une coïncidence !
```

Avec `data-*` :

```html
<!-- ✅ Bon : Les vraies infos sont bien tracées -->
<div class="carte" data-photo="1">???</div>
<div class="carte" data-photo="1">???</div>
<div class="carte" data-photo="2">???</div>
<div class="carte" data-photo="2">???</div>
```

JavaScript sait exactement quelle paire c'est :

```javascript
let carte1 = document.querySelectorAll(".carte")[0];
let carte2 = document.querySelectorAll(".carte")[1];
console.log(carte1.dataset.photo === carte2.dataset.photo); // true, certainement une paire !
```

### Structure complète pour un débutant

Voici le modèle de base à utiliser pour **tous** vos projets :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Titre de l'App</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- SECTION 1 : Conteneur principal -->
  <div id="app">
    
    <!-- SECTION 2 : Éléments fixes (titre, boutons, etc.) -->
    <h1 id="titre">Mon Application</h1>
    <button id="startBtn">Démarrer</button>
    <p id="message"></p>
    
    <!-- SECTION 3 : Éléments dynamiques (cartes, items, etc.) -->
    <div class="container">
      <div class="item" data-id="1">
        <span class="label">Item 1</span>
        <button class="delete-btn">Supprimer</button>
      </div>
      <div class="item" data-id="2">
        <span class="label">Item 2</span>
        <button class="delete-btn">Supprimer</button>
      </div>
    </div>
  </div>

  <!-- SECTION 4 : JavaScript TOUJOURS à la fin -->
  <script src="script.js"></script>
</body>
</html>
```

```javascript
// SCRIPT.JS : Contrôle la structure HTML

// 1. Sélectionner les éléments fixes
const startBtn = document.getElementById("startBtn");
const message = document.getElementById("message");

// 2. Sélectionner les éléments dynamiques
const items = document.querySelectorAll(".item");

// 3. Ajouter des écouteurs aux éléments fixes
startBtn.addEventListener("click", () => {
  message.textContent = "Application démarrée !";
});

// 4. Ajouter des écouteurs aux éléments dynamiques
items.forEach(item => {
  let deleteBtn = item.querySelector(".delete-btn");
  
  deleteBtn.addEventListener("click", () => {
    item.remove(); // Supprimer l'élément
  });
});
```

### Points clés à retenir

1. **HTML crée la structure** : Les éléments avec id, class, et data-*
2. **CSS crée l'apparence** : La mise en page et les styles
3. **JavaScript ajoute l'interactivité** : Écoute les clics, modifie le contenu

```html
<!-- HTML -->
<button id="btn">Cliquer</button>

<!-- CSS (dans style.css) -->
<style>
  #btn {
    background: blue;
    color: white;
  }
  #btn:hover {
    background: darkblue;
  }
</style>

<!-- JavaScript (dans script.js) -->
<script>
  let btn = document.getElementById("btn");
  btn.addEventListener("click", () => {
    alert("Bouton cliqué !");
  });
</script>
```

4. **Les attributs id et class sont les "adresses"** :
   - `id` = une seule adresse (un seul élément)
   - `class` = plusieurs adresses (plusieurs éléments)

5. **Les attributs data-* stockent les infos** :
   - Utilisez-les pour identifier les éléments sans duplication
   - Accédez-les avec `.dataset.nomDeLAttribut`

---

## Exercices avec Corrections

## Exercices avec Corrections

### Exercice 0 : Créer la structure HTML de base

**Énoncé** :
Créer un fichier HTML avec :
1. Un titre (h1) avec id="titre"
2. Un paragraphe avec id="contenu"
3. Un bouton avec id="ajouter"
4. Un script qui charge "script.js"

Assurez-vous que le script est au bon endroit.

```html
<!-- Votre code ici -->
```

**Correction** :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ma Première App</title>
</head>
<body>
  <h1 id="titre">Bienvenue</h1>
  <p id="contenu">Ceci est mon premier contenu</p>
  <button id="ajouter">Ajouter</button>

  <!-- Script à la fin du body -->
  <script src="script.js"></script>
</body>
</html>
```

**Explications** :
- `<!DOCTYPE html>` : Indique au navigateur que c'est du HTML5
- `<meta charset="UTF-8">` : Permet d'utiliser les caractères spéciaux (é, à, ç, etc.)
- `<meta name="viewport"...>` : Rend le site responsive sur mobile
- `<script src="script.js"></script>` à la fin du `<body>` : Le HTML est chargé avant le JavaScript

---

### Exercice 1 : Comprendre id et class

**Énoncé** :
Créer un HTML avec :
1. Un élément avec id="special" et du texte "Élément spécial"
2. Trois éléments avec class="carte" et du texte "Carte 1", "Carte 2", "Carte 3"

Puis en JavaScript :
1. Sélectionner l'élément avec l'id "special" et afficher son texte
2. Sélectionner tous les éléments avec la classe "carte" et afficher leur nombre

```html
<!-- Votre HTML ici -->
```

```javascript
// Votre JavaScript ici
```

**Correction** :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>ID vs Class</title>
</head>
<body>
  <!-- Un seul élément avec cet id -->
  <div id="special">Élément spécial</div>

  <!-- Plusieurs éléments avec cette class -->
  <div class="carte">Carte 1</div>
  <div class="carte">Carte 2</div>
  <div class="carte">Carte 3</div>

  <script src="script.js"></script>
</body>
</html>
```

```javascript
// Sélectionner par id (un seul)
let special = document.getElementById("special");
console.log(special.textContent); // Affiche : Élément spécial

// Sélectionner par class (plusieurs)
let cartes = document.querySelectorAll(".carte");
console.log("Nombre de cartes : " + cartes.length); // Affiche : 3

// Afficher le texte de chaque carte
cartes.forEach(carte => {
  console.log(carte.textContent);
});
// Affiche :
// Carte 1
// Carte 2
// Carte 3
```

---

### Exercice 2 : Utiliser data-* pour identifier les éléments

**Énoncé** :
Créer un HTML avec 4 div représentant des produits.
Chacun a :
- Une classe "produit"
- Un attribut data-prix avec le prix
- Du texte avec le nom

En JavaScript :
1. Afficher le prix de chaque produit
2. Trouver les produits > 20€
3. Calculer le prix total

```html
<!-- Votre HTML ici -->
```

```javascript
// Votre JavaScript ici
```

**Correction** :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Produits</title>
</head>
<body>
  <div class="produit" data-prix="10">Livre</div>
  <div class="produit" data-prix="25">Montre</div>
  <div class="produit" data-prix="15">Stylo</div>
  <div class="produit" data-prix="30">Téléphone</div>

  <script src="script.js"></script>
</body>
</html>
```

```javascript
let produits = document.querySelectorAll(".produit");

// 1. Afficher le prix de chaque produit
console.log("=== Tous les prix ===");
produits.forEach(produit => {
  let prix = produit.dataset.prix;
  console.log(produit.textContent + " : " + prix + "€");
});

// 2. Trouver les produits > 20€
console.log("=== Produits > 20€ ===");
produits.forEach(produit => {
  let prix = parseFloat(produit.dataset.prix);
  if (prix > 20) {
    console.log(produit.textContent + " : " + prix + "€");
  }
});

// 3. Calculer le prix total
console.log("=== Prix total ===");
let total = 0;
produits.forEach(produit => {
  let prix = parseFloat(produit.dataset.prix);
  total += prix;
});
console.log("Total : " + total + "€");

// Résultat :
// === Tous les prix ===
// Livre : 10€
// Montre : 25€
// Stylo : 15€
// Téléphone : 30€
// === Produits > 20€ ===
// Montre : 25€
// Téléphone : 30€
// === Prix total ===
// Total : 80€
```

---

### Exercice 3 : Créer une fonction simple

**Énoncé** :
Créer une fonction `calculerMoyenne()` qui prend 3 notes en paramètres et affiche la moyenne.

```javascript
// Votre code ici
```

**Correction** :

```javascript
function calculerMoyenne(note1, note2, note3) {
  let moyenne = (note1 + note2 + note3) / 3;
  console.log("La moyenne est : " + moyenne);
}

calculerMoyenne(15, 18, 16); // Affiche : La moyenne est : 16.333...
calculerMoyenne(10, 12, 14); // Affiche : La moyenne est : 12
```

---

### Exercice 2 : Fonction avec return

**Énoncé** :
Créer une fonction `estMajeur()` qui prend un âge en paramètre et **retourne** true s'il est majeur (18 ans ou plus), sinon false.

```javascript
// Votre code ici
```

**Correction** :

```javascript
function estMajeur(age) {
  if (age >= 18) {
    return true;
  }
  return false;
}

// Ou plus court :
function estMajeur(age) {
  return age >= 18;
}

console.log(estMajeur(25)); // Affiche : true
console.log(estMajeur(16)); // Affiche : false
```

---

### Exercice 3 : Travailler avec les tableaux

**Énoncé** :
Créer un tableau de 5 nombres. Afficher :
1. Le nombre total d'éléments
2. Le premier élément
3. Le dernier élément
4. La somme de tous les éléments

```javascript
// Votre code ici
```

**Correction** :

```javascript
let nombres = [10, 20, 30, 40, 50];

// 1. Le nombre total d'éléments
console.log("Nombre d'éléments : " + nombres.length); // 5

// 2. Le premier élément
console.log("Premier : " + nombres[0]); // 10

// 3. Le dernier élément
console.log("Dernier : " + nombres[nombres.length - 1]); // 50

// 4. La somme
let somme = 0;
nombres.forEach(nombre => {
  somme += nombre;
});
console.log("Somme : " + somme); // 150
```

---

### Exercice 4 : Utiliser map() et filter()

**Énoncé** :
Créer un tableau `prix = [10, 25, 5, 30, 15]`.
1. Créer un nouveau tableau avec les prix augmentés de 10%
2. Créer un nouveau tableau avec seulement les prix > 10

```javascript
// Votre code ici
```

**Correction** :

```javascript
let prix = [10, 25, 5, 30, 15];

// 1. Augmenter de 10%
let prixAugmentes = prix.map(p => p * 1.1);
console.log(prixAugmentes); // [11, 27.5, 5.5, 33, 16.5]

// 2. Filtrer les prix > 10
let prixEleves = prix.filter(p => p > 10);
console.log(prixEleves); // [25, 30, 15]
```

---

### Exercice 5 : Travailler avec les objets

**Énoncé** :
Créer un objet `livre` avec les propriétés : titre, auteur, annee, pages.
Afficher les informations et calculer si le livre est ancien (> 50 ans).

```javascript
// Votre code ici
```

**Correction** :

```javascript
let livre = {
  titre: "Le Seigneur des Anneaux",
  auteur: "J.R.R. Tolkien",
  annee: 1954,
  pages: 1178
};

console.log("Titre : " + livre.titre);
console.log("Auteur : " + livre.auteur);
console.log("Année : " + livre.annee);
console.log("Pages : " + livre.pages);

let anneeActuelle = new Date().getFullYear();
let age = anneeActuelle - livre.annee;

if (age > 50) {
  console.log("C'est un vieux livre (" + age + " ans)");
} else {
  console.log("C'est un livre récent (" + age + " ans)");
}
// Affiche : C'est un vieux livre (70 ans)
```

---

### Exercice 6 : Manipulation du DOM

**Énoncé** :
Vous avez ce HTML :

```html
<h1 id="titre">Jeu de Mémoire</h1>
<button id="bouton">Changer le titre</button>
<div class="message"></div>
```

Quand on clique sur le bouton, changer le titre en "Nouveau Titre" et afficher un message dans le div.

```javascript
// Votre code ici
```

**Correction** :

```javascript
let bouton = document.getElementById("bouton");
let titre = document.getElementById("titre");
let messageDiv = document.querySelector(".message");

bouton.addEventListener("click", () => {
  titre.textContent = "Nouveau Titre";
  messageDiv.textContent = "Le titre a été changé !";
});
```

---

### Exercice 7 : Événements sur les cartes

**Énoncé** :
Vous avez ce HTML :

```html
<div class="carte">Carte 1</div>
<div class="carte">Carte 2</div>
<div class="carte">Carte 3</div>
```

Ajouter un écouteur à chaque carte pour que quand on clique, elle change de couleur (ajoute la classe "active").

```javascript
// Votre code ici
```

**Correction** :

```javascript
let cartes = document.querySelectorAll(".carte");

cartes.forEach(carte => {
  carte.addEventListener("click", function() {
    this.classList.add("active");
  });
});
```

Avec le CSS :

```css
.carte.active {
  background-color: blue;
  color: white;
}
```

---

### Exercice 8 : Combiner tout ensemble

**Énoncé** :
Créer un mini-jeu de mémoire simple :
- 4 divs "carte" avec les valeurs 1, 1, 2, 2 (dans un attribut data-value)
- Les cartes sont cachées au départ
- Quand on clique, afficher la valeur (si vide, sinon passer)
- Si deux cartes ont la même valeur = match (les désactiver)
- Si différentes, les recacher après 1 seconde
- Compteur de matches

```html
<div id="nombreMatches">Matches : 0</div>
<div class="grille">
  <div class="carte" data-value="1"></div>
  <div class="carte" data-value="1"></div>
  <div class="carte" data-value="2"></div>
  <div class="carte" data-value="2"></div>
</div>
```

```javascript
// Votre code ici
```

**Correction** :

```javascript
const cartes = document.querySelectorAll(".carte");
const compteur = document.getElementById("nombreMatches");
let premiereCarte = null;
let deuxiemeCarte = null;
let matches = 0;
let verrouillee = false;

cartes.forEach(carte => {
  carte.addEventListener("click", function() {
    // Ignorer si verrouillée ou si la carte est déjà affichée
    if (verrouillee || this.textContent) return;
    
    // Afficher la valeur
    this.textContent = this.dataset.value;
    
    // Si première carte
    if (!premiereCarte) {
      premiereCarte = this;
      return;
    }
    
    // Si deuxième carte
    deuxiemeCarte = this;
    verrouillee = true;
    
    // Vérifier si elles correspondent
    if (premiereCarte.dataset.value === deuxiemeCarte.dataset.value) {
      // Match !
      premiereCarte.style.pointerEvents = "none";
      deuxiemeCarte.style.pointerEvents = "none";
      matches++;
      compteur.textContent = "Matches : " + matches;
      
      premiereCarte = null;
      deuxiemeCarte = null;
      verrouillee = false;
    } else {
      // Pas de match
      setTimeout(() => {
        premiereCarte.textContent = "";
        deuxiemeCarte.textContent = "";
        premiereCarte = null;
        deuxiemeCarte = null;
        verrouillee = false;
      }, 1000);
    }
  });
});
```

---

### Exercice 9 : Créer des éléments dynamiquement

**Énoncé** :
Créer un formulaire avec un input et un bouton.
Quand on écrit du texte et on clique, ajouter le texte à une liste (ul).

```html
<input type="text" id="input" placeholder="Entrez un texte">
<button id="ajouter">Ajouter</button>
<ul id="liste"></ul>
```

```javascript
// Votre code ici
```

**Correction** :

```javascript
let input = document.getElementById("input");
let bouton = document.getElementById("ajouter");
let liste = document.getElementById("liste");

bouton.addEventListener("click", () => {
  if (input.value === "") return; // Ne rien faire si vide
  
  // Créer un élément li
  let li = document.createElement("li");
  li.textContent = input.value;
  
  // L'ajouter à la liste
  liste.appendChild(li);
  
  // Vider l'input
  input.value = "";
  input.focus();
});

// Bonus : les éléments de la liste peuvent être cliqués pour être supprimés
liste.addEventListener("click", (event) => {
  if (event.target.tagName === "LI") {
    event.target.remove();
  }
});
```

---

### Exercice 10 : Appliquer au jeu de mémoire

**Énoncé** :
Améliorer l'exercice 8 (mini-jeu) :
1. Ajouter un timer de 30 secondes
2. Si pas de victoire dans le temps, afficher "Perdu !"
3. Si toutes les paires trouvées, afficher "Gagné !"

```javascript
// Votre code ici
```

**Correction** :

```javascript
const cartes = document.querySelectorAll(".carte");
const compteur = document.getElementById("nombreMatches");
let premiereCarte = null;
let deuxiemeCarte = null;
let matches = 0;
let verrouillee = false;
let temps = 30;
let jeuTermine = false;

// Démarrer le timer
let timer = setInterval(() => {
  temps--;
  console.log("Temps restant : " + temps);
  
  if (temps <= 0) {
    clearInterval(timer);
    jeuTermine = true;
    alert("Temps écoulé ! Você avez trouvé " + matches + " matches.");
    return;
  }
  
  // Victoire
  if (matches === 2) {
    clearInterval(timer);
    jeuTermine = true;
    alert("Gagné ! Vous avez trouvé toutes les paires en " + (30 - temps) + " secondes !");
    return;
  }
}, 1000);

cartes.forEach(carte => {
  carte.addEventListener("click", function() {
    if (jeuTermine || verrouillee || this.textContent) return;
    
    this.textContent = this.dataset.value;
    
    if (!premiereCarte) {
      premiereCarte = this;
      return;
    }
    
    deuxiemeCarte = this;
    verrouillee = true;
    
    if (premiereCarte.dataset.value === deuxiemeCarte.dataset.value) {
      premiereCarte.style.pointerEvents = "none";
      deuxiemeCarte.style.pointerEvents = "none";
      matches++;
      compteur.textContent = "Matches : " + matches;
      
      premiereCarte = null;
      deuxiemeCarte = null;
      verrouillee = false;
    } else {
      setTimeout(() => {
        premiereCarte.textContent = "";
        deuxiemeCarte.textContent = "";
        premiereCarte = null;
        deuxiemeCarte = null;
        verrouillee = false;
      }, 1000);
    }
  });
});
```

---

### Exercice 11 : Utiliser les classes CSS avec JavaScript

**Énoncé** :
Créer un HTML avec une carte et du CSS pour l'animer :
- Au départ, la carte a class="carte"
- Quand on clique, ajouter class="retournee"
- Quand on clique à nouveau, enlever class="retournee"

```html
<div class="carte" data-value="A">
  <div class="interieur">
    <div class="avant">?</div>
    <div class="arriere">A</div>
  </div>
</div>
```

```css
/* À remplir */
```

```javascript
// Votre code ici
```

**Correction** :

```css
.carte {
  width: 100px;
  height: 100px;
  cursor: pointer;
  perspective: 1000px;
}

.interieur {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 0.6s;
  transform-style: preserve-3d;
}

.carte.retournee .interieur {
  transform: rotateY(180deg);
}

.avant, .arriere {
  position: absolute;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  backface-visibility: hidden;
  font-size: 40px;
  font-weight: bold;
}

.avant {
  background-color: blue;
  color: white;
}

.arriere {
  background-color: green;
  color: white;
  transform: rotateY(180deg);
}
```

```javascript
let carte = document.querySelector(".carte");

carte.addEventListener("click", function() {
  // Basculer la classe "retournee"
  this.classList.toggle("retournee");
});
```

**Explications clés** :
- `classList.toggle()` : Ajoute la classe si elle n'existe pas, l'enlève si elle existe
- `transform: rotateY(180deg)` : Pivote l'élément sur l'axe Y
- `backface-visibility: hidden` : Cache l'arrière de l'élément quand il est tourné
- `perspective: 1000px` : Crée l'effet 3D

---

### Exercice 12 : Jeu de mémoire simple (2x2)

**Énoncé** :
Créer un jeu de mémoire simplifié avec 4 cartes (2 paires) :
- Afficher le nombre de paires trouvées
- Les cartes doivent se retourner au clic
- Si elles correspondent, les gardent ouvertes
- Si pas match, les refermer après 1 seconde
- Afficher "Gagné!" quand toutes les paires sont trouvées

```html
<div id="compteur">Paires trouvées : 0</div>
<div class="grille">
  <div class="carte" data-value="1">
    <div class="interieur">
      <div class="avant">?</div>
      <div class="arriere">🌟</div>
    </div>
  </div>
  <!-- Ajouter 3 autres cartes avec des valeurs 1, 2, 2 -->
</div>
```

```javascript
// Votre code ici
```

**Correction** :

```javascript
const cartes = document.querySelectorAll(".carte");
const compteur = document.getElementById("compteur");
let premiereCarte = null;
let deuxiemeCarte = null;
let pairesAssociees = 0;
let verrouillee = false;

cartes.forEach(carte => {
  carte.addEventListener("click", function() {
    // Ne rien faire si déjà retournée, verrouillée, ou si c'est la première carte
    if (this.classList.contains("retournee") || verrouillee) return;
    
    // Retourner la carte
    this.classList.add("retournee");
    
    // Si c'est la première carte
    if (!premiereCarte) {
      premiereCarte = this;
      return;
    }
    
    // C'est la deuxième carte
    deuxiemeCarte = this;
    verrouillee = true;
    
    // Vérifier si elles correspondent
    if (premiereCarte.dataset.value === deuxiemeCarte.dataset.value) {
      // Match !
      pairesAssociees++;
      compteur.textContent = "Paires trouvées : " + pairesAssociees;
      
      premiereCarte = null;
      deuxiemeCarte = null;
      verrouillee = false;
      
      // Vérifier la victoire
      if (pairesAssociees === 2) {
        setTimeout(() => {
          alert("Gagné ! Vous avez trouvé toutes les paires !");
        }, 500);
      }
    } else {
      // Pas de match : refermer après 1 seconde
      setTimeout(() => {
        premiereCarte.classList.remove("retournee");
        deuxiemeCarte.classList.remove("retournee");
        premiereCarte = null;
        deuxiemeCarte = null;
        verrouillee = false;
      }, 1000);
    }
  });
});
```

**Concepts utilisés** :
- `classList.contains()` : Vérifier si une classe existe
- `classList.remove()` : Enlever une classe
- `dataset.value` : Récupérer l'attribut data-value
- `setTimeout()` : Attendre avant d'exécuter du code

---

### Exercice 13 : Jeu de mémoire complet avec images et timer

**Énoncé** :
Créer le jeu de mémoire complet avec :
1. 16 cartes (8 paires) avec images
2. Un bouton "Démarrer"
3. Un timer qui compte les secondes
4. Un compteur de paires trouvées
5. Afficher "Gagné!" quand toutes les paires sont trouvées
6. Afficher "Perdu!" si le temps s'épuise (60 secondes)

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Jeu de Mémoire Complet</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Jeu de Mémoire</h1>
  
  <div class="info">
    <div>Temps : <span id="temps">0</span>s</div>
    <div>Paires : <span id="paires">0</span>/8</div>
  </div>
  
  <button id="demarrer">Démarrer</button>
  
  <div class="grille">
    <!-- 16 cartes avec different data-photo values -->
  </div>
  
  <script src="script.js"></script>
</body>
</html>
```

```javascript
// Votre code ici
```

**Correction** :

```javascript
// Variables principales
const boutonDemarrer = document.getElementById("demarrer");
const affichageTemps = document.getElementById("temps");
const affichagePaires = document.getElementById("paires");
const grille = document.querySelector(".grille");

let cartes = [];
let premiereCarte = null;
let deuxiemeCarte = null;
let pairesAssociees = 0;
let verrouillee = false;
let jeuEnCours = false;
let temps = 0;
let timerInterval = null;

// Créer les cartes au démarrage
function initierJeu() {
  grille.innerHTML = ""; // Vider la grille
  
  // Créer 16 cartes (8 paires)
  const valeurs = [1, 1, 2, 2, 3, 3, 4, 4, 5, 5, 6, 6, 7, 7, 8, 8];
  valeurs.sort(() => Math.random() - 0.5); // Mélanger
  
  valeurs.forEach(valeur => {
    const carte = document.createElement("div");
    carte.className = "carte";
    carte.dataset.photo = valeur;
    carte.innerHTML = `
      <div class="interieur">
        <div class="avant">?</div>
        <div class="arriere">📷 ${valeur}</div>
      </div>
    `;
    
    grille.appendChild(carte);
    cartes.push(carte);
  });
  
  // Ajouter les écouteurs aux cartes
  cartes.forEach(carte => {
    carte.addEventListener("click", retournerCarte);
  });
}

// Démarrer le jeu
function demarrerJeu() {
  if (jeuEnCours) return;
  
  jeuEnCours = true;
  temps = 0;
  pairesAssociees = 0;
  premiereCarte = null;
  deuxiemeCarte = null;
  verrouillee = false;
  
  initierJeu();
  
  // Démarrer le timer
  timerInterval = setInterval(() => {
    temps++;
    affichageTemps.textContent = temps;
    
    // Défaite si 60 secondes
    if (temps >= 60) {
      terminerJeu(false);
    }
  }, 1000);
  
  boutonDemarrer.textContent = "Jeu en cours...";
  boutonDemarrer.disabled = true;
}

// Retourner une carte
function retournerCarte() {
  if (!jeuEnCours || verrouillee || this.classList.contains("retournee")) return;
  
  this.classList.add("retournee");
  
  if (!premiereCarte) {
    premiereCarte = this;
    return;
  }
  
  deuxiemeCarte = this;
  verrouillee = true;
  
  // Vérifier le match
  if (premiereCarte.dataset.photo === deuxiemeCarte.dataset.photo) {
    pairesAssociees++;
    affichagePaires.textContent = pairesAssociees;
    
    premiereCarte = null;
    deuxiemeCarte = null;
    verrouillee = false;
    
    // Vérifier la victoire
    if (pairesAssociees === 8) {
      terminerJeu(true);
    }
  } else {
    setTimeout(() => {
      premiereCarte.classList.remove("retournee");
      deuxiemeCarte.classList.remove("retournee");
      premiereCarte = null;
      deuxiemeCarte = null;
      verrouillee = false;
    }, 1000);
  }
}

// Terminer le jeu
function terminerJeu(victoire) {
  jeuEnCours = false;
  clearInterval(timerInterval);
  
  if (victoire) {
    alert("🎉 Gagné ! Vous avez trouvé toutes les paires en " + temps + " secondes !");
  } else {
    alert("😢 Perdu ! Le temps s'est écoulé !");
  }
  
  boutonDemarrer.textContent = "Rejouer";
  boutonDemarrer.disabled = false;
}

// Écouteur du bouton Démarrer
boutonDemarrer.addEventListener("click", demarrerJeu);

// Appeler initierJeu() au chargement
initierJeu();
```

**CSS minimal** :

```css
body {
  font-family: Arial, sans-serif;
  text-align: center;
  padding: 20px;
}

.info {
  display: flex;
  justify-content: center;
  gap: 30px;
  margin: 20px 0;
  font-size: 18px;
  font-weight: bold;
}

.grille {
  display: grid;
  grid-template-columns: repeat(4, 100px);
  gap: 10px;
  justify-content: center;
  margin: 30px 0;
}

.carte {
  width: 100px;
  height: 100px;
  cursor: pointer;
  perspective: 1000px;
}

.interieur {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 0.6s;
  transform-style: preserve-3d;
}

.carte.retournee .interieur {
  transform: rotateY(180deg);
}

.avant, .arriere {
  position: absolute;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  backface-visibility: hidden;
  font-size: 40px;
  font-weight: bold;
  border-radius: 5px;
}

.avant {
  background-color: #3498db;
  color: white;
}

.arriere {
  background-color: #2ecc71;
  color: white;
  transform: rotateY(180deg);
}

button {
  padding: 10px 30px;
  font-size: 16px;
  background-color: #e74c3c;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background-color: #c0392b;
}

button:disabled {
  background-color: #95a5a6;
  cursor: not-allowed;
}
```

**Résumé de l'exercice 13** :
- Initialisation du jeu avec `initierJeu()`
- Mélange des cartes avec `.sort(() => Math.random() - 0.5)`
- Gestion du timer avec `setInterval()`
- Logique de match et de victoire/défaite
- Réinitialisation complète pour "Rejouer"

---

## Récapitulatif

### Les 5 concepts clés

1. **Les Fonctions** : Blocs de code réutilisables qui font une tâche spécifique
2. **Les Tableaux** : Listes d'éléments accessibles par index avec des méthodes utiles
3. **Les Objets** : Collections de propriétés et méthodes groupées logiquement
4. **Manipulation du DOM** : Sélectionner, modifier et créer des éléments HTML
5. **Gestion des Événements** : Réagir aux actions de l'utilisateur

### Application au jeu de mémoire

Le jeu de mémoire utilise tous ces concepts :

- **Fonctions** : `melangerCartes()`, `retournerCarte()`, `verifierPaire()`
- **Tableaux** : `cartes` (NodeList)
- **Objets** : Les éléments DOD avec leurs propriétés `dataset`, `classList`, `style`
- **DOM** : `querySelector()`, `classList.add()`, `textContent`, `style.order`
- **Événements** : `addEventListener("click", ...)` sur les cartes

### Prochaines étapes

Pour maîtriser JavaScript, pratiquez :
1. Écrivez des fonctions pour différentes tâches
2. Manipulez des tableaux et objets
3. Créez des projets interactifs avec le DOM
4. Gérez les événements pour réagir aux actions utilisateur

---

## Crédits

Ce cours couvre les fondamentaux de JavaScript essentiels pour le développement web interactif. Les exemples et exercices sont inspirés par le projet du jeu de mémoire avec images.