# Portfolio — Jehu (Modélisation 3D Paramétrique & Cybersécurité)

Portfolio personnel interactif de **Jehu**, jeune designer 3D autodidacte avec **4 à 5 ans d'expérience** en modélisation 3D, un niveau intermédiaire en **modélisation 3D paramétrique**, ainsi que les bases en **Blender**, **C++** et **cybersécurité**.

Le site est entièrement contenu dans un seul fichier HTML autonome (`portfolio.html` / `index.html`), ce qui le rend simple à exécuter localement et à héberger gratuitement sur **GitHub Pages**.

---

## ✨ Fonctionnalités principales

- **Présentation & Compétences filtrables** : Parcours autodidacte, niveaux de maîtrise et filtres interactifs (*3D & Blender*, *Cybersécurité*, *C++ & Web*).
- **Studio 3D Paramétrique (Three.js / WebGL)** :
  - 3 modèles interactifs : *Engrenage Paramétrique*, *Nœud Torique Géodésique* et *Polyèdre à Facettes*.
  - Variable paramétrique **`N`** modifiable en temps réel via un curseur.
  - Contrôle à la souris / au doigt (cliquer-glisser), mode **Wireframe** et **Auto-rotation**.
  - Repli automatique sur un rendu **Canvas 2D** si WebGL n'est pas disponible.
- **Certifications & Badges** : Mise en avant du badge **Cisco Networking Academy — Introduction to Cybersecurity** (avec icône de secours automatique si l'image locale est absente).
- **Double mode (Visiteur & Admin)** :
  - **Mode Visiteur (par défaut)** : version publique en lecture seule.
  - **Mode Admin (masqué)** : déverrouillable via le bouton discret en pied de page ou `?admin=true` (gère les badges et le coffre-fort local).
- **Coffre-fort local (`localStorage`)** : Sauvegarde automatique des réglages 3D et des badges, avec **Export / Import JSON** et réinitialisation.
- **Design & Accessibilité** : Palette sombre unie sans dégradés, typographies *Bricolage Grotesque*, *Instrument Sans* et *JetBrains Mono*, navigation active au défilement (*Scroll Spy*), support clavier (`focus-visible`, touche `Échap`) et respect de `prefers-reduced-motion`.

---

## 📁 Structure recommandée pour GitHub

```text
mon-portfolio/
├── index.html                        # Fichier portfolio.html renommé pour GitHub Pages
├── introduction-to-cybersecurity.png # Image du badge Cisco (optionnelle mais recommandée)
└── README.md                         # Ce fichier de présentation
```

---

## 🚀 Déploiement rapide sur GitHub Pages

1. Renommez `portfolio.html` en **`index.html`**.
2. Placez `index.html`, `README.md` et votre image `introduction-to-cybersecurity.png` dans votre dépôt GitHub public.
3. Allez dans **Settings > Pages**.
4. Sous **Build and deployment > Branch**, choisissez **`main`** et **`/ (root)`**, puis cliquez sur **Save**.

Votre portfolio sera ensuite accessible en ligne à l'adresse :
`https://<votre-pseudo>.github.io/<nom-du-depot>/`

---

## 🛠️ Personnalisation

- **Adresse e-mail** : Remplacez `jehu.3d.sec@example.com` dans `index.html` par votre vraie adresse de contact.
- **Badges & réglages 3D** : Utilisez le bouton **Exporter JSON** du coffre-fort local (en mode Admin) pour conserver une sauvegarde externe de vos ajouts.

---

## 🔒 Note de cybersécurité

Ce portfolio étant un site statique hébergé sans serveur, le verrouillage du **Mode Admin** par mot de passe est une protection **côté client uniquement** (pratique pour masquer les outils d'édition aux visiteurs, mais le code source reste visible sur un dépôt public). Ne placez jamais de mots de passe réels, de clés API ou de données sensibles dans le fichier HTML ou dans un dépôt public.

---

## 👤 Auteur

**Jehu** — Designer 3D autodidacte (Paramétrique & Blender) • Bases C++ & Cybersécurité.