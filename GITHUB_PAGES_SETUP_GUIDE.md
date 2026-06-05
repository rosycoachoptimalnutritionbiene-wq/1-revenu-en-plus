# 🚀 GUIDE DÉPLOIEMENT GITHUB PAGES
## Mettre vos tunnels en ligne en 15 minutes

**Plateforme:** GitHub Pages (gratuit)  
**Durée:** 15-20 minutes  
**Coût:** 0€  
**Résultat:** tunnels.votre-domaine.com ou votre-github.github.io  

---

## 1. PRÉREQUIS

✅ **Avoir:**
- Compte GitHub (gratuit): https://github.com
- 3 fichiers HTML à déployer
- Un peu de temps

---

## 2. CRÉER REPO GITHUB

### Étape 1: Créer compte GitHub (si nécessaire)

1. Aller à **github.com**
2. Cliquer **"Sign up"**
3. Email, username, password
4. Vérifier email
5. **Login**

✅ **Vous êtes maintenant connecté**

---

### Étape 2: Créer repository

1. Cliquer logo GitHub (haut-gauche)
2. Menu: **Your repositories**
3. Cliquer **"New"** (vert)
4. Remplir:
   - **Repository name:** `1-revenu-en-plus` (sans espaces)
   - **Description:** "Tunnels 1 Revenu en + | Partenaires & Clients"
   - **Public** (important pour GitHub Pages)
   - **Initialize with README** ✓

5. Cliquer **"Create repository"**

✅ **Repository créé à:** `github.com/votre-username/1-revenu-en-plus`

---

## 3. UPLOADER LES FICHIERS HTML

### Option A: Via Interface GitHub (Plus simple)

1. **Aller** dans votre nouveau repo
2. Cliquer **"Add file"** → **"Upload files"**
3. **Drag & drop** ou **cliquer** pour ajouter:
   - `TUNNEL_1_1_REVENU_EN_PLUS_FINAL.html`
   - `TUNNEL_2_SANTE_POUR_TOUS_FINAL.html`
   - `CRM_PARTENAIRES_CLIENTS.html`

4. Écrire message de commit: "Add final tunnels & CRM"
5. Cliquer **"Commit changes"**

✅ **Fichiers uploadés**

---

### Option B: Via Git (Terminal — Plus puissant)

**Si vous connaissez Git:**

```bash
# Cloner le repo
git clone https://github.com/YOUR_USERNAME/1-revenu-en-plus.git
cd 1-revenu-en-plus

# Ajouter fichiers
cp /path/to/TUNNEL_1_1_REVENU_EN_PLUS_FINAL.html .
cp /path/to/TUNNEL_2_SANTE_POUR_TOUS_FINAL.html .
cp /path/to/CRM_PARTENAIRES_CLIENTS.html .

# Commit & push
git add .
git commit -m "Add final tunnels & CRM"
git push origin main
```

✅ **Fichiers uploadés via Git**

---

## 4. ACTIVER GITHUB PAGES

### Étape 1: Paramètres

1. **Repo page** → Menu **Settings** (haut-droit)
2. Sidebar gauche: **Pages**
3. Sous "Build and deployment":
   - **Source:** "Deploy from a branch"
   - **Branch:** `main` / `/root`

4. Cliquer **"Save"**

✅ **GitHub Pages activé**

---

### Étape 2: Obtenir URL

Après 1-2 minutes, vous verrez:

```
Your site is live at:
https://YOUR_USERNAME.github.io/1-revenu-en-plus/
```

📋 **Copier cette URL**

---

## 5. TESTER LES TUNNELS

### Test 1: Tunnel 1 (Partenaires)

**URL:** `https://YOUR_USERNAME.github.io/1-revenu-en-plus/TUNNEL_1_1_REVENU_EN_PLUS_FINAL.html`

Tester:
- [ ] Page 1 charge (optin visible)
- [ ] Formulaire fonctionne
- [ ] Bouton "Page 2" marche
- [ ] Page 2 affiche présentation
- [ ] Bouton "Page 3" marche
- [ ] Page 3 affiche candidature + paiement
- [ ] localStorage fonctionne (données sauvegardées)

---

### Test 2: Tunnel 2 (Clients)

**URL:** `https://YOUR_USERNAME.github.io/1-revenu-en-plus/TUNNEL_2_SANTE_POUR_TOUS_FINAL.html`

Tester:
- [ ] Page 1 charge (optin visible)
- [ ] Formulaire fonctionne
- [ ] Bouton "Page 2" marche
- [ ] Page 2 affiche Pack 360°
- [ ] Bouton "Page 3" marche
- [ ] Page 3 affiche paiement
- [ ] localStorage fonctionne

