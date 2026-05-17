# Face Recognition Players

Application de reconnaissance faciale pour identifier des joueurs avec **PostgreSQL + pgvector** et **Supabase Storage**.

---

## Architecture

- **Images** : Supabase Storage (cloud, URLs publiques)
- **Métadonnées + Embeddings** : PostgreSQL + pgvector (recherche vectorielle)
- **Preprocessing** : InsightFace (buffalo_l, embeddings 512D)
- **API** : FastAPI

---

## Structure du projet

```
face_recognition_players/
│
├── data/                       # (Legacy, pas utilisé avec Supabase)
├── src/
│   ├── image_preprocessor.py  # InsightFace : nettoyage images + embeddings
│   ├── supabase_client.py     # Client Supabase Storage + PostgreSQL
│   ├── database.py             # CRUD PostgreSQL (players, embeddings)
│   ├── recognizer.py           # Recherche vectorielle (pgvector)
│   ├── api.py                  # API FastAPI
│   └── main.py                 # CLI
│
├── migrations.sql              # Schéma PostgreSQL (tables + pgvector)
├── requirements.txt
├── .env                        # Credentials Supabase
└── README.md
```

---

## Installation

### 1. Environnement Python

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configuration Supabase

Créer un fichier `.env` à la racine :

```env
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_KEY=eyJxxx...
SUPABASE_DB_URL=postgresql://postgres:[password]@db.xxx.supabase.co:5432/postgres
```

**Où trouver ces infos ?**
- Dashboard Supabase → Settings → API
  - `SUPABASE_URL` : Project URL
  - `SUPABASE_KEY` : `anon public` key
- Dashboard Supabase → Settings → Database → Connection string (URI)
  - `SUPABASE_DB_URL` : remplacer `[YOUR-PASSWORD]` par ton mot de passe DB

### 3. Créer les tables PostgreSQL

Se connecter à Supabase SQL Editor et exécuter :

```bash
psql $SUPABASE_DB_URL < migrations.sql
```

Ou copier-coller le contenu de `migrations.sql` dans **Supabase Dashboard → SQL Editor**.

Les tables créées :
- `players` : métadonnées des joueurs
- `player_images` : URLs des images (Supabase Storage)
- `embeddings` : vecteurs 512D (pgvector) pour reconnaissance

---

## Usage

### API (recommandé pour mobile)

Lancer l'API :

```bash
cd face_recognition_players
python src/api.py
```

Ou avec uvicorn :

```bash
uvicorn src.api:app --reload --host 0.0.0.0 --port 8000
```

**Endpoints disponibles** :

| Méthode | Endpoint       | Description                                    |
|---------|----------------|------------------------------------------------|
| GET     | `/`            | Message de bienvenue                           |
| GET     | `/health`      | État de l'API                                  |
| GET     | `/players`     | Liste tous les joueurs (avec images URLs)     |
| POST    | `/register`    | Enregistre un joueur (upload images + metadata)|
| POST    | `/search`      | Identifie un joueur à partir d'une photo      |

**Documentation interactive** : http://localhost:8000/docs

#### Exemple : Enregistrer un joueur

```bash
curl -X POST "http://localhost:8000/register" \
  -F "player_id=player_007" \
  -F "prenom=Kylian" \
  -F "nom=Mbappé" \
  -F "nationalite=Française" \
  -F "poste=Attaquant" \
  -F "files=@photo1.jpg" \
  -F "files=@photo2.jpg"
```

**Réponse** :
```json
{
  "success": true,
  "player_id": "player_007",
  "images_uploaded": 2,
  "embeddings_created": 2
}
```

#### Exemple : Rechercher un joueur

```bash
curl -X POST "http://localhost:8000/search" \
  -F "file=@photo_inconnue.jpg"
```

**Réponse si reconnu** :
```json
{
  "match": true,
  "confidence": 0.87,
  "player": {
    "player_id": "player_007",
    "prenom": "Kylian",
    "nom": "Mbappé",
    "nationalite": "Française",
    "poste": "Attaquant",
    "profile_image_url": "https://xxx.supabase.co/storage/v1/object/public/player-images/player_007/1.jpg",
    "images": [
      "https://xxx.supabase.co/storage/v1/object/public/player-images/player_007/1.jpg",
      "https://xxx.supabase.co/storage/v1/object/public/player-images/player_007/2.jpg"
    ]
  }
}
```

