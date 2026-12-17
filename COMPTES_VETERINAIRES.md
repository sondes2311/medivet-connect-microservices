# Comptes Vétérinaires — MediVet Connect

Ce document liste les comptes vétérinaires disponibles pour les tests, les fonctionnalités accessibles par rôle, et les procédures pour créer de nouveaux comptes.

---

## Comptes disponibles

### Compte principal de test

| Champ        | Valeur                  |
|--------------|-------------------------|
| Email        | `vet.test@medivet.fr`   |
| Mot de passe | `password123`           |
| Nom          | Test Vet                |
| Rôle         | `VETERINAIRE`           |

Après connexion, ce compte redirige automatiquement vers `/dashboard`.

---

### Sophie Martin

| Champ        | Valeur              |
|--------------|---------------------|
| Email        | `vet2@medivet.fr`   |
| Mot de passe | `password123`       |
| Nom          | Sophie Martin       |
| Rôle         | `VETERINAIRE`       |

Tableau de bord avec rendez-vous et missions actives.

---

### Comptes supplémentaires

| Email                       | Nom    | Prénom | Mot de passe  | Statut |
|-----------------------------|--------|--------|---------------|--------|
| `vet.152620@medivet.test`   | Martin | Bob    | `password123` | Actif  |
| `vet.152915@medivet.test`   | Martin | Bob    | `password123` | Actif  |
| `vet.153539@medivet.test`   | Martin | Bob    | `password123` | Actif  |
| `vet.153959@medivet.test`   | Martin | Bob    | `password123` | Actif  |

---

## Fonctionnalités par rôle

| Fonctionnalité                      | Propriétaire          | Vétérinaire           |
|-------------------------------------|-----------------------|-----------------------|
| Page d'accueil après connexion      | `/pets`               | `/dashboard`          |
| Créer un signalement HelpAnimal     | ✅                    | ✅                    |
| Accepter des missions de sauvetage  | ❌                    | ✅                    |
| Gérer ses animaux (PetPass)         | ✅                    | ❌                    |
| Consulter des dossiers médicaux     | Ses animaux seulement | Avec autorisation     |
| Prendre un rendez-vous              | ✅                    | ❌                    |
| Gérer ses disponibilités            | ❌                    | ✅                    |
| Adopter un animal                   | ✅                    | ❌                    |

---

## Connexion

### Interface web

1. Ouvrir [http://localhost:4200](http://localhost:4200)
2. Cliquer sur **Connexion**
3. Saisir les identifiants du compte principal
4. Cliquer **Se connecter** — redirection automatique vers `/dashboard`

### API REST

```bash
curl -X POST http://localhost:8080/api/v1/auth/connexion \
  -H "Content-Type: application/json" \
  -d '{
    "email": "vet.test@medivet.fr",
    "motDePasse": "password123"
  }'
```

Réponse attendue :

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "utilisateur": {
    "id": 2,
    "email": "vet.test@medivet.fr",
    "nom": "Test",
    "prenom": "Vet",
    "role": "VETERINAIRE"
  }
}
```

---

## Créer un nouveau vétérinaire

### Via l'API d'inscription

```bash
curl -X POST http://localhost:8080/api/v1/auth/inscription \
  -H "Content-Type: application/json" \
  -d '{
    "email": "nouveau.vet@medivet.fr",
    "motDePasse": "VetSecure2024!",
    "nom": "Nouveau",
    "prenom": "Veterinaire",
    "role": "VETERINAIRE",
    "telephone": "0612345678",
    "adresse": "123 rue de la Clinique, Paris"
  }'
```

### Via PostgreSQL

```bash
docker exec -it medivet-auth-db psql -U auth_user -d auth_db
```

```sql
-- Le mot de passe doit être haché avec BCrypt avant insertion.
-- Hash de "password123" : $2a$10$8jgj0fiiw6ok/VmolCjDuewO9yQq9psY/k2JiPeJWkW4YbOKs1sS.

INSERT INTO utilisateurs (email, mot_de_passe, nom, prenom, role, telephone, adresse)
VALUES (
  'nouveau.vet@clinique.fr',
  '$2a$10$8jgj0fiiw6ok/VmolCjDuewO9yQq9psY/k2JiPeJWkW4YbOKs1sS.',
  'Dupuis',
  'Marie',
  'VETERINAIRE',
  '0698765432',
  '10 avenue des Soins, Lyon'
);
```

---

## Compte recommandé pour les tests

```
Email        : vet.test@medivet.fr
Mot de passe : password123
```

Ce compte donne accès au tableau de bord vétérinaire, aux missions de sauvetage, à la gestion des rendez-vous et à la consultation des dossiers médicaux (avec autorisation).
