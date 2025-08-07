## Informations Générales

Merci d'avoir téléchargé notre test technique.

Ce test est conçu pour servir de revue de code pratique. À travers celui-ci, nous visons à évaluer vos capacités techniques, votre style de codage et vos compétences en résolution de problèmes. Votre approche de ce projet nous donnera des informations précieuses sur la façon dont vous pourriez contribuer à notre équipe, tant en termes de qualité de code que de fonctionnalité.

Le scénario est le suivant : vous êtes responsable de ce projet et de son déploiement réussi. Vous devez examiner le code et vous assurer qu'il est sûr, optimisé, bien structuré, évolutif et prêt à aller en production.

**Ce test est une Revue de Code, vous n'avez pas besoin de coder quoi que ce soit sauf si vous voulez démontrer quelque chose**

**Délai de Soumission :**

Veuillez compléter et retourner le test dans les 3 heures à l'adresse email suivante : [jb@get-gustav.com](mailto:jb@get-gustav.com).

**Pour les Développeurs Backend :**

Nous recommandons que vous vous concentriez sur la section "workers" et l'API pour mieux démontrer vos compétences.

**Pour les Développeurs Frontend :**

Votre attention principale devrait être portée sur la partie application, spécifiquement dans **`app` et `components`**.

**Informations Supplémentaires :**

Quelle que soit votre spécialisation, nous vous encourageons à fournir des détails complets sur votre travail. Vous êtes responsable de ce projet et de son déploiement réussi.

---

## Directives pour la Revue de Code et la Soumission.

Pendant ce test, vous êtes encouragé à vous engager dans un commentaire approfondi—que ce soit de la critique, des suggestions de changements, ou l'identification de pratiques de code acceptables et inacceptables. Gardez à l'esprit que si ce projet va en production, il impactera directement plus de 15 000 clients.

Comme il s'agit d'un projet entièrement nouveau, vous avez l'opportunité de suggérer des améliorations non seulement au niveau du code, mais aussi dans l'architecture globale, les méthodologies et l'organisation du code.

**Points à Noter :**

- Veuillez ignorer les sections marquées avec "No need to review this part."
- Le fichier **`data/projects.ts`** sert à simuler une table "Projects". Bien que vous ne deviez pas examiner ce fichier lui-même, considérez son implémentation lors de l'examen du code. Bien que l'environnement de test ne comprenne que quatre projets, la base de données réelle contient 20 000 projets.

**Soumission de Votre Revue :**
Pour fournir vos commentaires, vous avez quelques options :

1. Créer un fichier dédié qui rassemble vos différents commentaires et observations.
2. Commenter directement dans la base de code.

Veuillez vous abstenir d'inclure vos commentaires de revue dans le corps de l'email. Si vous apportez des modifications de code, assurez-vous qu'elles sont clairement marquées afin que nous puissions facilement identifier ce qui a été modifié.

Ce test sert de revue de code pratique et nous aidera à évaluer vos capacités techniques, votre style de codage et vos compétences en résolution de problèmes. Votre approche de cet exercice fournira des informations précieuses sur la façon dont vous pourriez contribuer à notre équipe en termes de qualité de code et d'exécution globale du projet.

---

### **Contexte et Exigences Techniques**

### Identification de l'Utilisateur

Bien que l'application manque actuellement d'un système de connexion, veuillez supposer que vous opérez en tant qu'utilisateur avec l'ID 1 pour ce test.

### Statut du Projet

Vous entrez dans un projet entièrement nouveau qu'un membre de l'équipe vient de livrer. Vous avez été désigné pour effectuer la revue de code finale avant que ce projet ne soit déplacé en production.

### Fonctionnalités du Projet

La fonctionnalité principale de ce projet comprend :

- Une page web qui liste tous les projets associés à un client spécifique.
- La capacité de voir des informations détaillées sur chaque projet.

### Exigences de Fonctionnalités

Le défi immédiat est d'implémenter un système de gestion des tags pour aider nos clients à catégoriser efficacement leurs projets. L'équipe produit a des préférences spécifiques de codage couleur pour ces tags :

- Bleu : **`#3B82F6`**
- Rouge : **`#EF4444`**
- Jaune : **`#F59E0B`**
  Si le nom d'un tag ne correspond à aucun de ceux-ci, la couleur de fond par défaut devrait être grise (**`#6B7280`**).

De plus, nous avons besoin d'un système de file d'attente capable de faire un ping à tous les projets à des intervalles de 2 minutes. Les informations recueillies à partir de ces pings seront utilisées pour surveiller le statut opérationnel de chaque site, indiquant s'il est en marche ou arrêté.

---

### **Merci**

Merci de prendre le temps de compléter ce test technique. Nous apprécions votre effort et sommes excités de revoir votre travail. Nous comprenons que des tests comme celui-ci nécessitent un investissement substantiel de temps et d'énergie, et nous voulons que vous sachiez que nous valorisons cet engagement. Nous espérons potentiellement collaborer avec vous à l'avenir.
