# Un service client augmenté par l'IA : démonstrateur interactif

**Démo en ligne : https://chaimaaatahiri1-123.github.io/demo-sav-ia/**

Ce démonstrateur rejoue un scénario d'automatisation de service client (SAV) que j'ai conçu avec Make et Claude. Chaque e-mail client est lu, nettoyé, classé et transformé en ticket. Une réponse est préparée, puis **validée par un humain** avant tout envoi.

## Ce que fait la démo

1. **Lecture** : on choisit un e-mail dans la boîte de réception, ou on en écrit un.
2. **Nettoyage** : la signature, les formules de politesse et l'historique sont retirés.
3. **Classement** : l'e-mail reçoit une catégorie (garantie, livraison, rétractation, réclamation, remboursement, modification de commande, question produit) et une priorité.
4. **Extraction** : les données utiles sont structurées en JSON, dont le numéro de commande.
5. **Brouillon** : une réponse personnalisée est préparée, et elle reste modifiable.
6. **Validation humaine** : on valide, on corrige ou on rejette. Le ticket rejoint alors un tableau de suivi, avec des indicateurs (brouillons validés tels quels, brouillons corrigés, demandes prioritaires).

## Ce qui est simulé

Pour fonctionner dans le navigateur sans connexion, la démo produit le classement et le brouillon à partir de règles et de modèles de réponse. Dans mon scénario réel, construit avec Make :

- la lecture se fait dans Outlook ;
- le classement et le brouillon sont produits par un modèle d'IA ;
- le suivi se fait dans Google Sheets.

Les e-mails sont des exemples d'une marque fictive. Rien n'est réellement envoyé depuis la démo.

## Principe

**L'IA prépare, l'humain décide.** Automatiser un processus commence par le comprendre. La validation humaine est placée là où elle apporte le plus de valeur : avant toute réponse envoyée au client.

## Technique

Une seule page HTML, CSS et JavaScript, sans dépendance ni serveur. Elle s'adapte au mobile et au mode sombre.

---

Réalisé par **Chaimaa Tahiri**, étudiante en MSc Management, conseil en transformation digitale et IA (INSEEC Business School) · [LinkedIn](https://www.linkedin.com/in/chaimaa-tahiri) · Autres démos : [cadrage de cas d'usage IA](https://chaimaaatahiri1-123.github.io/demo-cadrage-ia/) · [Smart Compta](https://chaimaaatahiri1-123.github.io/demo-compta-ia/) · [chatbot de service client](https://chaimaaatahiri1-123.github.io/demo-chatbot-ia/) · [stratégie GEO](https://chaimaaatahiri1-123.github.io/demo-geo-ia/) · [Pipeline Pilot](https://chaimaaatahiri1-123.github.io/demo-pipeline-ia/) · [Prépa RDV & ROI](https://chaimaaatahiri1-123.github.io/demo-rdv-roi-ia/)
