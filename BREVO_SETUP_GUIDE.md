# 📧 GUIDE D'INTÉGRATION BREVO
## Automation Emails & SMS — "1 Revenu en +"

**Date:** Juin 2026  
**Plateforme:** Brevo.com  
**Durée setup:** 30-45 minutes  
**Complément:** CDC v2.0 + Tunnels HTML  

---

## 1. SETUP INITIAL BREVO

### Étape 1: Créer Compte Brevo

1. Aller à **brevo.com**
2. Cliquer **"S'inscrire gratuitement"**
3. Remplir:
   - Email: `rosycoachoptimalnutritionbiene@gmail.com` (ou votre email pro)
   - Mot de passe: (sécurisé)
   - Accepter conditions

4. Vérifier email de confirmation
5. **Login** à votre compte

✅ **Résultat:** Tableau de bord Brevo accessible

---

### Étape 2: Configurer Informations Entreprise

1. Menu: **Paramètres** → **Informations sur l'entreprise**
2. Compléter:
   - **Nom entreprise:** "Coach Rosy — 1 Revenu en +"
   - **Adresse:** Petit-Bourg, Guadeloupe
   - **Téléphone:** [Votre numéro]
   - **Secteur:** Formation / Entrepreneuriat
   - **Pays:** France (Guadeloupe)

3. Valider

✅ **Résultat:** Profil entreprise configuré

---

### Étape 3: Vérifier Domaine Email

1. Menu: **Paramètres** → **Domaines de sender**
2. Cliquer **"Ajouter domaine"**
3. Entrer domaine: `coach-rosy.com` (ou votre domaine)
   - Si pas de domaine, utiliser: `brevo.com` (par défaut)

4. Vérifier DNS (si domaine personnel)
5. Attendre confirmation

✅ **Résultat:** Emails envoyés depuis votre domaine

---

## 2. CRÉER LISTES DE CONTACTS

### Segment 1: PARTENAIRES CANDIDATS

**Menu:** Contacts → Listes

1. Cliquer **"Créer une liste"**
2. Nommer: `Partenaires - Candidats`
3. Description: "Candidats au programme 1 Revenu en+ (Tunnel 1)"
4. Options:
   - Visible: OUI
   - Double opt-in: NON (on valide manuellement)

5. Sauvegarder

**Champs personnalisés à ajouter:**
- Prénom (text)
- Nom (text)
- Email (email)
- Téléphone (phone)
- Profession (select: Masseur, Coach, Esthéticien, Barbier, Autre)
- Ville (text)
- Option (select: Avec projet / Sans projet)
- Statut_Candidature (select: pending / contacted / converted)
- Date_Candidature (date)

✅ **Résultat:** Liste partenaires créée avec champs

---

### Segment 2: PARTENAIRES ACTIFS

1. Cliquer **"Créer une liste"**
2. Nommer: `Partenaires - Actifs`
3. Description: "Partenaires ayant complété onboarding"
4. Sauvegarder

**Même champs que Segment 1**

---

### Segment 3: CLIENTS ONBOARDING

1. Cliquer **"Créer une liste"**
2. Nommer: `Clients - Onboarding (J0-J30)`
3. Description: "Clients dans leur 30j de programme"
4. Sauvegarder

**Champs à ajouter:**
- Prénom (text)
- Nom (text)
- Email (email)
- Téléphone (phone)
- Pack (text: "360° Santé pour Tous")
- Montant (number)
- Mode_Paiement (select: 1x / 2x / 3x)
- Statut_Commande (select: pending / paid / in-progress / completed)
- Date_Achat (date)
- Jour_Programme (number: 0-30)
- Objectif (text)

---

### Segment 4: CLIENTS COMPLÉTÉS

1. Cliquer **"Créer une liste"**
2. Nommer: `Clients - Complétés (Récurrence)`
3. Description: "Clients ayant fini 30j + offre récurrence"
4. Sauvegarder

**Même champs que Segment 3**

---

## 3. CRÉER SEQUENCES EMAIL AUTOMATIQUES

### Sequence 1: "Partenaires - Bienvenue & Onboarding"

**Menu:** Automation → Campagnes d'automation

#### Trigger: Contact ajouté à liste "Partenaires - Candidats"

