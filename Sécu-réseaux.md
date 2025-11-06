# Synthèse Complète - Cryptographie

## Table des matières

1. [Introduction et Concepts Fondamentaux](#1-introduction-et-concepts-fondamentaux)
2. [Cryptographie Symétrique](#2-cryptographie-symétrique)
3. [Cryptographie Asymétrique](#3-cryptographie-asymétrique)
4. [Fonctions de Hachage](#4-fonctions-de-hachage)
5. [Signature Électronique](#5-signature-électronique)
6. [Authentification](#6-authentification)
7. [Infrastructure à Clés Publiques (PKI)](#7-infrastructure-à-clés-publiques-pki)
8. [Protocoles SSL/TLS](#8-protocoles-ssltls)

---

## 1. Introduction et Concepts Fondamentaux

### 1.1 Principe d'échange sécurisé

Le principe de base de la cryptographie consiste à permettre à deux parties d'échanger un message via un canal non sécurisé.

**Processus standard :**
1. L'**émetteur** (Alice) crypte le texte clair à l'aide d'un algorithme de cryptage en utilisant sa clé Ka pour obtenir le **ciphertext** (message chiffré)
2. L'émetteur envoie le ciphertext au **destinataire** (Bob) via un canal de communication potentiellement non sûr
3. Le destinataire applique l'algorithme de déchiffrement en utilisant sa clé KB sur le ciphertext pour obtenir le message original

**Acteurs :**
- **Alice** : l'émetteur
- **Bob** : le destinataire
- **Trudy** : l'attaquant potentiel interceptant les messages

### 1.2 Objectifs de la cryptographie

La cryptographie permet de garantir cinq objectifs de sécurité essentiels :

1. **Confidentialité** : Transformer un message pour le rendre inexploitable par une tierce partie en cas d'interception
2. **Intégrité** : Garantir qu'un message n'a pas été modifié
3. **Authentification** : Vérifier l'identité de l'émetteur ou du destinataire
4. **Non-répudiation** : Empêcher l'émetteur de nier avoir envoyé le message
5. **Anti-rejeu** : Garder la trace des numéros de séquence des paquets pour éviter qu'un attaquant ne réutilise d'anciens messages

### 1.3 Sécurité d'un algorithme de chiffrement

Un chiffrement est dit **sûr** si :
- Le coût du craquage est plus élevé que le bénéfice qu'il procure
- Le temps requis par le craquage dépasse la durée de pertinence de l'information clé

**Principes importants :**
- Les algorithmes de cryptographie moderne sont **publics et disponibles à tous** (l'examen public garantit leur fiabilité)
- Créer son propre algorithme secret est une **mauvaise pratique** (security by obfuscation)
- L'approche par défaut du craquage est la **recherche exhaustive** (brute force)
- Statistiquement, seule la moitié des clés possibles doit être testée pour trouver la bonne clé

### 1.4 Types d'attaques possibles

| Type d'attaque | Description |
|----------------|-------------|
| **Ciphertext-only** | L'intrus ne connaît que le message chiffré. Il peut mettre en place des stratégies d'analyse statistique |
| **Known plaintext** | L'intrus parvient à connaître certaines correspondances clair-chiffré |
| **Chosen-plaintext** | L'intrus parvient à faire chiffrer un message déterminé (ex : "The quick brown fox jumps over the lazy dog") |

---

## 2. Cryptographie Symétrique

### 2.1 Définition

La **cryptographie symétrique** utilise la **même clé** pour chiffrer et déchiffrer les messages. Cette clé doit être partagée de manière sécurisée entre l'émetteur et le récepteur.

**Caractéristiques :**
- Secret partagé entre l'émetteur et le récepteur
- Basée sur des permutations et substitutions
- Rapide : 1000 fois plus rapide que le cryptage asymétrique
- À utiliser sur des messages longs
- **Problème majeur** : Comment échanger la clé de manière sécurisée ?

### 2.2 Algorithmes historiques

#### 2.2.1 Chiffrement de César

**Description :** Un des plus vieux algorithmes de chiffrement à clé symétrique, attribué à Jules Csar.

**Principe :** Substitution de chaque lettre par celle qui la suit k lettres plus loin dans l'alphabet.

**Exemple :** Pour k=3, `hello world` devient `khoor zruog`

**Traitement informatique :**
- Conversion lettre-chiffre : a=0, b=1, ..., z=25
- Fonction de chiffrement : C_k(x) = (x + k) mod 26
- Fonction de déchiffrement : C_k^(-1)(x) = (x - k) mod 26

**Faiblesses :**
- Taille de la clé très petite (26 possibilités, en pratique 25)
- Vulnérable aux attaques brute-force
- Sensible aux attaques texte clair connu
- Chiffrement **mono-alphabétique** facilement cassable

#### 2.2.2 Chiffrement par substitution

**Principe :** Substituer une lettre par une autre lettre de l'alphabet sans utiliser de décalage fixe.

**Exemple :** `hello world` → `dakki biwku` avec une table de substitution personnalisée

**Avantages :**
- Taille de la clé : 26! ≈ 4 × 10^26 possibilités
- Attaque brute-force très difficile (plus de 12 millions d'années)

**Faiblesses :**
- Vulnérable à l'**analyse fréquentielle** : une même lettre est toujours chiffrée de la même façon
- Une analyse statistique d'un nombre suffisamment grand de messages permet de retrouver la substitution appliquée

#### 2.2.3 Chiffrement de Vigenère

**Principe :** Codage **poly-alphabétique** utilisant plusieurs codes mono-alphabétiques selon un schéma défini.

**Exemple :** Pour un bloc de longueur k=4 et clé [2,1,3,7], le message `un algorithme de chiffrement` devient `wods ipup vipl fffo kgiy gnhu v`

**Caractéristiques :**
- Pour un bloc de longueur k, il y a 26^k choix possibles
- La clé doit avoir la même longueur que le bloc
- Plus résistant que les chiffrements mono-alphabétiques

**Faiblesse :** Une analyse statistique des regroupements permet de retrouver la substitution si la taille du bloc est petite par rapport au message.

#### 2.2.4 Machine Enigma

**Principe :** À partir d'une clé aléatoire de départ, un grand nombre de clés secondaires sont créées grâce à des rotors.

**Exemple simplifié :** Pour un décalage initial de 3 :
- 1er tour : décalage de 3 pour la 1ère lettre
- 2ème tour : décalage de 4 pour la 2ème lettre
- 4ème tour : décalage de 6 pour la 4ème lettre
- ...
- 24ème tour : décalage de 26 → passage au rotor suivant

**Résultat :** `un algorithme de chiffrement` → `xr frnwasetzs su tzbzanbkdnu`

### 2.3 Algorithmes modernes par blocs

#### 2.3.1 DES (Data Encryption Standard)

**Caractéristiques principales :**
- Publié en **1977**, obsolète depuis **2005**
- Blocs de **64 bits** (dont 8 bits de parité)
- Clé symétrique de **56 bits** (taille réelle, après retrait des bits de parité)
- Chiffrement par blocs

**Principe de fonctionnement :**

1. **Génération des clés :**
   - Permutation CP-1 : suppression des bits de parité (8,16,24,32,40,48,56,64) → clé de 56 bits
   - Découpage en 2 blocs de 28 bits (Partie Gauche / Partie Droite)
   - Rotation gauche et permutation CP-2 → clé K_i de 48 bits
   - 16 itérations permettent de générer 16 clés K1 à K16

2. **Chiffrement du message :**
   - Découpage en blocs de 64 bits
   - Permutation initiale PI
   - Scindement en 2 blocs de 32 bits (G1, D1)
   - **16 rondes** de transformations :
     - Dilatation à 48 bits
     - XOR avec la clé K_i
     - Fonction de substitution (tables S-box)
     - Permutation P
     - XOR avec G_i
   - Permutation finale PI^(-1)

**Points clés des transformations :**
- **XOR (OU exclusif)** : opération fondamentale en cryptographie
- **Fonction de substitution** : 8 tables S-box prédéfinies transformant 6 bits en 4 bits
- **Permutation** : réorganisation des bits selon une table fixe

**Sécurité :**
- Pas de faille connue dans l'algorithme lui-même
- Seule l'attaque exhaustive (brute-force) est possible
- **Affaiblissement de la sécurité** dû à la loi de Moore (augmentation de la puissance de calcul)

**Challenges DES historiques :**
- Challenge I (janvier 1997) : 96 jours
- Challenge II-1 (février 1998) : 41 jours
- Challenge II-2 (juillet 1998) : 56 heures
- Challenge III (janvier 1999) : 22,25 heures

#### 2.3.2 3DES (Triple DES)

**Motivation :** Amélioration de DES suite à sa taille de clé réduite et la possibilité d'attaques par brute-force.

**Caractéristiques :**
- Publié en **1998**, encore en utilisation
- Applique **3 fois DES** sur chaque bloc
- Clé de **56 bits** (déconseillé, équivalent à DES), **112 bits** ou **168 bits**
- Même avec une clé de 168 bits, la force effective de 3DES est de **112 bits**

**Avantages :**
- Algorithme bien connu
- Assez simple à implémenter

**Inconvénients :**
- Assez lent
- Attaque par "rencontre au milieu" possible (peu praticable en réalité)

**Note :** Le Double DES est proscrit en raison de sa vulnérabilité aux attaques par rencontre au milieu.

#### 2.3.3 IDEA (International Data Encryption Algorithm)

**Caractéristiques :**
- Publié en **1991**
- Mots de **64 bits** divisés en 16 blocs
- Clés de **128, 192 ou 256 bits**
- **8 itérations** de :
  - Substitution d'octets
  - Décalage de lignes
  - Mélange de colonnes
  - Addition de la clé et arrondi

**Avantages :**
- Plus rapide que DES
- Utilisé par PGP

**Inconvénient :**
- Moins utilisé que AES car le brevet a expiré tardivement (2011 en Europe, 2012 aux États-Unis)

#### 2.3.4 AES (Advanced Encryption Standard)

**Caractéristiques :**
- Publié en **1998**
- Basé sur le chiffrement **Rijndael** (Joan Daemen et Vincent Rijmen, KUL)
- Mots de **128 bits** chiffrés avec des clés de **128, 192 ou 256 bits**
- **10, 12 ou 14 itérations** (selon la taille de la clé) de :
  - Substitution d'octets
  - Décalage de lignes
  - Mélange de colonnes
  - Addition de la clé et arrondi

**Sécurité :**
- Résistance extrêmement élevée
- Premier succès significatif de cryptanalyse publié en août 2011 : réduction équivalente de 2 bits de clé (gain de facteur 4)
- Attaque brute-force requiert encore **8 × 10^37 étapes**
- Sur 10^12 machines testant 10^9 clés/seconde, il faudrait **plus de 2 × 10^9 années**

**Recommandation ENISA :**
| Fonction | Rétrocompatibilité | Idéal |
|----------|-------------------|-------|
| AES | X | X |
| Camellia | X | X |
| Three-key 3DES | X | - |
| Two-key-3DES | X | - |
| DES | - | - |

### 2.4 Modes de chiffrement par bloc

Lorsque la longueur du message est supérieure à la taille d'un bloc, plusieurs modes existent :

#### 2.4.1 ECB (Electronic Code Book)

**Principe :** Chaque bloc est chiffré **indépendamment** des autres.

**Avantages :**
- Permet un accès aléatoire aux données
- Parallélisable

**Inconvénients majeurs :**
- Deux blocs avec le même contenu seront chiffrés de la **même manière** → dictionnaire de codes
- Sensible aux **attaques par rptition** (réinjection de données interceptées)
- **Permutation de données possible**
- **Révélation de motifs** dans les messages fortement structurés (exemple célèbre : image du pingouin Tux)

**Exemple d'attaque :**
```
Message original : JOHN 105000
Message chiffré :  Q92DFPVXC910

Message modifié : JACK 500000
Message chiffré :  LDASFPC9IO10
```
Un attaquant peut permuter les blocs chiffrés même sans connaître la clé !

**⚠️ Mode déconseillé pour la plupart des applications**

#### 2.4.2 CBC (Cipher Block Chaining)

**Principe :** Une partie ou l'entièreté du résultat du chiffrement d'un bloc ou le **vecteur d'initialisation** (IV) est utilisée avec le texte en clair via une fonction XOR pour initialiser le chiffrement du bloc suivant.

**Caractéristiques :**
- Le vecteur d'initialisation (IV) est généré aléatoirement
- L'IV est transmis en clair (son intégrité doit être garantie)
- L'IV permet de rendre chaque message unique
- **Non parallélisable** : le bloc ne peut être calculé qu'après lecture du texte clair

**Avantages :**
- Empêche la révélation de motifs
- Deux messages identiques chiffrés avec le même algorithme et la même clé produiront des ciphertexts différents (grâce à l'IV)

**Inconvénient :**
- Nécessite de traiter les blocs séquentiellement (pas de parallélisation)

#### 2.4.3 OFB (Output Feedback)

**Principe :** Chiffrement par **flot** - une partie ou l'entièreté du résultat du chiffrement d'un bloc ou le vecteur d'initialisation est **chiffré** pour initialiser le chiffrement du bloc suivant. Les clés de chiffrement successives sont donc basées uniquement sur le vecteur d'initialisation.

**Avantages :**
- Nutilise que la fonction de chiffrement (moins coûteux pour les algorithmes avec fonction de déchiffrement différente)

**Inconvénient :**
- Sensible aux **attaques texte clair connu** (connaissance de l'IV ou du texte clair d'un autre message)

#### 2.4.4 CFB (Cipher Feedback)

**Principe :** Une partie ou l'entièreté du résultat du chiffrement d'un bloc ou le vecteur d'initialisation est chiffré puis utilisé avec le texte en clair via XOR. Une clé de chiffrement est donc générée avant d'être appliquée au bloc original.

**Avantages :**
- N'utilise que la fonction de chiffrement

**Inconvénient :**
- Presque la même fragilité que OFB : le 1er bloc peut être reconstruit, mais pour les autres blocs, il faut déchiffrer bloc par bloc

#### 2.4.5 CTR (Counter)

**Principe :** Le chiffrement est initialisé sur base d'un **compteur** et d'un **nonce** (nombre arbitraire à usage unique) pour éviter les attaques de type "rejeu".

**Avantages majeurs :**
- **Pré-calculable** : les clés de chiffrement peuvent être générées à l'avance
- **Accès aléatoire** aux données
- **Parallélisable** : plusieurs blocs peuvent être traités simultanément
- N'utilise que la fonction de chiffrement
- **Anti-rejeu** via nonce

**⚠️ Mode de plus en plus utilisé**

#### 2.4.6 Comparaison visuelle

**Exemple célèbre avec l'image du pingouin Tux :**
- **Image originale** : Tux reconnaissable
- **Image chiffrée avec ECB** : Silhouette du pingouin toujours visible !
- **Image chiffrée avec CBC** : Bruit aléatoire complet, aucun motif visible

### 2.5 Chiffrement par flot

**Principe :** Il n'est pas nécessaire de connaître la longueur du message avant de chiffrer. Génération de séquences de nombres pseudo-alatoires suffisamment indépendants (flux de clés / keystream) combinés par XOR aux flux de données.

**Utilisations :**
- Données en temps réel et multimdia
- RC4 : SSL et WiFi 802.11
- E0 : Bluetooth
- A5/1, A5/2, A5/3 : GSM

**Recommandation ENISA :**
| Fonction | Rétrocompatibilité | Idéal |
|----------|-------------------|-------|
| Rabbit | X | X |
| Snow 3G | X | X |
| Trivium | X | - |
| Snow 2.0 | X | - |
| A5/1, A5/2, E0, RC4 | - | - |

**⚠️ La taille d'une clé symétrique ne devrait pas être inférieure à 128 bits.**

### 2.6 Exercices pratiques (OpenSSL)

**Labo 01 - Chiffrement DES sans sel :**
```bash
# Créer un fichier texte
echo "Message secret" > plaintext.txt

# Chiffrer avec DES sans sel
openssl enc -e -des -in plaintext.txt -out ciphertext_nosalt1.txt -nosalt

# Déchiffrer
openssl enc -d -des -in ciphertext_nosalt1.txt -out plaintext2.txt -nosalt

# Chiffrer à nouveau avec le même mot de passe
openssl enc -e -des -in plaintext.txt -out ciphertext_nosalt2.txt -nosalt

# Comparer (les deux fichiers seront identiques !)
diff ciphertext_nosalt1.txt ciphertext_nosalt2.txt
```

**Labo 02 - Importance du salage :**
```bash
# Chiffrer avec DES avec sel (par défaut)
openssl enc -e -des -in plaintext.txt -out ciphertext_salt1.txt

# Déchiffrer
openssl enc -d -des -in ciphertext_salt1.txt -out cleartext.txt

# Chiffrer à nouveau avec le même mot de passe
openssl enc -e -des -in plaintext.txt -out ciphertext_salt2.txt

# Comparer (les deux fichiers seront différents !)
diff ciphertext_salt1.txt ciphertext_salt2.txt

# Comparer salé vs non-salé
diff ciphertext_salt1.txt ciphertext_nosalt1.txt
```

**Pourquoi le salage ?** Le sel ajoute de l'aléatoire, rendant les attaques par dictionnaire et rainbow tables impossibles.

**Labo 03 - Visualisation du mode ECB :**
```bash
# Convertir une image en PPM
# (avec Gimp : Fichier → Exporter sous → .ppm)

# Isoler l'en-tête
head -n 4 image.ppm > header.txt

# Isoler le corps
tail -n +5 image.ppm > body.bin

# Chiffrer avec AES-128-ECB
openssl enc -aes-128-ecb -nosalt -pass pass:MotDePasse -in body.bin -out body.ecb.bin

# Rassembler
cat header.txt body.ecb.bin > image.ecb.ppm
```
Vous verrez que les motifs de l'image originale restent visibles !

---

## 3. Cryptographie Asymétrique

### 3.1 Principe de base

La **cryptographie asymétrique** utilise une **paire de clés** :
- Une **clé publique** (K⁺) : connue de tous
- Une **clé privée** (K⁻) : connue uniquement du propriétaire

**Propriété fondamentale :** Les données chiffrées par une clé publique peuvent uniquement être déchiffrées avec la clé privée correspondante, et vice versa. Les clés sont reliées mathématiquement, mais une clé privée ne peut être dérivée d'une clé publique.

### 3.2 Utilisations principales

#### 3.2.1 Confidentialité

**Processus :**
1. Alice obtient la **clé publique** de Bob (K⁺_Bob)
2. Alice chiffre le message avec K⁺_Bob
3. Alice envoie le ciphertext à Bob
4. Bob déchiffre avec sa **clé privée** (K⁻_Bob)

**Avantage :** Seul Bob peut déchiffrer le message, même si la clé publique est connue de tous.

#### 3.2.2 Intégrité, Authentification et Non-répudiation

**Processus :**
1. Alice chiffre le message avec sa **clé privée** (K⁻_Alice)
2. Alice envoie le ciphertext à Bob
3. Bob obtient la **clé publique** d'Alice (K⁺_Alice)
4. Bob déchiffre avec K⁺_Alice

**Avantages :**
- **Authentification** : Seule Alice possède K⁻_Alice, donc le message vient bien d'elle
- **Intégrité** : Si le message a été modifié, le déchiffrement échouera
- **Non-répudiation** : Alice ne peut nier avoir envoyé le message

**Inconvénient :** Utilisation importante de ressources (lent).

#### 3.2.3 Confidentialité + Authentification combinées

**Solution :** Combiner les deux approches :
1. Alice chiffre le message avec K⁻_Alice (signature)
2. Alice chiffre le résultat avec K⁺_Bob (confidentialité)
3. Bob déchiffre avec K⁻_Bob
4. Bob déchiffre avec K⁺_Alice

**Résultat :** Confidentialité + Intégrité + Authentification + Non-répudiation

### 3.3 Problème de l'authentification des clés publiques

**Attaque "Man-in-the-Middle" (MITM) :**
- Trudy intercepte la communication
- Trudy envoie sa propre clé publique (K⁺_Trudy) en se faisant passer pour Alice
- Bob chiffre avec K⁺_Trudy en croyant chiffrer avec K⁺_Alice
- Trudy peut déchiffrer, lire et re-chiffrer les messages

**Solution :** Il faut un mécanisme pour obtenir de manière sûre une clé publique :
- Via un autre canal
- Via une **tierce partie de confiance** (Trusted Third Party) → **Autorité de Certification (CA)**

### 3.4 Algorithme RSA

**Historique :** Rivest, Shamir, Adleman - Un des algorithmes asymétriques les plus utilisés.

**Principe mathématique :** Basé sur l'arithmétique modulaire (modulo-n) et la difficulté de factoriser de grands nombres premiers.

#### 3.4.1 Création d'une paire de clés

**Étapes :**
1. Choisir 2 grands nombres premiers **p** et **q** (codés sur 1024 bits minimum, idéalement 2048 bits)
2. Calculer le **module de chiffrement** : n = p × q
3. Calculer l'**Indicatrice d'Euler** : Phi(n) = (p-1) × (q-1)
4. Choisir l'**exposant de chiffrement** e tel que :
   - 1 < e < Phi(n)
   - pgcd(e, Phi(n)) = 1 (e et Phi sont premiers relatifs)
5. Calculer l'**exposant de déchiffrement** d tel que : e × d mod Phi(n) = 1

**Résultat :**
- **Clé publique** K⁺ = (n, e)
- **Clé privée** K⁻ = (n, d)

**Exemple simplifié :**
```
p = 5, q = 7
n = 35
Phi(n) = 4 × 6 = 24
e = 5 (car pgcd(5, 24) = 1)
d = 29 (car 5 × 29 mod 24 = 1)
K⁺ = (35, 5)
K⁻ = (35, 29)
```

#### 3.4.2 Chiffrement et déchiffrement

**Chiffrement :**
```
c = m^e mod n
```
(c = ciphertext, m = message, e = exposant public, n = module)

**Déchiffrement :**
```
m = c^d mod n
```
(d = exposant privé)

**Vérification mathématique :**
```
c^d mod n = (m^e)^d mod n = m^(e×d) mod n = m^1 mod n = m
```

#### 3.4.3 Sécurité de RSA

**Fondement de la sécurité :** La difficulté de factoriser n pour retrouver p et q.

**Propriété importante :** K⁺(K⁻(m)) = K⁻(K⁺(m)) = m

**Caractéristiques :**
- RSA génère des nombres très grands même avec un n relativement petit
- L'exponentiation est une opération **très coûteuse** en temps de calcul
- Cryptage asymétrique environ **1000 fois plus lent** que le symétrique

**Problèmes potentiels :**
- Bugs d'implémentation
- Pas de ou mauvais remplissage (padding)
- Observation de la consommation électrique du processeur
- Opérations non constantes en temps

**Tailles de clés équivalentes :**
| Clé symétrique (bits) | Clé RSA/DH (bits) |
|-----------------------|-------------------|
| 72 | 1024 |
| 85 | 1536 |
| 95 | 2048 |
| 111 | 3072 |
| 128 | 4440 |
| 192 | 12548 |
| 256 | 26269 |

### 3.5 Algorithme ECC (Elliptic Curve Cryptography)

**Principe :** Basé sur les courbes elliptiques : y² = x³ + ax + b

**Avantages :**
- **Plus rapide** que RSA
- **Clé plus petite** pour un chiffrement similaire (256 bits ECC ≈ 3072 bits RSA)
- Pas besoin de Diffie-Hellman

**Utilisation :** De plus en plus répandu, notamment dans les systèmes embarqués et mobiles.

### 3.6 Diffie-Hellman (DH)

**Objectif :** Méthode permettant à deux systèmes de se mettre d'accord sur un nombre (clé symtrique) qu'ils peuvent utiliser pour chiffrer leur conversation, sans qu'un observateur puisse découvrir ce nombre, même en ayant écouté tous leurs échanges.

**Processus :**
1. Alice et Bob fixent un nombre premier **p** et un générateur **g** (transmis en clair, même si intercepté)
2. Alice choisit un nombre alatoire **A** (secret) et calcule : α = g^A mod p
3. Bob choisit un nombre aléatoire **B** (secret) et calcule : β = g^B mod p
4. Alice et Bob échangent α et β (en clair)
5. Alice calcule : K_s = β^A mod p = (g^B)^A mod p = g^(A×B) mod p
6. Bob calcule : K_s = α^B mod p = (g^A)^B mod p = g^(A×B) mod p

**Résultat :** Alice et Bob partagent maintenant la même clé K_s, sans jamais l'avoir transmise !

**Exemple simplifié :**
```
p = 11, g = 7
Alice : A = 6 → α = 7^6 mod 11 = 4
Bob : B = 9 → β = 7^9 mod 11 = 8
Alice : K_s = 8^6 mod 11 = 3
Bob : K_s = 4^9 mod 11 = 3
```

**Sécurité :** Un attaquant connaît p, g, α et β, mais ne peut pas calculer K_s sans connaître A ou B (problème du logarithme discret).

### 3.7 Exercices pratiques (OpenSSL)

**Labo 04 - Génération de clés RSA :**
```bash
# Générer une clé privée RSA de 1024 bits, chiffrée avec 3DES
openssl genrsa -des3 -out MyPrivKey.pem -rand plaintext.txt 1024

# Visualiser la clé privée
openssl rsa -in MyPrivKey.pem -text

# Générer la clé publique correspondante
openssl rsa -in MyPrivKey.pem -pubout -out MyPubKey.pem

# Visualiser la clé publique
openssl rsa -pubin -in MyPubKey.pem -text
```

**Labo 04 (suite) - Chiffrement/Déchiffrement RSA :**
```bash
# Chiffrer un fichier avec la clé publique
openssl rsautl -encrypt -in plaintext.txt -pubin -inkey MyPubKey.pem -out ciphertext_rsa.txt

# ⚠️ Attention : le fichier ne doit pas dépasser 116 octets pour une clé de 1024 bits

# Déchiffrer avec la clé privée
openssl rsautl -decrypt -in ciphertext_rsa.txt -inkey MyPrivKey.pem -out plaintext_rsa.txt
```

### 3.8 Clé de session (RSA + Symétrique)

**Problème :** La cryptographie asymétrique est lente. Comment combiner rapidité et sécurité ?

**Solution :** Utiliser RSA pour échanger une **clé de session symétrique** :

1. Alice génère une clé symétrique K_s (aléatoire)
2. Alice chiffre K_s avec la clé publique de Bob : c = K⁺_Bob(K_s)
3. Alice envoie c à Bob
4. Bob déchiffre avec sa clé privée : K_s = K⁻_Bob(c)
5. Alice et Bob utilisent maintenant K_s pour chiffrer les données (rapidement, avec AES par exemple)

**Avantages :**
- Sécurité de l'échange de clé (RSA)
- Rapidité du chiffrement des données (AES)
- K_s est unique pour chaque session

### 3.9 Comparaison Symétrique vs Asymétrique

| Critère | Symétrique | Asymétrique |
|---------|-----------|-------------|
| **Secret** | Partagé entre émetteur et récepteur | Seule la clé privée est secrète |
| **Échange de clé** | Problème majeur | Plus de problème |
| **Sécurité avec petite clé** | Oui (128 bits suffisent) | Non (minimum 2048 bits) |
| **Vitesse** | Rapide (1000x plus rapide) | Lent |
| **Base mathématique** | Permutations, substitutions | Fonctions mathématiques complexes |
| **Usage idéal** | Messages longs | Messages courts, échange de clés |
| **Exemples** | AES, 3DES, DES | RSA, ECC, DSA |

---

## 4. Fonctions de Hachage

### 4.1 Définition et principe

Une **fonction de hachage** est une fonction qui transforme un message de taille variable en une empreinte (hash) de taille fixe.

**Caractéristiques générales :**
- Correspondance **multivoque** : plusieurs messages peuvent théoriquement avoir le même hash (collisions possibles)
- Résultat de **taille fixe** (ex : 128 bits, 256 bits, 512 bits)
- Rapide à calculer

**Exemples simples :** Sommes de contrôle (checksum), CRC16, CRC32

### 4.2 Fonction de hachage cryptographique idéale

Pour être utilisable en cryptographie, une fonction de hachage doit satisfaire **5 propriétés** :

1. **Facilité de calcul** : Le hash h(m) d'un message m quelconque est facile à calculer
2. **Résistance à la modification** : Il est impossible de modifier un message sans modifier son hash
3. **Résistance à la première préimage** : Il est impossible de générer un message m à partir d'un hash donné h
4. **Résistance à la seconde préimage** : Il est impossible de trouver deux messages différents donnant un même hash à partir d'un message donné
5. **Résistance aux collisions** : Il est impossible de trouver deux messages différents ayant le même hash (fonction **injective**)

**Paradoxe des anniversaires :** Dans un groupe de 23 personnes, la probabilité que 2 personnes aient la même date d'anniversaire est de 50%. Pour une clé de longueur L, il est probable de trouver une collision après avoir haché 2^(L/2) messages différents.

### 4.3 Algorithmes principaux

#### 4.3.1 MD5 (Message Digest 5)

**Caractéristiques :**
- Publié en **1992**
- Taille du hash : **128 bits**
- Utilisé pour vérifier l'intégrité de fichiers (ISO, téléchargements)

**Sécurité :**
- ⚠️ **Compromis** : Différentes attaques permettent de générer des collisions
- Collisions publiques disponibles sur Internet
- **Ne plus utiliser** pour des applications de sécurité

**Exemple de collision MD5 :**
```bash
md5sum HelloWorld-colliding.exe
# 18fcc4334f44fed60718e7dacd82dddf

md5sum GoodbyeWorld-colliding.exe
# 18fcc4334f44fed60718e7dacd82dddf
```
Les deux fichiers sont différents mais ont le même hash MD5 !

#### 4.3.2 SHA-1 (Secure Hash Algorithm 1)

**Caractéristiques :**
- Publié en **1995**
- Taille du hash : **160 bits**

**Sécurité :**
- Attaques existantes permettant de générer des collisions avec 2^63 calculs
- ⚠️ **Déprécié** : Ne plus utiliser pour de nouvelles applications

#### 4.3.3 SHA-2

**Variantes :**
- SHA-224, SHA-256, SHA-384, SHA-512

**Caractéristiques :**
- Actuellement **sûr**
- SHA-256 très répandu (Bitcoin, certificats, etc.)

#### 4.3.4 SHA-3

**Caractéristiques :**
- Nouvelle génération, structure différente de SHA-2
- En cours de déploiement

#### 4.3.5 Autres algorithmes

- **Whirlpool** (512 bits)
- **RIPEMD-128** (128 bits) - déprécié
- **RIPEMD-160** (160 bits)

**Recommandation ENISA :**
| Fonction | Longueur | Rétrocompatibilité | Idéal |
|----------|----------|-------------------|-------|
| SHA-2 | 224-512 | X | X |
| SHA-3 | Variable | X | X |
| Whirlpool | 512 | X | X |
| RIPEMD-160 | 160 | X | - |
| SHA-1 | 160 | X | - |
| MD5 | 128 | - | - |

### 4.4 Utilisation pratique

**Commandes Linux/Unix :**
```bash
# Créer un fichier test
echo "Hello World" > file.txt

# MD5
md5 file.txt
# ou
md5sum file.txt

# SHA-1
shasum file.txt

# SHA-256
shasum -a 256 file.txt

# SHA-512
shasum -a 512 file.txt
```

**Cas d'usage courants :**
- Vérification d'intégrité de téléchargements (ISO, logiciels)
- Stockage sécurisé de mots de passe (avec salage !)
- Signatures électroniques (voir section suivante)
- Blockchain et cryptomonnaies
- Systèmes de détection d'intrusion

---

## 5. Signature Électronique

### 5.1 Objectifs

La **signature manuscrite** atteste de l'accord du signataire avec le contenu du document. La **signature électronique** est le moyen cryptographique permettant d'obtenir la même assurance.

**Objectifs de la signature électronique :**
1. **Vrifiable** : Il y a bien une signature sur le document, celle du signataire
2. **Non falsifiable** : Seul le signataire pouvait produire la signature du document
3. **Non répudiable** : Le signataire ne peut nier être celui qui a signé

### 5.2 Principe de fonctionnement

**Problème :** La cryptographie à clé publique est coûteuse en ressources. Chiffrer un document entier avec RSA serait trop lent.

**Solution :** Chiffrer un message plus petit (hash/empreinte/condensé ou message digest) annexé au message original. L'empreinte chiffrée est appelée **signature**.

**Processus de signature (par Alice) :**
1. Alice calcule le **hash** h(m) du message m avec une fonction de hachage (SHA-256)
2. Alice chiffre h(m) avec sa **clé privée** K⁻_Alice : signature = K⁻_Alice(h(m))
3. Alice envoie le **message original** m + la **signature** à Bob

**Processus de vérification (par Bob) :**
1. Bob reçoit le message m et la signature
2. Bob calcule le hash h(m) du message reçu
3. Bob déchiffre la signature avec la **clé publique** d'Alice K⁺_Alice : h' = K⁺_Alice(signature)
4. Bob compare h(m) et h'
   - Si h(m) = h' → **Signature valide** (intégrité + authentification + non-répudiation)
   - Si h(m) ≠ h' → **Signature invalide** (message modifié ou fausse signature)

**Schéma :**
```
Message → Fonction de hachage → Empreinte → Chiffrement avec K⁻ → Signature
                                            
Message + Signature → [Transmission] → Réception

Message reçu → Fonction de hachage → Empreinte calculée
                                            ↓
Signature → Déchiffrement avec K⁺ → Empreinte de la signature
                                            ↓
                                        Comparaison
                                            ↓
                                    Validation (OK/NOK)
```

### 5.3 Codes d'authentification de message (MAC)

**Définition :** Les **MAC (Message Authentication Code)** sont des primitives cryptographiques construites à partir de fonctions de hachage permettant d'assurer l'intégrité et l'authenticité.

**Fonctions MAC les plus utilisées :**
- **HMAC** : Reposant sur SHA-1 ou SHA-256
- **CBC-MAC** : Reposant sur DES, 3DES ou AES

**Différence avec les fonctions de hachage simples :** Un MAC utilise une **clé secrète** en plus du message, ce qui empêche un attaquant de recalculer un MAC valide après avoir modifié le message.

### 5.4 Modes de combinaison chiffrement + MAC

#### 5.4.1 Encrypt-and-MAC

**Processus :**
1. Chiffrer le message : c = Encrypt(K_enc, m)
2. Calculer le MAC du message clair : mac = MAC(K_mac, m)
3. Envoyer c + mac

**Problèmes :**
- Accès direct au MAC (information sur le message clair)
- Ancienne version de RDP : possible de repérer les frappes clavier répétées
- Possibilité d'attaque à chiffré choisi (ex : oracle padding)
- **CBC en mode standard** utilise ce mécanisme

#### 5.4.2 MAC-then-Encrypt

**Processus :**
1. Calculer le MAC : mac = MAC(K_mac, m)
2. Chiffrer message + MAC : c = Encrypt(K_enc, m || mac)
3. Envoyer c

**Problèmes :**
- Le chiffré ne sera vérifié qu'**après déchiffrement**
- Les messages d'erreur résultants peuvent être interceptés
- Le temps de réponse fournit des indications
- **Mécanisme unique pour TLS jusqu'à la version 1.2**

**Attaques historiques :**
- **BEAST** (2011) sur SSL/TLS v1.0 : utilisation de CBC avec IV prévisible
- **Lucky13** (2013) sur TLS : exploitation du temps de réponse et du padding
- **POODLE** (2014) sur SSLv3 : oracle de padding (seul le dernier octet vérifié)

#### 5.4.3 Encrypt-then-MAC ✅

**Processus :**
1. Chiffrer le message : c = Encrypt(K_enc, m)
2. Calculer le MAC du chiffré : mac = MAC(K_mac, c)
3. Envoyer c + mac

**Avantages :**
- **Pas d'oracle padding possible** : le destinataire vérifie d'abord l'intégrité
- Le MAC couvre le chiffré, donc toute modification est détectée avant déchiffrement
- **IPSec en mode ESP** utilise ce mécanisme

**⚠️ Recommandation :** Encrypt-then-MAC est le mode le plus sûr. Utiliser des modes combinés modernes comme **GCM** (Galois/Counter Mode).

### 5.5 Recommandations de sécurité

- Désactiver **SSLv2, SSLv3, TLS 1.0 et TLS 1.1**
- Utiliser **TLS 1.2** minimum, idéalement **TLS 1.3**
- Utiliser des **modes combinés** comme GCM au lieu de CBC
- Les protocoles ne proposant que du chiffrement (ex : RC4) n'apportent **aucune garantie d'intégrité**

---

## 6. Authentification

### 6.1 Problématiques du mot de passe classique

Le mot de passe classique pose plusieurs problèmes :
1. **Divulgation** involontaire ou délibérée (social engineering, phishing)
2. **Probabilité d'erreur** de saisie (plus il est long/complexe, plus il y a de risque d'erreur)
3. **Difficulté de mémorisation** (tentation de choisir un mot de passe faible ou de le noter)

**Solution :** Utilisation de **passphrase** plutôt que de mot de passe.

**Exemple de passphrase :** `Au clair de la lune, mon ami Pierrot.`

**Avantages :**
- Plus aléatoire (entropie élevée)
- Plus simple à retenir
- Plus longue (donc plus difficile à casser)

**Bonne pratique :** Évaluer la robustesse du mot de passe dès son initialisation.

### 6.2 Protocoles d'authentification (évolution)

#### 6.2.1 Authentication Protocol 1.0

**Principe :** Alice envoie simplement "Je suis Alice" à Bob.

**Problème :** Rien ne prouve que l'expéditeur est bien Alice. Trudy peut usurper l'identité.

#### 6.2.2 Authentication Protocol 2.0

**Principe :** Bob vérifie l'**adresse IP source** du message d'Alice.

**Problème :** Trudy peut usurper l'adresse IP d'Alice (**IP spoofing**).

**Solution partielle :** Ingress filtering (bonne pratique réseau).

#### 6.2.3 Authentication Protocol 3.0

**Principe :** Alice s'identifie avec une combinaison **login + mot de passe**.

**Problème :** Le trafic peut être intercepté (**sniffing**). Certains protocoles (POP3, HTTP, ...) laissent circuler les mots de passe en **clair** !

#### 6.2.4 Authentication Protocol 4.0 (Symétrique)

**Principe :** Utilisation d'un **nonce** (nombre pseudo-aléatoire utilisé une seule fois par session) pour éviter les **replay attacks**.

**Processus :**
1. Alice envoie "Je suis Alice" à Bob
2. Bob répond avec un nonce **R** (challenge)
3. Alice renvoie ce nonce chiffré avec la clé symétrique partagée : K_AB(R)
4. Bob déchiffre K_AB(R) avec K_AB et vérifie qu'il obtient bien R

**Avantage :** Même si Trudy intercepte K_AB(R), elle ne peut pas le réutiliser (le nonce change à chaque session).

#### 6.2.5 Authentication Protocol 4.0 (Asymétrique)

**Principe :** Même principe avec nonce, mais utilisation de cryptographie asymétrique.

**Processus :**
1. Alice envoie "Je suis Alice" à Bob
2. Bob répond avec un nonce **R**
3. Alice renvoie R chiffré avec sa **clé privée** : K⁻_Alice(R)
4. Alice envoie sa **clé publique** K⁺_Alice
5. Bob déchiffre K⁻_Alice(R) avec K⁺_Alice et vérifie qu'il obtient bien R

**Avantage :** Pas besoin de clé prépartagée.

**Problème :** Comment Bob peut-il être sûr que K⁺_Alice appartient vraiment à Alice ? → **Attaque Man-in-the-Middle**

### 6.3 Attaque Man-in-the-Middle (MITM)

**Scénario :**
1. Alice veut communiquer avec Bob
2. Alice envoie "Je suis Alice"
3. Trudy intercepte et envoie "Je suis Alice" à Bob (en se faisant passer pour Alice)
4. Bob répond avec un nonce R
5. Trudy intercepte R, le chiffre avec K⁻_Trudy, et envoie K⁺_Trudy à Bob
6. Bob croit communiquer avec Alice, mais communique en réalité avec Trudy
7. Trudy peut déchiffrer tous les messages, les lire, puis les re-chiffrer pour Bob

**Conséquence :** Alice et Bob découvriront l'imposture a posteriori seulement.

**Solution :** Il faut mettre en place un mécanisme permettant d'obtenir de manière sûre une clé publique :
- Via un **autre canal** (par exemple, rencontre physique)
- Via une **tierce partie de confiance** (Trusted Third Party) → **Autorité de Certification (CA)**

### 6.4 Distribution des clés

**Deux approches selon le type de cryptographie :**

| Cryptographie | Problème | Solution |
|---------------|----------|----------|
| **Symétrique** | Comment partager une clé secrète ? | **Key Distribution Center (KDC)** |
| **Asymétrique** | Comment obtenir de manière sûre une clé publique ? | **Certification Authority (CA)** |

#### 6.4.1 Key Distribution Center (KDC)

**Principe :** Le KDC est un **tiers de confiance** qui partage une clé secrète avec chaque participant.

**Caractéristiques :**
- Un participant ne connaît que sa clé secrète lui permettant de communiquer avec le KDC
- Le KDC permet aux parties de se procurer de manière sécurisée une **clé de session**

**Protocole de Needham-Schroeder :**
1. Alice demande au KDC une clé de session pour communiquer avec Bob
2. Le KDC génère une clé de session R1
3. Le KDC envoie à Alice : K_Alice-KDC{A, B, R1} + K_Bob-KDC{A, R1}
4. Alice déchiffre sa partie et obtient R1
5. Alice transfère K_Bob-KDC{A, R1} à Bob
6. Bob déchiffre avec K_Bob-KDC et obtient R1
7. Alice et Bob peuvent maintenant communiquer avec R1

**Exemple : Kerberos** (voir section 6.5)

### 6.5 Exemple d'implémentation : Kerberos

**Kerberos** est un protocole d'authentification réseau utilisant un KDC, largement utilisé dans les environnements Windows (Active Directory) et Unix/Linux.

**Version :** Kerberos v5 (Windows 2000+), basé sur RFC 1510 et 1964

**Composants :**
- **Client** : l'utilisateur qui souhaite s'authentifier
- **Serveur** : le service/ressource auquel le client veut accéder
- **KDC** (Key Distribution Center) : autorité de confiance
  - **AS** (Authentication Service) : service d'authentification
  - **TGS** (Ticket Granting Service) : service de délivrance de tickets

**Principe :** Comme le chien Cerbère avec ses trois têtes, Kerberos utilise trois composants pour fonctionner.

**Processus d'authentification simplifié :**

1. **Demande initiale** : Pierre (client) envoie une demande d'authentification au KDC
2. **TGT (Ticket Granting Ticket)** : Le KDC répond avec :
   - Un TGT chiffré avec la clé principale du KDC
   - Une copie de la clé de session, chiffrée avec la clé secrète de Pierre
3. **Demande de ticket de service** : Pierre envoie le TGT au KDC pour demander l'accès au serveur S1-FILE-01
4. **Ticket de service** : Le KDC répond avec :
   - Un ticket de service chiffré avec la clé secrète du serveur
   - Une copie de la clé d'échange, chiffrée avec la clé de session de Pierre
5. **Accès au serveur** : Pierre présente le ticket de service au serveur S1-FILE-01
6. **Authentification mutuelle** : Le serveur valide le ticket et répond à Pierre
7. **Communication sécurisée** : Pierre et le serveur communiquent avec la clé d'échange

**Localisation du KDC :**
- Les clients localisent le serveur KDC via **DNS** (enregistrements SRV de type `_kerberos._udp.domaine.local`)
- Communications sur **UDP port 88** (ou TCP port 88 si messages > 2000 octets)

**Compte spécial :** Le KDC utilise un compte spécial nommé **krbtgt** (généré à la création du domaine), qui ne peut être ni supprimé, ni renommé, ni activé manuellement.

### 6.6 Authentification Linux

#### 6.6.1 Stockage des informations utilisateurs

**Fichier `/etc/passwd` :** Accessible en lecture par tous les utilisateurs (historiquement, contenait les mots de passe)

**Format :**
```
nom_utilisateur:x:UID:GID:commentaire:home_directory:shell
```

**Exemple :**
```
root:x:0:0:root:/root:/bin/bash
laurent:x:1000:1000:Laurent Schalkwijk,,,:/home/laurent:/bin/bash
```

**Fichier `/etc/shadow` :** Accessible uniquement avec des droits spéciaux (contient les empreintes des mots de passe)

**Format :**
```
nom:empreinte:dernière_modif:min_days:max_days:warn_days:inactive_days:expire:
```

**Exemple :**
```
root:$6$Db.jGNb0ftAc$fdxtOEwYkl0cGuL0pE2jxFI9O44tu....:17433:0:99999:7:::
```

#### 6.6.2 Algorithmes de hachage sous Linux

**Format de l'empreinte dans `/etc/shadow` :**
```
$id$sel$empreinte
```

**Identifiants d'algorithmes :**
| ID | Algorithme | Longueur empreinte |
|----|------------|-------------------|
| 1 | MD5 | 128 bits (22 chars en base64) |
| 2a | Eksblowfish | Variable |
| 5 | SHA-256 | 256 bits |
| 6 | SHA-512 | 512 bits (recommandé) |

**Variante DES (obsolète) :**
- Génération d'une empreinte en chiffrant 25 fois
- Sel de 12 bits
- Mot de passe limité à 8 caractères
- Chane de base de 64 bits valant zéro

**Variante MD5 :**
- Génération par hachage 5000 fois
- Sel de 48 bits
- Mot de passe limité à 22 caractères (limite de la fonction de hachage)

**Variante SHA-512 (recommandée) :**
- Génération par hachage multiple (configurable)
- Sel de taille variable
- Pas de limite de longueur de mot de passe

**Configuration :** `/etc/pam.d/common-password`
```
password [success=1 default=ignore] pam_unix.so obscure sha512
```

#### 6.6.3 Commandes pratiques

**Générer une empreinte DES (obsolète) :**
```bash
openssl passwd -crypt -salt RM MonMotdePasse
# Résultat : RMLDsGtVQuZGA
```

**Générer une empreinte MD5 :**
```bash
openssl passwd -1 -salt Ls MonMotdePasse
# Résultat : $1$Ls$3CGNrhswj2yswV3QA8Dit0
```

**Générer une empreinte avec mkpasswd :**
```bash
# Afficher les méthodes disponibles
mkpasswd -m help

# Générer avec SHA-512
mkpasswd -m sha-512
```

### 6.7 Authentification Windows

#### 6.7.1 Processus de logon

**Composants principaux :**
- **Winlogon.exe** : Gère la partie interactive du logon
- **LSA (Local Security Authority)** : Fournit un mécanisme d'authentification unique (SSO)
- **SSP (Security Support Provider)** : Modules d'authentification
  - Kerberos (kerberos.dll)
  - NTLM (msv1_0.dll)
  - Digest (wdigest.dll)
  - TLS/SSL (schannel.dll)
- **SAM (Security Accounts Manager)** : Gère les comptes locaux
- **Netlogon** : Communication avec les contrôleurs de domaine

#### 6.7.2 SAM (Security Accounts Manager)

**Localisation :** Base de données dans la base de registre Windows
```
HKEY_LOCAL_MACHINE\SAM
```

**Contenu :**
- Utilisateurs locaux et condensat de leur mot de passe
- Liste des groupes locaux

**Visibilité :** Uniquement accessible au compte SYSTEM

**Voir la SAM :**
```cmd
psexec.exe -i -s regedit.exe
```

**Extraction de la SAM :**
```cmd
reg.exe save hklm\sam sam.save
reg.exe save hklm\system system.save
```

**Déchiffrement :** Les empreintes sont chiffrées, mais les clés de déchiffrement sont également dans la base de registre. Des outils comme **Mimikatz** ou **Secretsdump.py** peuvent déchiffrer la SAM.

#### 6.7.3 Méthodes d'authentification Windows

**NTLM (NT Lan Manager) :**
- Comprend trois méthodes : LM, NTLMv1, NTLMv2
- Le niveau de cryptage diffère, mais le fonctionnement est identique

**Processus NTLM :**
1. **Demande** : `NTLMSSP_NEGOTIATE` - Demande d'authentification
2. **Challenge** : `NTLMSSP_CHALLENGE` - Serveur envoie un nonce de 64 bits
3. **Réponse** : `NTLMSSP_AUTH` - Client envoie :
   - Username
   - Domain
   - Condensat calculé : Hash(Hash(mot_de_passe), nonce)
4. **Validation** : Serveur calcule le même condensat et compare

**Inconvénients de NTLM :**
- Authentification **lente**
- Authentification **unidirectionnelle** (risque d'usurpation)
- Relations d'approbation unidirectionnelles et non transitives
- Propriétaire (pas d'interopérabilité)

**Variantes NTLM :**
- **LM** : Mot de passe en majuscules, limité à 14 caractères, stocké en 2 blocs de 7 caractères
- **LMv1** : Chiffrement 56 bits
- **LMv2** : Canal scurisé, chiffrement 128 bits

---

## 7. Infrastructure à Clés Publiques (PKI)

### 7.1 Concept de PKI

Une **PKI (Public Key Infrastructure)** est un ensemble de rôles, politiques et procédures nécessaires pour créer, gérer, distribuer, utiliser, stocker et révoquer des certificats numériques.

**Objectif principal :** Permettre la distribution sécurisée de clés publiques en garantissant leur authenticité.

### 7.2 Autorité de Certification (CA)

Une **Autorité de Certification (CA)** est un tiers de confiance qui émet des certificats numériques.

**Processus de création d'un certificat :**

1. **Génération de clés** : Bob génère une paire de clés (K⁺_Bob, K⁻_Bob)
2. **CSR (Certificate Signing Request)** : Bob envoie une demande de signature de certificat à la CA contenant :
   - Sa clé publique K⁺_Bob
   - Des informations sur son identité (nom, organisation, adresse, email, etc.)
3. **Vérification** : Une **Autorité d'Enregistrement (RA)** vérifie l'identité du demandeur
4. **Signature** : Si tout est en ordre, la CA crée un certificat en signant le CSR avec sa propre clé privée K⁻_CA
5. **Émission** : La CA transmet le certificat à Bob

**Le certificat contient :**
- Clé publique de Bob (K⁺_Bob)
- Informations d'identité de Bob
- Signature de la CA : K⁻_CA(Hash(certificat))

### 7.3 Utilisation d'un certificat

**Quand Alice a besoin de la clé publique de Bob :**

1. Alice obtient le certificat de Bob
2. Alice utilise la clé publique de la CA (K⁺_CA) pour vérifier la signature du certificat
3. Alice calcule le hash du certificat et le compare avec Hash = K⁺_CA(signature)
4. Si les hash correspondent, Alice peut faire confiance à K⁺_Bob

**Avantages :**
- Garantie de l'authenticité de la clé publique
- Prévention des attaques Man-in-the-Middle

### 7.4 Structure d'un certificat X.509

**Informations principales :**

**Sujet (Subject) :**
- Organisation (O)
- Unité organisationnelle (OU)
- Nom commun (CN) - généralement le nom de domaine

**Émetteur (Issuer) :**
- Informations sur la CA qui a émis le certificat

**Validité :**
- Pas avant (notBefore) : date de début de validité
- Pas après (notAfter) : date d'expiration

**Clé publique :**
- Algorithme (RSA, ECC, ...)
- Taille de la clé (2048 bits, 4096 bits, ...)
- Exposant
- Module (pour RSA)

**Signature :**
- Algorithme de signature (SHA-256 with RSA Encryption, ...)
- Valeur de la signature

**Extensions :**
- Contraintes de base (Basic Constraints) : Est-ce une CA ?
- Utilisations de la clé (Key Usage) : Certificate Signing, CRL Signing, ...
- Identifiant de clé du sujet (Subject Key Identifier)
- Identifiant de clé de l'autorité (Authority Key Identifier)
- Points de distribution de CRL (CRL Distribution Points)

**Autres :**
- Numéro de série (unique pour chaque certificat émis par la CA)
- Version (généralement v3)
- Empreintes numériques (SHA-256, SHA-1 du certificat)

### 7.5 Chaîne de confiance

**Principe :** Pour faire confiance à un certificat, il faut faire confiance à la CA qui l'a émis. Mais comment faire confiance à cette CA ?

**Solution :** Hiérarchie de CA

**Exemple de chaîne :**
```
Root CA (auto-signée)
    ↓ signe
Intermediate CA
    ↓ signe
End-entity Certificate (certificat du serveur web)
```

**Root CA (Autorité racine) :**
- Certificat **auto-signé** (l'émetteur et le sujet sont identiques)
- Clé publique K⁺_CA
- Signature = K⁻_CA(Hash(certificat))
- Stockée dans les **magasins de certificats** des navigateurs et systèmes d'exploitation

**Exemple : GlobalSign Root CA-R2 :**
- Sujet : `OU=GlobalSign Root CA-R2, O=GlobalSign, CN=GlobalSign`
- Émetteur : `OU=GlobalSign Root CA-R2, O=GlobalSign, CN=GlobalSign` (auto-signé !)
- Validité : 15/12/2006 - 15/12/2021
- Algorithme : RSA 2048 bits
- Signature : SHA-1 with RSA Encryption

**Vérification de la chaîne :**
1. Le navigateur reçoit le certificat du serveur web
2. Le navigateur vérifie que le certificat est signé par une Intermediate CA
3. Le navigateur vérifie que l'Intermediate CA est signée par une Root CA
4. Le navigateur vérifie que la Root CA est présente dans son magasin de certificats de confiance
5. Si toute la chaîne est valide → Connexion sécurisée

### 7.6 Magasins de certificats

**Windows :**
```
certmgr.msc
```
Emplacement : `Autorités de certification racines de confiance`

**Exemple (octobre 2020) :** Le magasin contient **65 certificats** racines de confiance.

**Linux/Unix :**
```
/etc/ssl/certs/ca-certificates.crt
```

**Lister les certificats :**
```bash
awk -v cmd='openssl x509 -noout -subject' '
  /BEGIN/{close(cmd)};{print | cmd}
' /etc/ssl/certs/ca-certificates.crt | grep GlobalSign
```

### 7.7 Révocation de certificats

**Problème :** Que faire si une clé privée est compromise ou si un certificat doit être invalidé avant son expiration ?

**Solution : CRL (Certificate Revocation List)**

**CRL :**
- Liste publiée par la CA contenant les numéros de série des certificats révoqués
- Mise à jour régulièrement
- Les clients doivent télécharger et vérifier la CRL

**Point de distribution CRL :** Indiqué dans l'extension du certificat
```
CRL Distribution Point: http://crl.globalsign.net/root-r2.crl
```

**Alternative : OCSP (Online Certificate Status Protocol)**
- Protocole permettant de vérifier le statut d'un certificat en temps réel
- Plus efficace que le téléchargement de toute la CRL

### 7.8 Problèmes et limites de la PKI

**Défis :**
1. **Légèreté des vérifications** : Certaines CA effectuent des vérifications insuffisantes de l'identité
2. **CA contrôlées par des gouvernements** : Risque d'abus (ex : Chine)
3. **Compromission de clés privées** : Si K⁻_CA est volée, tous les certificats émis sont compromis
4. **Nombre élevé de CA** : Plus de 65 CA dans les navigateurs → surface d'attaque élevée
5. **Coût** : Les certificats payants peuvent être un frein

**Évolutions :**
- **Let's Encrypt** : CA gratuite et automatisée
- **Certificate Transparency** : Logs publics de tous les certificats émis
- **DANE (DNS-based Authentication of Named Entities)** : Alternative utilisant DNSSEC

### 7.9 Standards PKCS (Public Key Cryptography Standards)

Les **PKCS** sont des standards développés par RSA Security pour faciliter l'interopérabilité.

**Principaux standards :**

| Standard | Objectif |
|----------|----------|
| **PKCS#1** | RSA Encryption Standard - Format des clés RSA et signatures |
| **PKCS#3** | Diffie-Hellman Key Agreement Standard |
| **PKCS#5** | Password-Based Encryption (PBE) |
| **PKCS#7** | Cryptographic Message Syntax Standard - Format pour signatures et enveloppes numériques |
| **PKCS#8** | Private Key Information Syntax - Format pour clés privées |
| **PKCS#10** | Certificate Request Syntax Standard - Format pour CSR |
| **PKCS#11** | Cryptographic Token Interface Standard - API pour smart cards |
| **PKCS#12** | Personal Information Exchange Syntax Standard - Format pour stocker clés publiques et privées avec mot de passe symétrique |

**PKCS#12 (fichiers .p12 ou .pfx) :**
- Permet de stocker un certificat + sa clé privée dans un seul fichier
- Protégé par un mot de passe
- Utilisé pour transférer des certificats entre systèmes

---

## 8. Protocoles SSL/TLS

### 8.1 Introduction

**TLS (Transport Layer Security)** et son prédécesseur **SSL (Secure Sockets Layer)** sont des protocoles cryptographiques fonctionnant en mode client-serveur pour sécuriser les communications sur Internet.

**Objectifs de sécurité :**
1. **Authentification du serveur** (obligatoire)
2. **Confidentialité** des données échangées (session chiffrée)
3. **Intégrité** des données échangées
4. **Authentification du client** (optionnel, souvent assurée par la couche applicative)

### 8.2 Historique des versions

| Version | Année | Statut actuel |
|---------|-------|---------------|
| SSL 1.0 | 1994 | Théorique (jamais publié) |
| SSL 2.0 | 1995 | **Banni** depuis 2011 |
| SSL 3.0 | 1996 | **Banni** depuis 2015 (attaque POODLE) |
| TLS 1.0 | 1999 | **Déprécié** depuis 2020 |
| TLS 1.1 | 2006 | **Déprécié** depuis 2020 |
| TLS 1.2 | 2008 | **Standard actuel** |
| TLS 1.3 | 2018 | **Recommandé** |

**⚠️ Recommandation :** Désactiver SSL 2.0, SSL 3.0, TLS 1.0 et TLS 1.1. Utiliser TLS 1.2 minimum, idéalement TLS 1.3.

### 8.3 Adoption de HTTPS

**Évolution (2016-2018) :**
- Janvier 2016 : ~20% des sites redirigent vers HTTPS
- Juillet 2018 : ~60% des sites redirigent vers HTTPS

**État actuel (octobre 2020) :**
- **36,5%** des sites ont une sécurité adéquate
- Sur 138 155 sites scannés : 50 367 sites sécurisés (A+, A, A-)

**Distribution des notes SSL Labs :**
- A+ / A / A- : ~70% des sites sécurisés
- B : ~2%
- C : ~2%
- D / F : ~0,3% (sécurité inadéquate)

### 8.4 TLS 1.2 - Établissement de session

**Processus complet (handshake) :**

#### Étape 0 : Établissement TCP (3-way handshake)
```
Client → Serveur : SYN
Serveur → Client : SYN-ACK
Client → Serveur : ACK
```

#### Étape 1 : Client Hello
**Client envoie :**
- Version TLS supportée (TLS 1.2 = 0x0303)
- Nombre aléatoire (Random) de 32 octets
- Session ID (vide pour nouvelle session)
- Liste de **Cipher Suites** supportées (18 suites typiquement)
- Méthodes de compression
- Extensions (Server Name Indication, etc.)

**Exemple de Cipher Suites :**
- `TLS_AES_128_GCM_SHA256` (0x1301)
- `TLS_CHACHA20_POLY1305_SHA256` (0x1303)
- `TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256` (0xc02b)
- `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` (0xc02f)

**Décodage d'une Cipher Suite :**
```
TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
│   │     │       │       │   │
│   │     │       │       │   └─ Algorithme de hash : SHA-256
│   │     │       │       └───── Mode : GCM (Galois Counter Mode)
│   │     │       └───────────── Chiffrement : AES 128 bits
│   │     └───────────────────── Authentification : RSA
│   └─────────────────────────── Échange de clés : ECDHE (Elliptic Curve Diffie-Hellman Ephemeral)
└─────────────────────────────── Protocole : TLS
```

#### Étape 2 : Server Hello
**Serveur répond avec :**
- Version TLS choisie
- Nombre aléatoire (Random) de 32 octets
- Session ID (32 octets)
- **Cipher Suite choisie** (une seule parmi celles proposées)
- Méthode de compression choisie
- Extensions

**Exemple :** `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` (0xc02f)

#### Étape 2 (suite) : Certificate
**Serveur envoie :**
- Son **certificat X.509** (contenant sa clé publique)
- Éventuellement la chaîne de certificats (Intermediate CA)

**Contenu du certificat :**
- Version, numéro de série
- Algorithme de signature (ex : sha256WithRSAEncryption)
- Émetteur (Issuer) : ex "Let's Encrypt Authority X3"
- Validité (notBefore / notAfter)
- Sujet (Subject) : nom de domaine
- Clé publique du serveur
- Extensions (Subject Alternative Name, Key Usage, ...)
- Signature de la CA

**Taille typique :** 1577 octets pour le certificat serveur + 1174 octets pour le certificat intermédiaire

#### Étape 2 (fin) : Server Key Exchange + Server Hello Done
**Server Key Exchange :**
- Paramètres pour l'échange de clés (ECDHE)
- Clé publique éphémère du serveur
- Signature des paramètres

**Server Hello Done :**
- Indique que le serveur a terminé d'envoyer ses messages

#### Étape 3 : Client Key Exchange
**Client envoie :**
- **EC Diffie-Hellman Client Params** : clé publique éphémère du client (65 octets)

**À ce stade :**
- Client et serveur peuvent calculer le **Pre-Master Secret** (grâce à ECDHE)
- Client et serveur peuvent dériver la **Master Secret** et les **clés de session** à partir de :
  - Pre-Master Secret
  - Client Random (étape 1)
  - Server Random (étape 2)

#### Étape 3 (suite) : Change Cipher Spec
**Client envoie :**
- Message **Change Cipher Spec** : "À partir de maintenant, j'utilise le chiffrement négocié"

#### Étape 3 (fin) : Encrypted Handshake Message (Finished)
**Client envoie :**
- Premier message chiffré : **Finished**
- Hash de tous les messages handshake précédents, chiffré avec la clé de session
- Permet au serveur de vérifier que le handshake n'a pas été altéré

#### Étape 4 : Change Cipher Spec + Encrypted Handshake Message
**Serveur envoie :**
- **Change Cipher Spec** : "À partir de maintenant, j'utilise le chiffrement négocié"
- **Finished** (chiffré) : Hash de tous les messages handshake, chiffré avec la clé de session

#### Étape 5 : Application Data
**Communication chiffrée établie :**
- Client et serveur échangent maintenant des données chiffrées avec AES-128-GCM
- Chaque paquet contient :
  - Type : Application Data (23)
  - Version : TLS 1.2
  - Données chiffrées

### 8.5 TLS 1.3 - Améliorations

**Objectifs :**
- **Plus rapide** : handshake en 1 RTT (Round-Trip Time) au lieu de 2
- **Plus sûr** : suppression des algorithmes obsolètes

#### 8.5.1 Suppression des chiffrements obsolètes

**TLS 1.3 n'utilise plus :**
- SHA-1
- RC4
- DES, 3DES
- AES-CBC (remplacé par AES-GCM)
- MD5
- Arbitrary Diffie-Hellman groups
- EXPORT-strength ciphers (responsables de FREAK et Logjam)

#### 8.5.2 Processus d'établissement de session

**TLS 1.3 est 33% plus rapide que TLS 1.2** (handshake en 1 RTT au lieu de 2)

**Processus simplifié :**

#### Étape 0 : Établissement TCP
```
Client → Serveur : SYN
Serveur → Client : SYN-ACK
Client → Serveur : ACK
```

#### Étape 1 : Client Hello (+ Key Share)
**Client envoie :**
- Version TLS (annoncée comme TLS 1.2 pour compatibilité, mais extension `supported_versions` indique TLS 1.3)
- Nombre aléatoire
- Liste de Cipher Suites (uniquement celles de TLS 1.3)
- **Nouveau : Key Share** - Clé publique ECDHE déjà calculée (le client devine l'algorithme d'échange de clés)

**Cipher Suites TLS 1.3 :**
- `TLS_AES_128_GCM_SHA256` (0x1301)
- `TLS_CHACHA20_POLY1305_SHA256` (0x1303)
- `TLS_AES_256_GCM_SHA384` (0x1302)

#### Étape 2 : Server Hello + Change Cipher Spec + Application Data
**Serveur envoie :**
- **Server Hello** avec :
  - Nombre aléatoire
  - Cipher Suite choisie
  - **Key Share** : clé publique ECDHE du serveur
- **Change Cipher Spec** (pour compatibilité)
- **Application Data chiffrée** contenant :
  - Certificat du serveur
  - Certificate Verify
  - Finished

**À ce stade : le serveur a déjà tout envoyé et la communication est chiffrée !**

#### Étape 3 : Change Cipher Spec + Application Data
**Client envoie :**
- Change Cipher Spec
- Application Data chiffrée contenant :
  - Finished

**Communication établie : 1 RTT seulement !**

#### 8.5.3 Comparaison TLS 1.2 vs TLS 1.3

| Aspect | TLS 1.2 | TLS 1.3 |
|--------|---------|---------|
| **RTT handshake** | 2 RTT | 1 RTT |
| **Vitesse** | Référence | 33% plus rapide |
| **Cipher Suites** | ~300 (beaucoup d'obsolètes) | ~5 (modernes uniquement) |
| **Forward Secrecy** | Optionnel | Obligatoire (ECDHE) |
| **Certificat chiffré** | Non | Oui |
| **0-RTT resumption** | Non | Oui (avec précautions) |

### 8.6 Vérification d'un certificat

**Le navigateur vérifie :**

1. **Chaîne de confiance** :
   - Le certificat du serveur est signé par une Intermediate CA
   - L'Intermediate CA est signée par une Root CA
   - La Root CA est dans le magasin de certificats

2. **Validité temporelle** :
   - La date actuelle est entre `notBefore` et `notAfter`

3. **Révocation** :
   - Le certificat n'est pas dans la CRL
   - Ou vérification via OCSP

4. **Nom de domaine** :
   - Le `Common Name` ou `Subject Alternative Name` correspond au domaine visité

5. **Signature** :
   - La signature du certificat est valide (Hash(certificat) = K⁺_CA(signature))

6. **Extensions** :
   - Vérification des contraintes (Key Usage, Extended Key Usage)

**Si toutes les vérifications passent → Cadenas vert 🔒**

### 8.7 Sécurité pratique

#### 8.7.1 Informations visibles dans le navigateur

**Exemple : Google Chrome sur www.google.com**

**Identité du site web :**
- Site web : www.google.com
- Vérifié par : Google Trust Services
- Expire le : 12 janvier 2021

**Connexion chiffrée :**
- Clés : `TLS_AES_128_GCM_SHA256, 128 bits, TLS 1.3`

#### 8.7.2 Recommandations de configuration serveur

**Protocoles :**
- ❌ Désactiver : SSL 2.0, SSL 3.0, TLS 1.0, TLS 1.1
- ✅ Activer : TLS 1.2, TLS 1.3

**Cipher Suites (ordre de préférence) :**
1. TLS 1.3 : `TLS_AES_128_GCM_SHA256`, `TLS_CHACHA20_POLY1305_SHA256`
2. TLS 1.2 : `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`, `TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256`

**Forward Secrecy :**
- Utiliser des algorithmes d'échange de clés **éphémères** (ECDHE, DHE)
- Éviter les algorithmes statiques (RSA key exchange)

**Taille des clés :**
- RSA : minimum 2048 bits (idéalement 4096 bits)
- ECC : minimum 256 bits

**HSTS (HTTP Strict Transport Security) :**
```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```
Force le navigateur à toujours utiliser HTTPS.

### 8.8 Attaques historiques

**Principales attaques ayant conduit à la dépréciation de versions :**

| Attaque | Année | Cible | Cause | Conséquence |
|---------|-------|-------|-------|-------------|
| **BEAST** | 2011 | TLS 1.0 | IV prévisible en CBC | Fuite d'informations |
| **CRIME** | 2012 | TLS compression | Compression + CBC | Fuite de cookies |
| **Lucky13** | 2013 | TLS 1.0-1.2 | Timing attack sur CBC | Fuite d'informations |
| **POODLE** | 2014 | SSL 3.0 | Oracle padding en CBC | Déchiffrement de session |
| **FREAK** | 2015 | TLS avec export ciphers | Clés faibles (512 bits) | Downgrade attack |
| **Logjam** | 2015 | DH avec export | Paramètres DH faibles | Downgrade attack |
| **DROWN** | 2016 | SSLv2 | Chiffrement RSA | Déchiffrement de TLS |

**Leçon :** Les protocoles et algorithmes cryptographiques doivent évoluer avec les découvertes de vulnérabilités.

---

## 9. Résumé et Bonnes Pratiques

### 9.1 Tableau récapitulatif

| Objectif de sécurité | Cryptographie | Algorithmes recommandés |
|---------------------|--------------|------------------------|
| **Confidentialité** (messages longs) | Symétrique | AES-128, AES-192, AES-256 |
| **Confidentialité** (échange de clés) | Asymétrique | RSA-2048/4096, ECDHE-256 |
| **Intégrité** | Fonctions de hachage | SHA-256, SHA-512, SHA-3 |
| **Intégrité** (avec authentification) | MAC | HMAC-SHA256, HMAC-SHA512 |
| **Authentification de la source** | Signature électronique | RSA-2048 + SHA-256, ECDSA-256 |
| **Authentification des utilisateurs** | Divers | Certificats, Kerberos, FIDO2 |

### 9.2 Tailles de clés recommandées

**Selon ENISA et NIST (2020+) :**

| Type de clé | Taille minimum | Taille recommandée |
|-------------|---------------|-------------------|
| **Symétrique** | 128 bits | 256 bits |
| **RSA/DH** | 2048 bits | 3072-4096 bits |
| **ECC** | 256 bits | 384 bits |
| **Hash** | SHA-256 | SHA-512 |

### 9.3 Bonnes pratiques générales

**Cryptographie :**
1. **Ne jamais inventer** son propre algorithme cryptographique
2. **Utiliser des bibliothèques reconnues** (OpenSSL, libsodium, NaCl)
3. **Suivre les standards** (FIPS, NIST, ENISA)
4. **Mettre à jour régulièrement** (désactiver les algorithmes obsolètes)
5. **Utiliser des nombres aléatoires cryptographiquement sûrs** (`/dev/urandom`, `CryptGenRandom`)

**Gestion des clés :**
1. **Protéger les clés privées** (ne jamais les transmettre en clair)
2. **Utiliser des clés de longueur suffisante**
3. **Renouveler régulièrement** les clés et certificats
4. **Stocker de manière sécurisée** (HSM, TPM, Keychain)
5. **Implémenter un processus de révocation**

**Authentification :**
1. **Utiliser des passphrases** plutôt que des mots de passe simples
2. **Implémenter l'authentification multi-facteurs** (MFA/2FA)
3. **Hacher les mots de passe avec salage** (bcrypt, scrypt, Argon2)
4. **Ne jamais stocker les mots de passe en clair**
5. **Limiter le nombre de tentatives** (rate limiting)

**SSL/TLS :**
1. **Désactiver SSL 2.0, SSL 3.0, TLS 1.0, TLS 1.1**
2. **Utiliser TLS 1.2 minimum, idéalement TLS 1.3**
3. **Configurer les Cipher Suites** correctement (ordre de préférence)
4. **Implémenter HSTS** (HTTP Strict Transport Security)
5. **Obtenir des certificats d'une CA reconnue**
6. **Surveiller l'expiration** des certificats
7. **Tester la configuration** avec SSL Labs (https://www.ssllabs.com/ssltest/)

**PKI :**
1. **Vérifier les certificats** (chaîne de confiance, validité, révocation)
2. **Valider le nom de domaine** (Common Name, SAN)
3. **Maintenir à jour le magasin de certificats racines**
4. **Implémenter Certificate Pinning** pour les applications critiques
5. **Utiliser Certificate Transparency**

### 9.4 Algorithmes à éviter

**❌ Ne plus utiliser :**

| Catégorie | Algorithmes obsolètes |
|-----------|----------------------|
| **Chiffrement symétrique** | DES, RC4, RC2 |
| **Chiffrement asymétrique** | RSA < 2048 bits, DH < 2048 bits |
| **Hash** | MD5, SHA-1, RIPEMD-128 |
| **Modes de chiffrement** | ECB (Electronic Code Book) |
| **Protocoles** | SSL 2.0, SSL 3.0, TLS 1.0, TLS 1.1 |

### 9.5 Évolutions futures

**Menace quantique :**
- Les ordinateurs quantiques pourraient casser RSA et ECC
- **Post-Quantum Cryptography (PQC)** : NIST standardise de nouveaux algorithmes résistants au quantique
- Algorithmes candidats : CRYSTALS-Kyber, CRYSTALS-Dilithium, FALCON, SPHINCS+

**Cryptographie homomorphe :**
- Permet de réaliser des calculs sur des données chiffrées sans les déchiffrer
- Applications : Cloud computing sécurisé, machine learning sur données sensibles

**Zero-Knowledge Proofs (ZKP) :**
- Prouver la possession d'une information sans la révéler
- Applications : Authentification sans mot de passe, blockchain, vie privée

**Authentification sans mot de passe :**
- **FIDO2 / WebAuthn** : Authentification par clé cryptographique + biométrie
- **Passkeys** : Clés cryptographiques synchronisées entre appareils
- **YubiKey** et autres tokens matériels

---

## Conclusion

La cryptographie est un domaine en constante évolution, essentiel à la sécurité des systèmes d'information modernes. Cette synthèse couvre les concepts fondamentaux et les pratiques actuelles, mais il est crucial de rester informé des nouvelles vulnérabilités et des évolutions technologiques.

**Points clés à retenir :**

1. **Cryptographie symétrique** : Rapide, pour les données volumineuses (AES-256)
2. **Cryptographie asymétrique** : Pour l'échange de clés et les signatures (RSA-2048+, ECC-256+)
3. **Fonctions de hachage** : Pour l'intégrité (SHA-256, SHA-512)
4. **Signatures électroniques** : Pour l'authentification et la non-répudiation
5. **PKI** : Infrastructure de confiance pour les clés publiques
6. **TLS 1.3** : Protocole moderne pour les communications sécurisées
7. **Bonnes pratiques** : Utiliser des standards reconnus, maintenir à jour, tester régulièrement

**Ressources complémentaires :**
- NIST Cryptographic Standards : https://csrc.nist.gov/
- ENISA Algorithms, Key Size and Parameters Report : https://www.enisa.europa.eu/
- SSL Labs : https://www.ssllabs.com/
- OWASP Cryptographic Storage Cheat Sheet : https://cheatsheetseries.owasp.org/

---

**Document créé le 6 novembre 2025**
**Basé sur le support de cours de Laurent Schalkwijk**
