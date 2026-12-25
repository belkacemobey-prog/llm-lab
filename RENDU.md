# Rendu — Évaluation LLM Lab

**Étudiant** : Belkacem OBEY
**Dépôt** : https://github.com/belkacemobey-prog/llm-lab

---

## Étape 1 — Repartir de zéro

```
~ $ aws sts get-caller-identity --query Account --output text
177330176095
~ $ aws cloudformation describe-stacks --stack-name llm-lab --query "Stacks[0].StackStatus" --output text
aws: [ERROR]: An error occurred (ValidationError) when calling the DescribeStacks operation: Stack with id llm-lab does not exist
~ $ aws ecr describe-repositories --query "repositories[].repositoryName" --output text
```

La pile `llm-lab` n'existe plus et il ne reste aucun dépôt d'images.

<img width="1077" height="173" alt="Etape 1" src="https://github.com/user-attachments/assets/11590ddf-58df-41bf-bed8-5d27927465f0" />

## Étape 2 — Lab 4 : CloudFormation

### Sortie de `describe-stacks`

La pile `llm-lab` a été créée avec le fichier `infra/stack.yaml`. Elle fournit l'identifiant de l'instance et l'adresse du service.

<img width="1120" height="183" alt="Etape2 1" src="https://github.com/user-attachments/assets/84f5013d-54b9-4cbd-aa98-1dc998587108" />

### L'interface répond à une question

- **Question** : « Explique le cloud en une phrase. »
- **Modèle** : `llama3.2:3b`
- **Temps de réponse** : 27,1 s

Le premier essai affiche « code d'accès invalide », car le code saisi était faux. Le second, avec le bon code, a fonctionné.

<img width="1919" height="991" alt="Etape2 2" src="https://github.com/user-attachments/assets/1b57dd4c-b99f-4608-a07d-96331b4058f9" />

---

## Étape 3 — Lab 5 : le pipeline CI/CD

- **Livraison** : le commit `81cbaac` a ajouté mon prénom au titre et a été déployé automatiquement.
- **Erreur bloquée** : le commit `14d3de1` porte la limite à 400000 caractères. Le test `test_message_trop_long` échoue et `deploy` est ignoré.
- **Correction** : le commit `fbb2df8` remet 4000 et le pipeline repasse au vert.
- **Retour arrière** : l'ancienne version `99c505a` a été redéployée, puis la version `fbb2df8`.

### Historique de l'onglet Actions

<img width="1919" height="941" alt="Etape3 2" src="https://github.com/user-attachments/assets/249fa5b7-9e1a-4f33-99cd-0dcd301a629a" />

### Exécution en échec

<img width="1919" height="943" alt="Etape3 1" src="https://github.com/user-attachments/assets/a4e03f01-3112-4b7e-aab2-35443c1197c9" />

---

## Étape 4 — Lab 6 : le modèle affiné

### Le modèle en service

<img width="1919" height="945" alt="etape4 1" src="https://github.com/user-attachments/assets/6022df2b-d834-4865-9701-157f7cbd4855" />

### Mesure du gain (5 questions)

| Modèle | Rappel moyen | Réponses à plus de 80 % | Vitesse | Durée |
| --- | --- | --- | --- | --- |
| `llama3.2:3b` | 40,7 % | 0/5 | 2,8 tokens/s | 166 s |
| `eps-assistant` | 100,0 % | 5/5 | 2,6 tokens/s | 103 s |

Le modèle affiné gagne 59,3 points de rappel, à une vitesse proche. L'échantillon est petit (5 questions) : ce 100 % ne prouve pas que le modèle est toujours juste.

<img width="1177" height="178" alt="Etap4 2" src="https://github.com/user-attachments/assets/78ba83f4-6833-4b80-943f-b8dc718497fd" />

---

## Étape 5 — Lab 7 : la recherche documentaire (RAG)

Le modèle `bge-m3` calcule les embeddings des passages de `app/connaissances.md`. À chaque question, l'application donne au modèle les 3 passages les plus proches, si leur similarité atteint 0,45.

### Une réponse avec ses sources