```
WORKFLOW:
├─ Day 0 @ 10h: Email "Bienvenue Partenaire"
├─ Day 1 @ 9h: Email "Voici votre Pack 360°"
├─ Day 3 @ 14h: Email "Cas d'usage: Sophie génère 620€"
├─ Day 5 @ 10h: Email "Appel diagnostic [date/heure]"
├─ Day 7 @ 9h: Email "Accès Communauté partenaires"
├─ Day 14 @ 10h: Email "Où en êtes-vous? Check-in"
├─ Day 21 @ 10h: Email "Inspiration: Vous n'êtes pas seul(e)"
└─ Day 30 @ 9h: Email "Résultats 30j + suite"
```

#### Step 1: Email Day 0

**Sujet:** "🌟 Bienvenue [FIRSTNAME]! Voici votre opportunité 1 Revenu en+"

**Contenu (HTML):**

```html
Bonjour [FIRSTNAME],

Bienvenue dans le réseau "1 Revenu en+".

Nous avons reçu votre candidature et nous sommes RAVIS 🎉

Voici ce qui se passe maintenant:

✅ JOUR 1-3: Vous recevrez
- Les 5 revenus possibles (votre bonus gratuit)
- Accès au Pack 360° complet
- Vue d'ensemble de la formation

✅ JOUR 5: Appel diagnostic personnel
Nous appelons [votre date/heure] pour discuter votre situation spécifique.

✅ JOUR 7: Accès communauté
Rejoignez notre groupe WhatsApp de 200+ partenaires fiables.

👇 PROCHAINE ÉTAPE:
[BUTTON] Accéder au Pack 360° Now

Vous avez des questions? Répondez à cet email directement.

À très vite,
Coach Rosy & Équipe 1 Revenu en+

P.S: "Je me sentais seul(e) avec mon activité. Aujourd'hui j'ai une communauté de partenaires fiables." — Sophie, Guadeloupe
```

#### Step 2-8: Cloner et adapter

Pour Day 1, Day 3, etc.: **Cloner le step** et adapter sujet + contenu.

**Sauvegarder automatisation**

---

### Sequence 2: "Clients - Onboarding 30j"

**Trigger:** Contact ajouté à liste "Clients - Onboarding"

```
WORKFLOW:
├─ Day 0 @ 10h: Email "Bienvenue! Voici votre Pack"
├─ Day 1 @ 9h: Email "Comment débuter (3 étapes)"
├─ Day 3 @ 14h: SMS "Ça va? Question rapide"
├─ Day 7 @ 9h: Email "Bilan jour 7 + ajustements"
├─ Day 14 @ 10h: Email "Mi-parcours — Vous brillez!"
├─ Day 21 @ 9h: Email "Dernière semaine — Sprint final"
├─ Day 30 @ 10h: Email "Félicitations! Et après?"
└─ Day 45 @ 9h: Email "Comment va votre récurrence?"
```

#### Step 1: Email Day 0

**Sujet:** "🌿 Bienvenue [FIRSTNAME]! Votre transformation commence"

**Contenu:**

```html
Bonjour [FIRSTNAME],

MERCI d'avoir choisi le Pack Santé 360°! 🎉

Votre transformation commence maintenant.

VOICI CE QUE VOUS RECEVEZ:

📦 Pack Complet (360€):
✅ Nutrition & Santé (160€) — Programme 30j
✅ Soin Spécialisé (100€) — [Massage / Esthétique / Coaching / Votre expertise]
✅ Accompagnement Structuré (100€) — Suivi personnalisé + communauté

JOUR 1 (DEMAIN):
Vous recevrez par SMS le lien de téléchargement complet.

JOUR 3:
Premier bilan — On vous pose une question: "Comment ça va?"

JOUR 7:
Bilan jour 7 + ajustements si besoin

JOUR 30:
Félicitations! Mesure des résultats + offre pour continuer ensemble

👇 COMMENCEZ MAINTENANT:
[BUTTON] Télécharger mon Pack Complet

Besoin d'aide? Répondez à cet email — nous sommes là pour vous 24/7.

Avec vous pour la transformation,
Coach Rosy & Équipe Santé pour Tous

P.S: "Pour la première fois, quelqu'un m'accompagne VRAIMENT. Les résultats sont là." — Marie, Guadeloupe
```

#### Steps restants: Cloner et adapter (Day 1, 3, 7, 14, 21, 30, 45)

---

## 4. CRÉER SEQUENCES SMS AUTOMATIQUES

**Menu:** Automation → SMS Campaigns

### SMS 1: Partenaire - Jour 0

**Trigger:** Contact ajouté à liste "Partenaires - Candidats"

**Timing:** Day 0, 11h

**Message (160 caractères max):**