**Côté mobile** : tu peux afficher les images via les URLs `images[]` directement.

---

### CLI (optionnel)

```bash
# Enregistrer un joueur
python src/main.py register player_007 photo1.jpg photo2.jpg --prenom "Kylian" --nom "Mbappé" --nationalite "Française" --poste "Attaquant"

# Rechercher un joueur
python src/main.py search photo_inconnue.jpg
```

---

## Flux de données

### 1. Enregistrement

```
Mobile/API upload images (multipart/form-data)
    ↓
API reçoit les fichiers temporairement
    ↓
Upload vers Supabase Storage → récupère URLs publiques
    ↓
Pour chaque image :
  - InsightFace calcule embedding 512D
  - Sauvegarde dans PostgreSQL (embeddings table)
    ↓
Sauvegarde métadonnées + URLs images dans PostgreSQL
    ↓
Retourne : {success: true, player_id, images_uploaded, embeddings_created}
```

### 2. Recherche

```
Mobile upload photo
    ↓
API calcule embedding avec InsightFace
    ↓
Recherche vectorielle PostgreSQL (pgvector, cosine similarity)
    ↓
Récupère le joueur le plus proche (si > seuil 0.5)
    ↓
Retourne métadonnées + URLs images
    ↓
Mobile affiche les images via URLs Supabase
```

---

## Modules

| Fichier                  | Description                                                   |
|--------------------------|---------------------------------------------------------------|
| `image_preprocessor.py`  | Pipeline InsightFace : détection + nettoyage + embeddings    |
| `supabase_client.py`     | Client Supabase Storage (upload/delete) + connexion PostgreSQL |
| `database.py`            | CRUD PostgreSQL : register_player, load_database, list_all_players |
| `recognizer.py`          | Recherche vectorielle avec pgvector (find_similar_faces)      |
| `api.py`                 | API FastAPI : endpoints /register, /search, /players          |
| `main.py`                | CLI pour register/search                                      |
| `migrations.sql`         | Schéma PostgreSQL (players, player_images, embeddings + pgvector) |

---

## Stack technique

- **Backend** : Python 3.12, FastAPI, PostgreSQL, pgvector
- **Storage** : Supabase Storage (S3-compatible)
- **Face Recognition** : InsightFace (buffalo_l, 512D embeddings)
- **Vector Search** : pgvector (cosine similarity, IVFFlat index)
- **Database ORM** : psycopg2 (raw SQL pour performance)

---

## Performance

- **Recherche vectorielle** : ~10-50ms pour 1000+ joueurs (avec index IVFFlat)
- **Upload + embedding** : ~200-500ms par image (CPU)
- **Scalabilité** : Supabase Storage (illimité), PostgreSQL (millions de vecteurs)

---

## Notes importantes

1. **Index pgvector** : après avoir inséré ~100+ embeddings, créer l'index IVFFlat :
   ```sql
   CREATE INDEX ON embeddings USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
   ```

2. **Seuil de confiance** : ajustable dans `recognizer.py` (THRESHOLD = 0.5)

3. **Bucket Supabase** : le bucket `player-images` est créé automatiquement (public)

4. **Backup** : PostgreSQL backups via Supabase, images dans Supabase Storage

---

## Développement mobile

Pour récupérer et afficher les images côté mobile :

```dart
// Flutter exemple
final response = await http.post(
  Uri.parse('http://API_URL/search'),
  body: {'file': imageFile},
);

final data = jsonDecode(response.body);
if (data['match']) {
  final imageUrls = data['player']['images'];
  // Afficher avec Image.network(imageUrls[0])
}
```

Les URLs sont directement utilisables (pas besoin de signed URLs car bucket public).

---

## Troubleshooting

**Erreur : "SUPABASE_DB_URL must be defined"**
→ Vérifier `.env` et la connection string PostgreSQL

**Erreur : "extension vector does not exist"**
→ Exécuter `CREATE EXTENSION vector;` dans Supabase SQL Editor

**Images pas uploadées**
→ Vérifier que le bucket `player-images` existe et est public (Supabase Dashboard → Storage)

**Recherche lente**
→ Créer l'index IVFFlat après avoir ~100+ embeddings
