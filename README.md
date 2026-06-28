# Audit de Sécurité Web : Laboratoire de Force Brute avec Burp Suite Intruder

Ce dépôt documente la mise en œuvre pratique d'un test d'intrusion visant à auditer la résistance d'un mécanisme d'authentification applicatif face à une attaque par dictionnaire automatisée.

---

### Étape 1 : Déploiement de l'Application Cible (Ubuntu Server)
La première phase consiste à configurer l'environnement de test sur une machine virtuelle Ubuntu Server (`etudiant@srv-template`). Cette étape montre la récupération et le déploiement réussi de l'image de l'application vulnérable OWASP Juice Shop via l'environnement de conteneurisation.

<img width="528" height="55" alt="burp png" src="https://github.com/user-attachments/assets/54567bf0-d89d-40f0-8953-ee93a96a3b62" />


---

### Étape 2 : Interception de la Requête HTTP d'Authentification (Proxy)
Utilisation du proxy d'interception de Burp Suite pour capturer le flux réseau transitant vers la cible à l'adresse `192.168.1.106:3000`. Une tentative de connexion fictive permet d'isoler la structure de la requête `POST /rest/user/login` et d'identifier les paramètres injectés au format JSON (`email` et `password`).

<img width="711" height="328" alt="requete png" src="https://github.com/user-attachments/assets/77ec9ffc-df43-42a2-aadc-301a0984742d" />


---

### Étape 3 : Automatisation de l'Attaque par Dictionnaire (Intruder)
Configuration de l'attaque dans le module **Intruder**. Le champ `password` est défini comme variable d'injection (mode Sniper) pour tester une liste de payloads. Les résultats mettent en évidence la divergence des réponses : les mots de passe erronés renvoient un code d'erreur `401` (Unauthorized) avec une longueur fixe de 413 octets, tandis que le payload `admin123` se distingue nettement avec un code de succès `200` et une longueur de 1170 octets.

<img width="1309" height="333" alt="Image png" src="https://github.com/user-attachments/assets/26eb966d-1ce1-41eb-832a-3e7b51a6ad94" />


---

### Étape 4 : Validation Technique de la Compromission (Analyse HTTP)
Cette capture présente l'analyse détaillée de la requête n°99. La correspondance exacte entre le dictionnaire chargé et la réponse du serveur confirme la découverte du mot de passe valide (`admin123`). L'onglet de réponse HTTP affiche explicitement le code de statut `HTTP/1.1 200 OK`, validant l'accès au compte d'administration de l'application.

<img width="1355" height="570" alt="Image1 png" src="https://github.com/user-attachments/assets/93b2e8de-8571-4178-98b4-6db08b7fafb5" />


---

### Compétences Pratiques Validées
* **Gestion d'environnements de test :** Déploiement d'applications web vulnérables sous Linux (Ubuntu Server).
* **Analyse de trafic web :** Interception, lecture et modification de requêtes HTTP/JSON structurées via Burp Suite Proxy.
* **Attaques automatisées :** Paramétrage de vecteurs d'attaque ciblés et injection de payloads via Burp Suite Intruder.
* **Analyse de données cryptographiques/système :** Interprétation des comportements serveurs (Codes d'état HTTP, variations de tailles de paquets).