---

### Test 3: CRM

**URL:** `https://YOUR_USERNAME.github.io/1-revenu-en-plus/CRM_PARTENAIRES_CLIENTS.html`

Tester:
- [ ] Dashboard charge
- [ ] Onglets changent
- [ ] Formulaire "Ajouter Partenaire" fonctionne
- [ ] Tableau partenaires se remplit
- [ ] Export CSV fonctionne
- [ ] localStorage persiste données

---

## 6. CRÉER PAGE D'ACCUEIL (INDEX)

Pour avoir une page principale qui liste les tunnels:

### Créer `index.html`

1. **Repo** → **Add file** → **Create new file**
2. Nom: `index.html`
3. Contenu:

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>1 Revenu en + | Plateforme Complète</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; background: linear-gradient(135deg, #6f3fa4 0%, #1a472a 100%); color: #333; }
        
        .container { max-width: 1000px; margin: 0 auto; padding: 3rem 1rem; }
        
        header { text-align: center; color: white; margin-bottom: 3rem; }
        header h1 { font-size: 40px; margin-bottom: 0.5rem; font-weight: 800; }
        header p { font-size: 18px; opacity: 0.95; }
        
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; margin-bottom: 3rem; }
        
        .card { background: white; padding: 2.5rem; border-radius: 12px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); transition: all 0.3s; }
        .card:hover { transform: translateY(-5px); box-shadow: 0 15px 40px rgba(0,0,0,0.3); }
        
        .card-icon { font-size: 48px; margin-bottom: 1rem; }
        .card h2 { color: #333; margin-bottom: 1rem; font-size: 22px; }
        .card p { color: #666; margin-bottom: 1.5rem; font-size: 14px; }
        
        .btn { display: inline-block; padding: 1rem 2rem; background: linear-gradient(135deg, #6f3fa4 0%, #8b5fbf 100%); color: white; text-decoration: none; border-radius: 8px; font-weight: 700; transition: all 0.3s; }
        .btn:hover { transform: scale(1.05); }
        
        .btn.green { background: linear-gradient(135deg, #1a472a 0%, #2d6a4f 100%); }
        
        .btn.purple { background: linear-gradient(135deg, #6f3fa4 0%, #8b5fbf 100%); }
        
        footer { text-align: center; color: white; padding: 2rem 0; opacity: 0.8; }
        
        @media (max-width: 600px) {
            header h1 { font-size: 28px; }
            .grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🌟 1 Revenu en +</h1>
            <p>Plateforme Entrepreneuriale Complète — Sortez de la solitude, générez +1000€/mois</p>
        </header>

        <div class="grid">
            <!-- CARD 1: TUNNEL PARTENAIRES -->
            <div class="card">
                <div class="card-icon">🚀</div>
                <h2>Tunnel Partenaires</h2>
                <p>Recrutez les professionnels du bien-être. Adresse solitude entrepreneuriale, crée communauté fiable.</p>
                <a href="TUNNEL_1_1_REVENU_EN_PLUS_FINAL.html" class="btn purple">Accéder au Tunnel</a>
            </div>

            <!-- CARD 2: TUNNEL CLIENTS -->
            <div class="card">
                <div class="card-icon">🌿</div>
                <h2>Tunnel Clients</h2>
                <p>Vendez le Pack 360° (Nutrition + Prestation + Accompagnement). Transformation globale garantie.</p>
                <a href="TUNNEL_2_SANTE_POUR_TOUS_FINAL.html" class="btn green">Accéder au Tunnel</a>
            </div>

            <!-- CARD 3: CRM -->
            <div class="card">
                <div class="card-icon">📊</div>
                <h2>CRM Partenaires & Clients</h2>
                <p>Gérez vos partenaires et clients. Tracking complet, exports CSV, statistiques en temps réel.</p>
                <a href="CRM_PARTENAIRES_CLIENTS.html" class="btn purple">Accéder au CRM</a>
            </div>
        </div>

        <!-- STATS -->
        <div style="background: rgba(255,255,255,0.1); padding: 2rem; border-radius: 12px; color: white; text-align: center; margin: 3rem 0;">
            <h3 style="margin-bottom: 1.5rem; font-size: 24px;">📈 Votre Potentiel</h3>
            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 2rem;">
                <div>
                    <div style="font-size: 32px; font-weight: 800;">50+</div>
                    <div style="opacity: 0.8;">Optins/jour</div>
                </div>
                <div>
                    <div style="font-size: 32px; font-weight: 800;">15+</div>
                    <div style="opacity: 0.8;">Candidatures/jour</div>
                </div>
                <div>
                    <div style="font-size: 32px; font-weight: 800;">16+</div>
                    <div style="opacity: 0.8;">Achats clients/jour</div>
                </div>
                <div>
                    <div style="font-size: 32px; font-weight: 800;">540k€</div>
                    <div style="opacity: 0.8;">Revenus/mois (M3)</div>
                </div>
            </div>
        </div>

        <!-- CTA -->
        <div style="background: white; padding: 2.5rem; border-radius: 12px; text-align: center; box-shadow: 0 10px 30px rgba(0,0,0,0.2);">
            <h3 style="color: #333; margin-bottom: 1rem; font-size: 20px;">🎯 Prêt à lancer?</h3>
            <p style="color: #666; margin-bottom: 1.5rem;">Commencez par le Tunnel Partenaires pour recruter votre équipe.</p>
            <a href="TUNNEL_1_1_REVENU_EN_PLUS_FINAL.html" class="btn purple">Commencer Maintenant</a>
        </div>

        <footer>
            <p>© 2026 Coach Rosy — 1 Revenu en+</p>
            <p>Plateforme entrepreneuriale — Tous droits réservés</p>
        </footer>
    </div>
</body>
</html>
```

4. Cliquer **"Commit changes"**

✅ **Page d'accueil créée**

---

## 7. UTILISER UN DOMAINE PERSONNALISÉ (Optionnel)

**Si vous avez votre propre domaine (ex: revenu-en-plus.com):**

### Étape 1: Configurer DNS

1. **Repo** → **Settings** → **Pages**
2. Sous "Custom domain": Entrer `revenu-en-plus.com`
3. Cliquer **"Save"**

### Étape 2: Configurer chez votre registrar

Chez GoDaddy, OVH, etc.:

**Ajouter records DNS:**

```
Type: A
Name: @
Value: 185.199.108.153
Priorité: 1

Type: A
Name: @
Value: 185.199.109.153
Priorité: 2

Type: A
Name: @
Value: 185.199.110.153
Priorité: 3

Type: A
Name: @
Value: 185.199.111.153
Priorité: 4
```

**OU (si votre registrar supporte CNAME):**

```
Type: CNAME
Name: www
Value: votre-username.github.io
```

4. Attendre 10-30 minutes pour propagation DNS
5. Vérifier: `revenu-en-plus.com` → Devrait afficher votre site

✅ **Domaine personnalisé actif**

---

## 8. AJOUTER HTTPS (Certificat Gratuit)

GitHub Pages active automatiquement HTTPS pour:
- `votre-username.github.io`
- Votre domaine personnalisé

✅ **HTTPS/SSL gratuit & automatique**

---

## 9. METTRE À JOUR LES FICHIERS

### Modifier un fichier (ex: TUNNEL_1)

1. **Repo** → Cliquer fichier `TUNNEL_1_1_REVENU_EN_PLUS_FINAL.html`
2. Cliquer **"Edit"** (icône crayon)
3. Modifier code
4. Cliquer **"Commit changes"**
5. Rafraîchir votre site (Ctrl+Shift+R)

✅ **Changements appliqués**

---

## 10. CRÉER FICHIER README (Documentation)

1. **Repo** → Cliquer **"README.md"**
2. Cliquer **"Edit"**
3. Ajouter:

```markdown
# 1 Revenu en +
## Plateforme Entrepreneuriale Complète

Sortez de la solitude entrepreneuriale. Générez +1000€/mois avec une communauté fiable.

### 🌟 Tunnels

- **[Tunnel Partenaires](TUNNEL_1_1_REVENU_EN_PLUS_FINAL.html)** — Recruter les pro du bien-être
- **[Tunnel Clients](TUNNEL_2_SANTE_POUR_TOUS_FINAL.html)** — Vendre le Pack 360°
- **[CRM](CRM_PARTENAIRES_CLIENTS.html)** — Gérer partenaires & clients

### 📊 KPI Objectif (M3)
- 300+ partenaires actifs
- 1000+ clients complétés
- 540k€ revenus/mois
- 60%+ retention partenaires
- 50%+ récurrence clients

### 🚀 Démarrer
1. Cliquer Tunnel Partenaires
2. Remplir candidature
3. Recevoir appel diagnostic
4. Accéder Pack 360° complet
5. Générer revenus!

### 📧 Support
- Email: [Votre email]
- WhatsApp: [Votre numéro]

---

© 2026 Coach Rosy — 1 Revenu en+
```

4. Cliquer **"Commit changes"**

✅ **README créé**

---

## 11. MONITORER TRAFFIQUE (Analytics)

### Google Analytics (Gratuit)

1. Aller à **analytics.google.com**
2. Créer compte Google Analytics
3. Créer propriété: "1 Revenu en+"
4. Copier **Tracking ID** (GA-XXXX)
5. Ajouter à chaque fichier HTML (avant `</head>`):

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA-XXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA-XXXXXXXX');
</script>
```

6. Commit changes
7. Attendre 24h pour voir statistiques

**Vous verrez:**
- Visiteurs par jour
- Taux de conversion par tunnel
- Temps moyen sur page
- Pays/Villes des visiteurs
- Devices utilisés

---

## 12. SHAREABLES URLs

Une fois live, vous pouvez partager:

**Pour partenaires:**
```
https://votre-github.github.io/1-revenu-en-plus/TUNNEL_1_1_REVENU_EN_PLUS_FINAL.html
```

**Pour clients:**
```
https://votre-github.github.io/1-revenu-en-plus/TUNNEL_2_SANTE_POUR_TOUS_FINAL.html
```

**Pour équipe (CRM):**
```
https://votre-github.github.io/1-revenu-en-plus/CRM_PARTENAIRES_CLIENTS.html
```

**Pour accueil:**
```
https://votre-github.github.io/1-revenu-en-plus/
```

---

## 13. BRANDING URLS (Raccourcir)

Pour des URLs plus sexy, utiliser un shortener gratuit:

1. **Aller** bitly.com
2. Coller URL longue
3. Copier URL courte (ex: `bit.ly/1-revenu-en-plus`)
4. Partager URL courte sur WhatsApp, Instagram, etc.

---

## 14. BACKUP REPO

### Télécharger votre repo

```bash
git clone https://github.com/YOUR_USERNAME/1-revenu-en-plus.git
# Sauvegarde complète sur votre ordinateur
```

---

## 15. TROUBLESHOOTING

### Pages ne charge pas?

**Solution:**
- [ ] Vérifier dossier `Settings` → `Pages` → Branch activée
- [ ] Attendre 2-3 minutes après upload
- [ ] Rafraîchir (Ctrl+Shift+R)
- [ ] Vérifier nom fichier exact (casse sensible)

---

### Fichiers n'apparaissent pas?

**Solution:**
- [ ] Vérifier fichiers uploadés (Settings → Code)
- [ ] Vérifier extension `.html` correcte
- [ ] Re-uploader fichier
- [ ] Attendre 1 minute

---

### localStorage ne fonctionne pas?

**Solution:**
- Vérifier navigateur supporte localStorage (Chrome, Firefox, Safari tous OK)
- Vérifier pas de navigation privée (localStorage désactivé)
- Ouvrir DevTools (F12) → Console → `localStorage.getItem('test')`

---

## 16. CHECKLIST FINALE

- [ ] Compte GitHub créé
- [ ] Repository créé (public)
- [ ] Fichiers uploadés (3 HTML)
- [ ] GitHub Pages activé
- [ ] URL générée (votre-github.github.io/...)
- [ ] Tunnels testés (Pages 1/2/3)
- [ ] CRM testé (localStorage)
- [ ] index.html créé
- [ ] README.md complété
- [ ] Google Analytics configuré (optionnel)
- [ ] Domaine personnalisé configuré (optionnel)
- [ ] HTTPS fonctionne ✅
- [ ] Prêt LANCEMENT 🚀

---

## 17. RESSOURCES

**GitHub Help:** https://docs.github.com/en/pages  
**GitHub Pages:** https://pages.github.com  
**Bitly (shortening):** https://bitly.com  
**Google Analytics:** https://analytics.google.com  

---

**✅ GITHUB PAGES SETUP COMPLET — SITE LIVE!**

*Deployed: [Date]*  
*URL: [Votre URL]*  
*Statut: ONLINE ✅*

---

## COMMANDES TERMINAL BONUS

**Cloner repository:**
```bash
git clone https://github.com/YOUR_USERNAME/1-revenu-en-plus.git
cd 1-revenu-en-plus
```

**Ajouter fichiers & commit:**
```bash
git add .
git commit -m "Update tunnels & CRM"
git push origin main
```

**Voir status:**
```bash
git status
```

**Pull dernières versions:**
```bash
git pull origin main
```