```
👋 Bienvenue [FIRSTNAME]! 

Nous avons reçu votre candidature pour "1 Revenu en+".

Vous recevrez par email vos documents + appel diagnostic jour 5.

Questions? Appelez nous.
```

---

### SMS 2: Partenaire - Jour 5

**Trigger:** MÊME liste

**Timing:** Day 5, 10h

**Message:**

```
📞 APPEL DIAGNOSTIC AUJOURD'HUI!

Nous appelons [FIRSTNAME] à [HEURE].

Pas dispo? Répondez ICI avec votre numéro.

À tout de suite!
```

---

### SMS 3: Client - Jour 1

**Trigger:** Contact ajouté à liste "Clients - Onboarding"

**Timing:** Day 1, 8h

**Message:**

```
🌟 [FIRSTNAME], c'est parti!

Téléchargez votre Pack Santé 360°:
[SHORT_LINK]

Comment vous vous sentez? Répondez YES ou écrivez-nous.

À bientôt! 🌿
```

---

### SMS 4: Client - Jour 7

**Trigger:** MÊME liste

**Timing:** Day 7, 19h

**Message:**

```
📊 JOUR 7 CHECK-IN!

[FIRSTNAME], comment ça se passe?

Visible des résultats? Difficultés? Partage tes impressions.

On est là pour ajuster. 💪
```

---

### SMS 5: Client - Jour 30

**Trigger:** MÊME liste (si statut = "in-progress")

**Timing:** Day 30, 9h

**Message:**

```
🎉 BRAVO [FIRSTNAME]!

Vous avez complété 30 jours! 

Mesure vos résultats + continuez ensemble?

[SHORT_LINK_RECURRENCE]

Vous méritez cette victoire 💚
```

---

## 5. CRÉER FORMULAIRES DE CAPTURE

**Menu:** Formulaires → Créer formulaire

### Formulaire 1: "Candidature Partenaire" (à intégrer dans Tunnel 1, Page 3)

**Champs:**
- Nom (required)
- Email (required)
- Téléphone (required)
- Profession (select, required)
- Ville (required)
- Motivation (textarea)
- CGU (checkbox, required)

**Action post-submit:**
- Ajouter contact à liste: "Partenaires - Candidats"
- Envoyer confirmation email
- Message de remerciement

**Lien formulaire:** [À copier-coller dans Tunnel 1, Page 3]

---

### Formulaire 2: "Commande Client" (à intégrer dans Tunnel 2, Page 3)

**Champs:**
- Nom (required)
- Email (required)
- Téléphone (required)
- Mode paiement (radio: 1x/2x/3x, required)
- Notes (textarea)
- CGU (checkbox, required)

**Action post-submit:**
- Ajouter contact à liste: "Clients - Onboarding (J0-J30)"
- Envoyer confirmation email
- Déclencher automation "Onboarding 30j"

---

## 6. INTÉGRER BREVO AVEC TUNNELS HTML

### Intégration Option 1: Webhook (Recommandé)

**Étape 1:** Menu Brevo → **Paramètres** → **Webhooks**

1. Créer Webhook pour "Contact ajouté"
2. URL: `https://votre-api-brevo.com/add-contact` (ou votre endpoint)
3. Tester webhook

**Étape 2:** Dans Tunnel 1/2 (Page 3), ajouter après submitCandidacy():

```javascript
// Après localStorage.setItem...
fetch('https://api.brevo.com/v3/contacts', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'api-key': 'YOUR_BREVO_API_KEY' // À générer dans Brevo
  },
  body: JSON.stringify({
    email: email,
    firstname: firstName,
    lastname: lastName,
    phone: whatsapp,
    attributes: {
      PROFESSION: profession,
      VILLE: city,
      OPTION: option,
      STATUS: 'pending'
    },
    listIds: [ID_LIST_PARTENAIRES] // À trouver dans Brevo
  })
});
```

---

### Intégration Option 2: Zapier (Plus simple)

1. Aller à **zapier.com**
2. Créer Zap: "Trigger: Webhook" → "Action: Brevo - Ajouter contact"
3. Connecter Brevo (autoriser Zapier)
4. Mapper champs:
   - Email → Email
   - Prénom → Firstname
   - Téléphone → Phone
   - Profession → Custom field
   - etc.

5. Tester
6. Activer Zap
7. Copier URL Webhook Zapier dans Tunnel HTML

**Code à ajouter dans Tunnel (après submit):**

