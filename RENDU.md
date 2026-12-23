# Rendu — Évaluation LLM Lab

**Étudiant** : Belkacem OBEY
**Dépôt** : https://github.com/belkacemobey-prog/llm-lab

---

## Étape 1 — Repartir de zéro

Les anciennes ressources AWS ont été effacées et le dépôt GitHub a été recréé à partir du dépôt du cours.

Sortie des trois commandes de vérification dans CloudShell :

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

