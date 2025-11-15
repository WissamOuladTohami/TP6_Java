# Exercice 1 – Système de dessin de formes

## 1. Objectif pédagogique

Apprendre à exploiter le **polymorphisme** en Java.

Créer une super-classe `Forme` et plusieurs sous-classes (`Cercle`, `Rectangle`, `Triangle`) qui redéfinissent la méthode `dessiner()`.

Stocker ces objets hétérogènes dans un tableau unique et invoquer `dessiner()` uniformément sur chacun pour démontrer la liaison dynamique (dynamic binding).

---

## 2. Fonctionnalités à implémenter

- Super-classe `Forme` avec un attribut `couleur` et une méthode `dessiner()` générique.
- Sous-classes `Cercle`, `Rectangle`, `Triangle` :
  - Chaque classe possède des dimensions propres.
  - Redéfinissent `dessiner()` pour afficher les détails spécifiques.
- Tableau `Forme[]` dans `Main` :
  - Stocke des objets hétérogènes.
  - Parcours du tableau pour appeler `dessiner()` sur chaque forme.
- Explication du polymorphisme :
  - La JVM invoque la méthode correspondant au type réel de l’objet.

---

## 3. Points clés

- **Polymorphisme** : les objets enfants sont manipulés via des variables de type parent (`Forme`).
- **Liaison dynamique** : l’appel de `dessiner()` exécute la version adaptée à la classe réellement instanciée.
- **Code générique** : la boucle `for (Forme f : formes)` fonctionne pour toutes les formes, y compris celles ajoutées ultérieurement.
- **Extensibilité** : ajout de nouvelles formes possible sans modifier le programme principal.

---

## 4. Résultat attendu

<img width="1115" height="301" alt="TP61" src="https://github.com/user-attachments/assets/61006881-d9c4-4e2e-b050-56e3044fcf10" />


---

# Exercice 2 – Gestion d’une bibliothèque multimédia

## 1. Objectif pédagogique

Mettre en œuvre le **polymorphisme** en Java à travers une hiérarchie de médias :

- Super-classe `Media` et sous-classes `Audio`, `Video`, `LiveStream`.
- Chaque sous-classe redéfinit `lire()` et `getDuree()`.
- Stocker les objets hétérogènes dans un tableau unique et invoquer uniformément les méthodes pour illustrer la **liaison dynamique**.

---

## 2. Fonctionnalités à implémenter

- **Media** : attribut `titre`, méthodes `lire()` (lecture générique) et `getDuree()` (0 par défaut).
- **Audio** : durée en secondes, redéfinit `lire()` et `getDuree()`.
- **Video** : durée + résolution, redéfinit `lire()` et `getDuree()`.
- **LiveStream** : flux en direct, redéfinit `lire()` et retourne `-1` pour `getDuree()`.
- **MediaLibrary** : tableau dynamique de `Media` avec méthodes :
  - `add(Media m)` : ajoute un média, double la taille si nécessaire.
  - `playAll()` : lit tous les médias.
  - `totalDuration()` : somme des durées (ignore `-1`).
- **Main** : créer plusieurs médias, les ajouter à la bibliothèque, jouer tous les médias et afficher la durée totale.

---

## 3. Points clés

- **Polymorphisme** : la bibliothèque manipule des objets de type `Media` sans connaître leur type concret.
- **Liaison dynamique** : `lire()` appelle la version correcte selon le type réel de l’objet.
- **Tableau dynamique** : capacité doublée automatiquement si plein.
- **Gestion de durée** : durées inconnues (`LiveStream`) ignorées dans le calcul total.

---

## 4. Résultat attendu

<img width="1107" height="308" alt="TP62" src="https://github.com/user-attachments/assets/865b1b5d-5756-493a-ae5d-cfa8fc863fee" />

---

# Exercice 3 – Personne, Développeur et Manager

## 1. Objectif pédagogique

- Utiliser **héritage** et **classes abstraites** pour représenter différents types de salariés.
- Exploiter le **polymorphisme** pour traiter une liste hétérogène d’objets via une méthode générique.
- Illustrer la notion de **prime** selon le type de personne (Développeur, Manager).

---

## 2. Fonctionnalités à implémenter

- **Classe abstraite `Personne`** :
  - Attributs : `nom`, `salaireBase`.
  - Méthodes :
    - `calculerSalaire()` (abstraite)
    - `affiche()` : affiche le rôle, le nom et le salaire calculé.

- **Sous-classes** :
  - `Developpeur` : salaire +10%
  - `Manager` : salaire +30%

- **Méthode générique** :
  - `Utils.listerPersonnes(List<? extends Personne>)` : affiche toutes les personnes dans une liste, quel que soit leur type concret.

- **Programme principal** :
  - Crée une liste `List<Personne>` avec des `Developpeur` et `Manager`.
  - Appelle la méthode générique pour afficher chaque personne et son salaire.

---

## 3. Points clés

- **Polymorphisme** : la liste contient des `Personne` mais Java invoque la bonne version de `calculerSalaire()` selon le type réel.
- **Classes abstraites** : `Personne` définit le contrat commun sans imposer de calcul précis.
- **Méthodes génériques** : la méthode `listerPersonnes` fonctionne avec toutes les sous-classes de `Personne`.
- **Extensibilité** : ajouter un nouveau type de salarié (ex. `Architecte`) n’affecte pas la méthode de listing.

---

## 4. Résultat attendu

<img width="1113" height="332" alt="TP63" src="https://github.com/user-attachments/assets/66df8e9b-3bb4-456b-9f62-b74cc2249d9e" />


