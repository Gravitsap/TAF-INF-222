# TAF-INF-222
# Blog API Backend - Gestion Articles

  

API backend simple et complète pour gérer les articles d'un blog avec opérations CRUD complètes (Create, Read, Update, Delete). Développé pour le TAF1 INF222 EC1.

## ✨ Fonctionnalités

- ✅ **CRUD complet** : Créer, lire, modifier, supprimer les articles
- ✅ **Validation** des données (titre, contenu, auteur obligatoires)
- ✅ **Recherche** par titre/contenu (bonus)
- ✅ **Tri** par date (plus récents en premier)
- ✅ **Gestion d'erreurs** avec codes HTTP appropriés
- 📚 **Documentation** Swagger prête à l'emploi
- 🧪 **Testable** avec Postman/Thunder Client

## 🛠️ Technologies

| Technologie | Version | Rôle |
|-------------|---------|------|
| Node.js | 18+ | Runtime |
| Express.js | 4.x | Framework web |
| MongoDB | Atlas | Base de données |
| Mongoose | 7.x | ODM MongoDB |
| Swagger | UI Express | Documentation API |

## 🚀 Installation

### 1. Prérequis
```bash
Node.js 18+ (https://nodejs.org)
MongoDB local ou Atlas (https://mongodb.com/atlas)
```

### 2. Clone et Installation
```bash
git clone https://github.com/VOTRE_USERNAME/blog-api-backend.git
cd blog-api-backend
npm install
```

### 3. Configuration
Créez `.env` :
```env
MONGODB_URI=mongodb://localhost:27017/blog_api
PORT=5000
```

**MongoDB Atlas** : Remplacez par votre connection string :
```
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/blog_api
```

### 4. Lancement
```bash
npm run dev
```

**API disponible** : http://localhost:5000/api/articles  
**Swagger Docs** : http://localhost:5000/api-docs

## 📋 Structure du Projet

```
blog-api/
├── server.js          # Serveur principal
├── config.js          # Connexion DB
├── models/
│   └── Article.js     # Schéma MongoDB
├── routes/
│   └── articles.js    # Routes API
├── .env              # Variables d'environnement
├── .gitignore
└── package.json
```

## 🔌 Endpoints API

| Méthode | Endpoint | Description | Exemple |
|---------|----------|-------------|---------|
| `GET` | `/api/articles` | Liste tous les articles | `[]` |
| `GET` | `/api/articles/:id` | Détail article | `{id, title, content...}` |
| `POST` | `/api/articles` | Créer article | `201 {success: true, data: {...}}` |
| `PUT` | `/api/articles/:id` | Modifier article | `200 {success: true, data: {...}}` |
| `DELETE` | `/api/articles/:id` | Supprimer article | `200 {success: true, message: "Supprimé"}` |

### Exemple Article JSON
```json
{
  "title": "Mon premier article",
  "content": "Contenu détaillé de l'article...",
  "author": "Gravity",
  "category": "Technologie",
  "tags": ["Node.js", "API", "MongoDB"]
}
```

## 🧪 Tests avec Postman

1. **GET tous** : `GET http://localhost:5000/api/articles`
2. **POST créer** : 
```
POST http://localhost:5000/api/articles
Content-Type: application/json

{
  "title": "Test",
  "content": "Contenu test",
  "author": "Test User"
}
```
3. **GET un** : `GET http://localhost:5000/api/articles/{ID}`
4. **PUT update** : `PUT http://localhost:5000/api/articles/{ID}`
5. **DELETE** : `DELETE http://localhost:5000/api/articles/{ID}`

## 📚 Documentation Swagger

```bash
npm install swagger-ui-express swagger-jsdoc
```

Accès : http://localhost:5000/api-docs

## 🚀 Déploiement (Optionnel)

### Railway
```bash
npm install -g railway
railway login
railway init
railway up
```

### Render
1. Fork ce repo
2. Connectez Render
3. `Build Command` : `npm install`
4. `Start Command` : `npm start`

## 📈 Scripts package.json

```json
{
  "scripts": {
    "dev": "nodemon server.js",
    "start": "node server.js",
    "test": "echo \"Error: no test specified\""
  }
}
```

## 🔒 Códigos HTTP

| Code | Signification |
|------|---------------|
| `200` | OK |
| `201` | Créé |
| `400` | Requête invalide |
| `404` | Non trouvé |
| `500` | Erreur serveur |

## 🤝 Contributing

1. Fork le projet
2. Créez une branche `feat/nouvelle-fonction`
3. Commit vos changements
4. Push et Pull Request

## 📄 Licence

MIT License - Voir [LICENSE](LICENSE) 

## 👨‍💻 Auteur

**Gravity** - Yaoundé, Cameroun  
**TAF1 INF222 EC1** - Mars 2026

***

<div align="center">
  <strong>Blog API Backend</strong> 🚀
</div>

*Développé avec ❤️ pour l'apprentissage backend*
