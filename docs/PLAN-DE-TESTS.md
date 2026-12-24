| Route ou règle | Test unitaire ? | Test d'intégration ? | Commentaire |
|---|---|---|---|
| GET /api/materiels | oui | oui | ... |
| POST /api/prets | oui | oui |... |
| GET /api/health | oui | ... || ... |
| PUT /api/prets/:id/retour | oui | oui | ... |
| Emprunteur vide -> 400 | oui | ... | ... |
| Nom emprunteur invalide ou plus de 80 caractères -> 400| oui |---|
| id négatif, 0, ou non numérique -> 400| oui | ... | ... |
| matériel indisponible -> 409 | oui |---|---|
| matériel introuvable -> 404 | oui |---|---|
| prêt introuvable -> 404, | oui |---|---|
| prêt déjà rendu -> 409 |---|---|---|

Pas testé: refus du retour d'un pret déja rendu.

staging: 

préter avec un emprunteur vide.  
préter à un materiel à un emprunteur valide.  
préter ce materiel à une autre personne.  
rendre le materiel.  