```javascript
const zapierUrl = 'https://hooks.zapier.com/hooks/catch/VOTRE_ID/...';

fetch(zapierUrl, {
  method: 'POST',
  body: JSON.stringify({
    firstName: firstName,
    email: email,
    phone: whatsapp,
    profession: profession,
    city: city,
    option: option
  })
});
```

---

## 7. CRÉER SEGMENTS DYNAMIQUES

**Menu:** Contacts → Segments

### Segment: "Partenaires en Retard" (Day 7+, pas converti)

**Condition:**
- Liste = "Partenaires - Candidats"
- Date_Candidature < aujourd'hui - 7 jours
- Statut_Candidature = "pending"

**Action automatique:**
- Email: "On a oublié?" + relance
- SMS: Rappel

---

### Segment: "Clients Jour 15" (À mi-parcours)

**Condition:**
- Liste = "Clients - Onboarding"
- Jour_Programme = 15

**Action automatique:**
- Email: "Mi-parcours — vous brillez!"
- SMS: "Partagez photos avant/après?"

---

## 8. ANALYSER & OPTIMISER

### Dashboard Brevo

**Menu:** Analytics → Email / SMS

**Métriques à suivre:**

```
EMAILS:
├─ Taux d'ouverture (cible: >30%)
├─ Taux de clic (cible: >5%)
├─ Taux de bounce (cible: <2%)
└─ Taux de désabonnement (cible: <0.5%)

SMS:
├─ Taux de livraison (cible: >95%)
├─ Taux d'engagement (réponses)
└─ ROI ($ / SMS envoyé)
```

**Tests A/B (tous les mois):**
- Sujet email (2 versions)
- Heure d'envoi (matin vs soir)
- Contenu SMS (long vs court)

---

## 9. CONFIGURATION SMS (Français/Guadeloupe)

**Menu:** Paramètres → SMS → Configuration

1. **Numéro émetteur:** +590 (Guadeloupe) ou votre numéro
2. **Plan SMS:** Souscrire à un crédit SMS (ex: 1000 SMS = 50€)
3. **Limite par jour:** Pas de limite recommandée
4. **Opt-in:** SMS = opt-in requis (légal en Europe)

---

## 10. TESTER AVANT LANCEMENT

### Checklist Test

- [ ] **Email Day 0** — Tester envoi (vérifier HTML, liens)
- [ ] **Email Day 3** — Vérifier timing (3j après)
- [ ] **Email Day 30** — Vérifier CTA récurrence
- [ ] **SMS Day 1** — Tester envoi SMS (à vous-même)
- [ ] **SMS Day 7** — Tester contenu court
- [ ] **Webhook/Zapier** — Envoyer test depuis Tunnel → Vérifier contact créé Brevo
- [ ] **Segment "Partenaires en Retard"** — Vérifier contacts filtrés
- [ ] **Listes** — Vérifier contacts ajoutés correctement

---

## 11. LANCER LE JOUR 1

**Checklist lancement:**

- [ ] Brevo account actif + vérifié
- [ ] 4 listes créées
- [ ] 2 sequences email créées + testées
- [ ] 5 SMS templates créés + testés
- [ ] Zapier/Webhook connecté aux Tunnels
- [ ] Formulaires Brevo intégrés
- [ ] Domaine email configuré
- [ ] Test complet: Tunnel → Brevo → Email/SMS

**Monitoring Day 1:**
- Vérifier contactes ajoutés à Brevo
- Vérifier emails envoyés
- Vérifier SMS envoyés
- Vérifier taux d'ouverture des emails

---

## 12. RESSOURCES & SUPPORT

**Documentation Brevo:** https://help.brevo.com/  
**API Brevo:** https://developers.brevo.com/  
**Support Brevo:** support@brevo.com  

**Pour questions spécifiques à ce setup:**
- 📧 [Votre email]
- 💬 WhatsApp: [Votre numéro]

---

## 13. CHECKLIST FINALE

- [ ] Compte Brevo créé
- [ ] 4 listes contacts créées
- [ ] 2 sequences email créées + testées
- [ ] 5 SMS templates créés + testées
- [ ] Formulaires créés + intégrés
- [ ] Zapier/Webhook testé
- [ ] Test end-to-end: Tunnel → Email/SMS
- [ ] Monitoring setup (Analytics)
- [ ] Support contact configuré
- [ ] Prêt pour LANCEMENT! 🚀

---

**✅ BREVO SETUP COMPLET — GO LIVE!**

*Setup le: [Date]*  
*Par: Coach Rosy*  
*Statut: OPERATIONNEL*