<img width="1919" height="942" alt="etape5-1" src="https://github.com/user-attachments/assets/05aafe6a-947f-4647-94a6-4fceba28a830" />

### Les quatre rappels (5 questions)

<img width="1216" height="155" alt="etape5 2" src="https://github.com/user-attachments/assets/a7e60b2e-6953-40a5-b9e6-f8e73cc3ede6" />

<img width="1266" height="77" alt="etape5 2 1" src="https://github.com/user-attachments/assets/0607036f-3d8a-4ca1-9b97-7f8dff5380b1" />

### Mise à jour des connaissances sans réentraînement

Question : « Quand a lieu la session TEF Canada organisée à l'école ? »

Réponse avant et après l'ajout du paragraphe « Événements » :

<img width="1919" height="945" alt="etape5 3" src="https://github.com/user-attachments/assets/0f5cd5e7-e25f-45ac-a8dc-689beb51bf8f" />

### Questions sur le code

- **Mesure de proximité** : la similarité cosinus, calculée par le produit scalaire de vecteurs normalisés.
- **Ajout des passages** : à la fin du message système, par la fonction `consigne`.
- **Aucun passage au-dessus du seuil** : rien n'est ajouté, et le modèle répond avec ses connaissances générales.

---

## Évaluation 1 — Registre de modèles et déploiement par le pipeline

### Partie 1 — Versionnage du registre S3

Le registre est le bucket `llm-lab-modeles-177330176095`.

<img width="690" height="126" alt="Evaluation1" src="https://github.com/user-attachments/assets/9b49f246-0810-4d16-b0f7-7abca8aa39c2" />

### Partie 2 — Modèle v1 publié

Le modèle est rangé dans `eps-assistant/v1/model.gguf`.

<img width="1141" height="80" alt="Evaluation2" src="https://github.com/user-attachments/assets/d69af844-f64b-40af-a22b-e10e80fe9da6" />

### Partie 4 — Questions sur le script

1. **Pourquoi ne rien télécharger si le modèle est déjà dans Ollama ?** Le modèle est déjà sur l'instance, donc reprendre 2 Go serait inutile. Un retour en arrière est ainsi très rapide : il suffit de changer le modèle utilisé.
2. **Que se passe-t-il si `MODEL_SHA256` ne correspond pas ?** Le script supprime le fichier et s'arrête en erreur. Le `.env` n'est pas modifié, donc l'ancien modèle reste en service.
3. **Pourquoi le nom `eps-assistant:v1` ?** Plusieurs versions peuvent coexister. On sait laquelle est en service et on peut revenir à une version précise.

### Partie 5 — v1 déployée par le pipeline

Le commit `2cf76e3` ajoute l'étape « Déployer le modèle ». Le pipeline télécharge le modèle depuis S3, vérifie son empreinte, le crée dans Ollama, puis contrôle la version et le modèle en service.

<img width="1382" height="335" alt="Evaluation3" src="https://github.com/user-attachments/assets/c4445ea5-fcb6-4b78-810f-f02aee883cc4" />

<img width="907" height="237" alt="Evaluatioin 3 1" src="https://github.com/user-attachments/assets/8b8230b5-3bdb-4efc-8893-3ff5c6998fbc" />

<img width="1917" height="1077" alt="evaluatioin4" src="https://github.com/user-attachments/assets/6f7c0210-e98f-4397-bee1-2ddb157b5a69" />


---

## Évaluation 2 — Une version v2, et le retour arrière

### Partie 6 — Version v2 dans le registre

J'ai choisi la **voie B** : le modèle Colab de l'enseignant, publié sous le nom `mon-assistant`, version `v2`. Le registre contient maintenant les deux versions.

<img width="1191" height="130" alt="Evaluation2-1" src="https://github.com/user-attachments/assets/eb217e9d-9988-48aa-ac07-89c91789d78f" />

### Partie 7 — Déploiement de v2

Le commit `6474531` modifie seulement `deploy/modele.env`. Le pipeline télécharge v2 depuis S3, vérifie son empreinte, puis la met en service.

<img width="1292" height="257" alt="Evaluation2-2 1" src="https://github.com/user-attachments/assets/cc3db540-c15c-4556-a7c0-09bc561b6139" />

