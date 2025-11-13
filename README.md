# Single Price Grid Component

Un petit projet front-end permettant de construire une **carte d’abonnement** moderne et responsive.  
Ce projet suit un **Style Guide** précis pour apprendre à appliquer une charte graphique en HTML/CSS.

---

## Objectif

Créer une interface simple qui présente :
- Une section d’en-tête (titre et description)
- Une offre d’abonnement (prix + bouton)
- Une section "Why Us" (avantages)

---

## Style Guide Appliqué

| Élément | Valeur |
|----------|--------|
| **Font** | Arial, sans-serif |
| **Taille du texte** | 16px (par défaut) |
| **Couleurs principales** | #1eb8a8, #43d6c7, hsl(71,73%,54%),
| **Couleur hover bouton** | #b3df2f |
| **Fond de page** | #eaf3f7 |
| **Texte principal** | #333 |
| **Texte secondaire** | #666 |

---

## Comportement Responsive

- En **desktop**, les sections “Plan” et “Why Us” sont **côte à côte**.
- En **mobile (≤768px)**, les sections se **superposent verticalement**.

---

## Interactivité

Le bouton “Sign Up” change de couleur au survol :

```css
button:hover {
  background-color: #b3df2f;
}