<img width="832" height="95" alt="Evaluation2-2 2" src="https://github.com/user-attachments/assets/7d1aad06-94b3-4368-a449-db5a6c4bd85a" />

<img width="1917" height="662" alt="Evaluation2-3" src="https://github.com/user-attachments/assets/cc84e6a2-9eb7-43db-9021-599f8f585ad8" />

### Partie 7 — Retour à v1, puis à v2

J'ai relancé l'exécution du commit `2cf76e3`. Le modèle v1 était déjà dans Ollama : rien n'a été téléchargé. J'ai ensuite relancé l'exécution la plus récente pour revenir à v2.

<img width="1917" height="916" alt="V1" src="https://github.com/user-attachments/assets/220c27fd-c75e-46be-ba12-419d99b615cc" />

<img width="640" height="190" alt="Evaluation2-4" src="https://github.com/user-attachments/assets/e0fb8889-f0e0-49b4-8849-c408d25650ed" />

---

## Évaluation 3 — Interface et questions

### Partie 8 — Interface personnalisée

J'ai changé la couleur principale, le bandeau, les bulles, le message d'accueil et le titre de l'onglet. Ma modification personnelle est un pied de page à mon nom.

**Avant :**

<img width="1917" height="911" alt="Evaluation3-1" src="https://github.com/user-attachments/assets/6c593ca1-e4b5-4322-8f56-eac55843a1f3" />

**Test en échec :** le commit `04cec6d` change le titre en « Assistant de Belkacem », mais le test cherchait encore « LLM Lab ». Le déploiement a été bloqué. Le commit `79011eb` met le test à jour et le pipeline repasse au vert.

<img width="1332" height="747" alt="evaluation3-2" src="https://github.com/user-attachments/assets/484145b7-29de-4b7a-99a6-355d34927990" />

**Après :**

<img width="1917" height="1020" alt="Evauluation3-3" src="https://github.com/user-attachments/assets/d5fcca9c-7b09-4b3b-a503-bf0b97186067" />

### Partie 9 — Questions de synthèse

1. **Pourquoi le modèle n'est-il pas dans Git ? Qu'est-ce qui y est à la place ?** Il est trop lourd : 2 Go. Il est donc dans S3. Dans Git, il y a seulement `deploy/modele.env`, qui dit quel modèle utiliser et où le trouver.
2. **À quoi sert l'empreinte SHA-256 ? Et si le fichier est remplacé dans S3 ?** Elle vérifie que c'est le bon fichier. S'il est remplacé, l'empreinte ne correspond plus au téléchargement : le déploiement s'arrête et l'ancien modèle reste en service.
3. **Pourquoi une URL d'envoi plutôt que des identifiants AWS ?** Les identifiants ouvrent tout mon compte. L'URL permet seulement d'envoyer un fichier, pendant une heure.
4. **À quoi sert le versionnage du bucket ?** Si j'écrase ou supprime un fichier par erreur, je peux récupérer l'ancien.
5. **Pourquoi le retour à v1 a-t-il été rapide ? Et avec 20 versions ?** v1 était déjà sur l'instance : rien à télécharger. 20 versions feraient 40 Go, trop pour mon disque de 30 Go. Je garderais les dernières et je supprimerais les autres, qui restent dans S3.


---

## Bonus A — Basculer en direct entre v1 et v2

La même question, posée aux deux modèles :

<img width="1562" height="222" alt="Bonus1" src="https://github.com/user-attachments/assets/f07f5131-3f5a-4ea6-8824-00a7f99a4b2c" />

<img width="1227" height="232" alt="bOUNS 2" src="https://github.com/user-attachments/assets/f376d8e1-2055-4fa7-89e9-9a2e50da1f5c" />

**Quel modèle était en service après le dernier commit, et pourquoi ?** `mon-assistant:v2`. J'avais basculé sur v1 à la main, mais le pipeline a relu `deploy/modele.env`, qui demande v2.

**Pourquoi préférer la bascule par commit en production ?** Git garde une trace : qui a changé quoi, et quand. Les tests passent avant, et on peut revenir en arrière. La bascule directe ne laisse pas de trace et le prochain commit l'efface.
