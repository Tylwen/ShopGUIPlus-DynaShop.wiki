Collecte des informations sur l’espace de travail# ShopGUIPlus-DynaShop Wiki

![ShopGUIPlus-DynaShop Banner](https://i.imgur.com/hQKxlQo.png)

---

## Navigation Rapide

- Introduction
- Fonctionnalités Principales
- Types de Mode DynaShop
- Configuration Générale
- Configuration des Items par Mode
- Gestion du Cache et Performance
- Placeholders Dynamiques
- Limites et Cooldowns
- Système de Taxation
- Système d'Inflation
- Reload et Bonnes Pratiques
- Exemples de Configuration
- FAQ

---

## Introduction

ShopGUIPlus-DynaShop est un addon puissant pour ShopGUIPlus qui apporte des fonctionnalités avancées à votre économie Minecraft. Il permet de créer des shops avec des prix dynamiques qui évoluent selon l'offre et la demande, une gestion intelligente des stocks, et bien plus encore.

Ce wiki vous guidera à travers toutes les fonctionnalités et options de configuration disponibles.

---

## Fonctionnalités Principales

<table>
<tr>
<td width="50%">

- **Prix dynamiques** : Les prix d'achat/vente évoluent selon l'offre et la demande
- **Stock dynamique** : Les items peuvent avoir un stock limité, influençant le prix
- **Prix par recette** : Calcul automatique du prix d'un item selon sa recette de craft
- **Système de taxation** : Collecte de taxes sur les transactions avec taux configurables
- **Système d'inflation** : Simulation d'une économie réaliste avec prix évolutifs

</td>
<td width="50%">

- **Système de cache configurable** : Choix entre performance (full cache) et données en temps réel (realtime)
- **Placeholders dynamiques** : Affichage des prix, stocks, min/max, etc. dans les lores
- **Limites de transaction** : Limites d'achat/vente par joueur, par période
- **Compatibilité totale ShopGUI+** : Supporte tous les types de shops, pages, menus
- **minLink/maxLink** : Synchronisation avancée des prix entre différents items

</td>
</tr>
</table>

---

## Types de Mode DynaShop

Chaque item peut fonctionner selon un type de mode spécifique :

| Mode | Description | Clé de config (`typeDynaShop`) |
|------|-------------|--------------------------------|
| **DYNAMIC** | Prix évolutif selon l'offre/demande, sans stock | `DYNAMIC` |
| **STOCK** | Prix évolutif + gestion de stock (quantité limitée) | `STOCK` |
| **STATIC_STOCK** | Prix fixe, mais gestion de stock (quantité limitée) | `STATIC_STOCK` |
| **RECIPE** | Prix calculé automatiquement selon la recette de craft | `RECIPE` |
| **LINK** | L'item hérite du prix d'un autre item (shopID:itemID) | `LINK` |

---

## Configuration Générale

Dans votre fichier `config.yml` du plugin DynaShop :

```yaml
cache:
  mode: "full" # "full" (performances) ou "realtime" (données fraîches)
  durations:
    price: 30        # Durée du cache pour les prix (secondes)
    display: 10      # Durée du cache pour l'affichage
    recipe: 300      # Durée du cache pour les recettes
    stock: 20        # Durée du cache pour les stocks
    calculated: 60   # Durée du cache pour les prix calculés

gui-refresh:
  default-items: 1000   # ms entre chaque refresh d'inventaire normal
  critical-items: 300   # ms pour les items critiques (ex: stock très faible)
```

---

## Configuration des Items par Mode

### 1. Mode DYNAMIC

Le mode DYNAMIC permet de créer des prix évolutifs selon l'offre et la demande, sans gestion de stock.

```yaml
items:
  diamant:
    typeDynaShop: DYNAMIC
    buyPrice: 1000
    buyDynamic:
      min: 800
      max: 1200
      growth: 1.01    # Facteur d'augmentation (par achat)
      decay: 0.99     # Facteur de diminution (par vente)
    sellPrice: 900
    sellDynamic:
      min: 700
      max: 1100
      growth: 1.01
      decay: 0.99
```

### 2. Mode STOCK

Le mode STOCK ajoute une gestion de stock aux prix dynamiques. Les prix varient selon le niveau de stock disponible.

```yaml
items:
  fer:
    typeDynaShop: STOCK
    buyPrice: 100
    sellPrice: 80
    stock:
      base: 1000      # Stock initial
      min: 0          # Stock minimum
      max: 10000      # Stock maximum
      buyModifier: 1.0  # Modificateur d'achat (impact sur le prix)
      sellModifier: 1.0 # Modificateur de vente
```

### 3. Mode STATIC_STOCK

Le mode STATIC_STOCK utilise des prix fixes mais avec une gestion de stock.

```yaml
items:
  or:
    typeDynaShop: STATIC_STOCK
    buyPrice: 200     # Prix fixe d'achat
    sellPrice: 150    # Prix fixe de vente
    stock:
      base: 500       # Stock initial
      min: 0          # Stock minimum
      max: 5000       # Stock maximum
```

### 4. Mode RECIPE

Le mode RECIPE calcule automatiquement le prix en fonction des ingrédients d'une recette.

```yaml
items:
  bloc_diamant:
    typeDynaShop: RECIPE
    recipe:
      type: SHAPED    # Type de recette (SHAPED, SHAPELESS, FURNACE)
      pattern:        # Motif pour les recettes SHAPED
        - "XXX"
        - "XXX"
        - "XXX"
      ingredients:    # Ingrédients requis
        X: diamond    # Symbole → item
    buyPrice: 0       # Optionnel, sera calculé
    sellPrice: 0      # Optionnel, sera calculé

  melange_personnalise:
    typeDynaShop: RECIPE
    recipe:
      type: SHAPELESS   # Recette sans forme
      ingredients:
        A: minerais:emerald  # Référence à un item d'un autre shop
        B: IRON_INGOT        # Matériau Minecraft standard
        C: minerais:diamond  # Autre référence
    buyPrice: 0
    sellPrice: 0

  lingot_fer_depuis_minerai:
    typeDynaShop: RECIPE
    recipe:
      type: FURNACE    # Recette de fourneau
      input: minerais:iron_ore  # Entrée (référence à un item)
    buyPrice: 0
    sellPrice: 0
```

### 5. Mode LINK

Le mode LINK permet à un item d'hériter du prix d'un autre item.

```yaml
items:
  charbon_deepslate:
    typeDynaShop: LINK
    link: minerais:charbon  # shopID:itemID cible
    buyPrice: -1   # Optionnel, sera ignoré
    sellPrice: 25  # Peut être défini manuellement
```

### Mode Avancé : Types Différents pour Achat et Vente

Vous pouvez définir un type différent pour l'achat et la vente du même item :

```yaml
items:
  bloc_or:
    typeDynaShop: DYNAMIC         # Type général (fallback) ou NONE
    dynaShop:
      buyType: RECIPE             # Mode RECIPE pour l'achat
      sellType: DYNAMIC           # Mode DYNAMIC pour la vente
    buyPrice: 500
    sellPrice: 300
    recipe:
      type: SHAPED
      pattern:
        - "XXX"
        - "XXX"
        - "XXX"
      ingredients:
        X: minerais:lingot_or
    buyDynamic:
      min: 400
      max: 600
    sellDynamic:
      min: 250
      max: 350
```

### Mode Avancé : minLink et maxLink

Vous pouvez lier les prix minimum et maximum d'un item à ceux d'un autre item :

```yaml
items:
  diamant:
    typeDynaShop: DYNAMIC
    buyPrice: 1000
    buyDynamic:
      min: 800
      max: 1200
      minLink: minerais:1      # Lie le prix min à l'item 1 du shop 'minerais'
      maxLink: shop2:diamond   # Lie le prix max à 'diamond' dans shop2
      growth: 1.01
      decay: 0.99
    sellPrice: 900
    sellDynamic:
      min: 700
      max: 1100
```

### Modificateur de Prix pour Enchantements

Vous pouvez activer un multiplicateur de prix pour les items enchantés :

```yaml
items:
  epee_diamant:
    typeDynaShop: DYNAMIC
    buyPrice: 1000
    dynaShop:
      enchantment: true   # Active le modificateur de prix pour les enchantements
```

Configuration des multiplicateurs dans `config.yml` :

```yaml
enchant_multipliers:
  SHARPNESS:
    1: 1.2  # Niveau 1 = prix x1.2
    2: 1.4  # Niveau 2 = prix x1.4
    3: 1.7
    4: 2.0
    5: 2.5
  LOOTING:
    1: 1.1
    2: 1.3
    3: 1.6
```

---

## Gestion du Cache et Performance

Le système de cache permet d'optimiser les performances tout en offrant des données actualisées selon vos besoins.

<table>
<tr>
<th>Mode</th>
<th>Description</th>
<th>Cas d'usage</th>
</tr>
<tr>
<td><strong>full</strong></td>
<td>Les prix, stocks, recettes, etc. sont mis en cache pour de meilleures performances.</td>
<td>Serveurs avec beaucoup de joueurs où les performances sont prioritaires.</td>
</tr>
<tr>
<td><strong>realtime</strong></td>
<td>Les prix sont recalculés à chaque affichage, sans utiliser le cache.</td>
<td>Tests ou shops très dynamiques nécessitant des données toujours à jour.</td>
</tr>
</table>

**Durées de cache configurables :**
- `price` : Durée du cache pour les prix (secondes)
- `display` : Durée du cache pour l'affichage GUI
- `recipe` : Durée du cache pour les recettes
- `stock` : Durée du cache pour les stocks
- `calculated` : Durée du cache pour les prix calculés

---

## Placeholders Dynamiques

Vous pouvez utiliser ces placeholders dans les lores des items pour afficher des informations dynamiques :

<table>
<tr>
<th>Placeholder</th>
<th>Description</th>
</tr>
<tr>
<td><code>%dynashop_current_buyPrice%</code></td>
<td>Prix d'achat brut</td>
</tr>
<tr>
<td><code>%dynashop_current_sellPrice%</code></td>
<td>Prix de vente brut</td>
</tr>
<tr>
<td><code>%dynashop_current_buyMinPrice%</code></td>
<td>Prix d'achat minimum</td>
</tr>
<tr>
<td><code>%dynashop_current_buyMaxPrice%</code></td>
<td>Prix d'achat maximum</td>
</tr>
<tr>
<td><code>%dynashop_current_sellMinPrice%</code></td>
<td>Prix de vente minimum</td>
</tr>
<tr>
<td><code>%dynashop_current_sellMaxPrice%</code></td>
<td>Prix de vente maximum</td>
</tr>
<tr>
<td><code>%dynashop_current_buy%</code></td>
<td>Prix d'achat formaté (avec min/max si applicable)</td>
</tr>
<tr>
<td><code>%dynashop_current_sell%</code></td>
<td>Prix de vente formaté (avec min/max si applicable)</td>
</tr>
<tr>
<td><code>%dynashop_current_stock%</code></td>
<td>Stock actuel</td>
</tr>
<tr>
<td><code>%dynashop_current_maxstock%</code></td>
<td>Stock maximum</td>
</tr>
<tr>
<td><code>%dynashop_current_stock_ratio%</code></td>
<td>Ratio stock actuel/max</td>
</tr>
<tr>
<td><code>%dynashop_current_colored_stock_ratio%</code></td>
<td>Ratio stock actuel/max avec couleur</td>
</tr>
<tr>
<td><code>%dynashop_current_buy_limit%</code></td>
<td>Limite d'achat restante</td>
</tr>
<tr>
<td><code>%dynashop_current_sell_limit%</code></td>
<td>Limite de vente restante</td>
</tr>
<tr>
<td><code>%dynashop_current_buy_reset_time%</code></td>
<td>Temps restant avant réinitialisation de la limite d'achat</td>
</tr>
<tr>
<td><code>%dynashop_current_sell_reset_time%</code></td>
<td>Temps restant avant réinitialisation de la limite de vente</td>
</tr>
<tr>
<td><code>%dynashop_current_buy_limit_status%</code></td>
<td>Message de statut complet pour la limite d'achat</td>
</tr>
<tr>
<td><code>%dynashop_current_sell_limit_status%</code></td>
<td>Message de statut complet pour la limite de vente</td>
</tr>
</table>

### Exemple d'utilisation dans ShopGUIPlus

Remplacez les placeholders par défaut dans `plugins/ShopGUIPlus/config.yml` :

```yaml
shopItemLoreFormat:
  item:
    - ""
    - "&7&l» &fPrix d'achat: &c%dynashop_current_buy%"
    - "&7&l» &fPrix de vente: &a%dynashop_current_sell%"
    - "&7&l» &fStock: &a%dynashop_current_colored_stock_ratio%"
    - ""
    - "&f➢ Clic-droit pour &avendre"
    - "&f➤ Clic-milieu pour &btout vendre"
    - "&f➣ Clic-gauche pour &cacheter"
    - ""
```

---

## Limites et Cooldowns

Vous pouvez limiter le nombre de transactions d'achat/vente par joueur, par item et par période.

### Configuration Simple

```yaml
limit:
  buy: 100         # Limite d'achat par période
  sell: 100        # Limite de vente par période
  cooldown: 3600   # Cooldown en secondes (1h)
```

### Configuration avec Périodes

```yaml
limit:
  buy: 1000
  sell: 1000
  cooldown: DAILY  # Réinitialisation chaque jour à minuit
```

**Périodes disponibles :**
- `DAILY` (réinitialisation chaque jour à minuit)
- `WEEKLY` (réinitialisation chaque lundi à minuit)
- `MONTHLY` (réinitialisation le 1er du mois)
- `YEARLY` (réinitialisation le 1er janvier)
- `FOREVER` (jamais réinitialisé)

### Commandes

- `/resetlimits <joueur> [shopID] [itemID]`  
  Réinitialise toutes les limites pour un joueur, ou pour un item spécifique.

---

## Système de Taxation

Le plugin inclut un système de taxation flexible qui applique automatiquement un pourcentage de taxe sur toutes les transactions.

### Configuration

```yaml
# Configuration du système de taxation
tax:
  enabled: false
  # Mode de destination des taxes: "player", "system" ou "remove"
  # player: Envoie la taxe à un vrai joueur (doit avoir joué sur le serveur)
  # system: Envoie la taxe à un compte système (fonctionne même si ce n'est pas un vrai joueur)
  # remove: Supprime simplement l'argent de l'économie (ne l'attribue à personne)
  mode: "system"
  # Nom du joueur ou du compte qui recevra les taxes
  receiver: "DynaShopBank"
  # Pourcentage de taxe appliqué sur les achats
  buy-rate: 5.0
  # Pourcentage de taxe appliqué sur les ventes
  sell-rate: 3.0
  # Journalisation des transactions dans la console
  log-transactions: true
```

---

## Système d'Inflation

Le plugin inclut un système d'inflation sophistiqué qui simule une économie réaliste avec des prix qui évoluent au fil du temps.

### Configuration

```yaml
# Configuration du système d'inflation
inflation:
  enabled: false
  base-rate: 0.5  # Taux d'inflation de base (% par jour)
  transaction-multiplier: 0.001  # Facteur d'inflation basé sur les transactions
  money-threshold: 1000000  # Seuil de masse monétaire
  money-rate: 0.1  # Taux d'inflation basé sur la masse monétaire
  deflation-rate: 0.05  # Taux de déflation automatique (% par jour)
  update-interval: 24  # Intervalle de mise à jour de l'inflation (en heures)
  max-factor: 5.0  # Facteur d'inflation maximum
  
  # Taux d'inflation spécifiques par catégorie
  categories:
    nourriture: 0.3  # Les items de nourriture s'inflatent plus lentement
    mineraux: 0.8  # Les minéraux s'inflatent plus rapidement
    items_rares: 1.2  # Les items rares s'inflatent encore plus rapidement
  
  # Taux d'inflation spécifiques par item (format: shopID:itemID)
  items:
    ressource:diamant: 1.5  # Les diamants s'inflatent très rapidement
    ferme:ble: 0.2  # Le blé s'inflate très lentement
```

### Commandes

- `/dynashop inflation info` - Affiche les informations d'inflation actuelles
- `/dynashop inflation enable` - Active le système d'inflation
- `/dynashop inflation disable` - Désactive le système d'inflation
- `/dynashop inflation reset` - Réinitialise le facteur d'inflation à 1.0
- `/dynashop inflation update` - Force une mise à jour immédiate de l'inflation

---

## Reload et Bonnes Pratiques

- Utilisez `/dynashop reload` pour recharger la configuration et les shops
- Après un reload, le cache et les configurations sont réinitialisés selon le mode choisi
- Ne jamais appeler `onDisable`/`onEnable` manuellement dans le code
- Pour les performances, privilégiez le mode `full` avec des durées de cache appropriées
- Pour tester des modifications, utilisez `realtime` ou des durées courtes

---

## Exemples de Configuration

### Configuration ShopGUIPlus

Dans `plugins/ShopGUIPlus/shops/monshop.yml` :

```yaml
monshop:
  name: "Magasin &l»&r MonShop #%page%"
  items:
    diamant:
      type: item
      item:
        material: DIAMOND
        quantity: 1
      typeDynaShop: DYNAMIC
      buyPrice: 1000
      sellPrice: 900
      buyDynamic:
        min: 800
        max: 1200
      sellDynamic:
        min: 700
        max: 1100
      slot: 0
      page: 1
```

### Configuration du Format des Lores

Dans `plugins/ShopGUIPlus/config.yml` :

```yaml
shopItemLoreFormat:
  # Lore pour les items dans le GUI principal
  item:
    - ""
    - "&7&l» &fPrix d'achat: &c%dynashop_current_buy%"
    - "&7&l» &fPrix de vente: &a%dynashop_current_sell%"
    - "&7&l» &fStock: &a%dynashop_current_colored_stock_ratio%"
    - ""
    - "&f➢ Clic-droit pour &avendre"
    - "&f➤ Clic-milieu pour &btout vendre"
    - "&f➣ Clic-gauche pour &cacheter"
    - ""
```

---

## FAQ

<details>
<summary><b>Peut-on mixer plusieurs modes dans un même shop ?</b></summary>
<p>Oui, chaque item peut avoir son propre <code>typeDynaShop</code>. Vous pouvez avoir des items en mode DYNAMIC, d'autres en STOCK, et d'autres en RECIPE dans le même shop.</p>
</details>

<details>
<summary><b>Comment forcer le recalcul d'un prix ?</b></summary>
<p>Utilisez le mode <code>realtime</code> ou diminuez la durée du cache pour le mode <code>full</code>. Vous pouvez également utiliser <code>/dynashop reload</code> pour forcer le rechargement de tous les prix.</p>
</details>

<details>
<summary><b>Les placeholders ne s'affichent pas ?</b></summary>
<p>Vérifiez que l'itemId est bien renseigné dans la map interne lors de l'ouverture du menu de sélection. Assurez-vous aussi que les placeholders sont correctement écrits dans votre configuration.</p>
</details>

<details>
<summary><b>Comment activer la taxation ?</b></summary>
<p>Dans votre fichier config.yml, définissez <code>tax.enabled</code> à <code>true</code> et configurez les taux et le destinataire des taxes.</p>
</details>

<details>
<summary><b>Le système d'inflation affecte-t-il tous les prix ?</b></summary>
<p>Oui, mais vous pouvez définir des taux d'inflation différents par catégorie ou par item spécifique.</p>
</details>

---

## Support et Ressources

- [GitHub Repository](https://github.com/Tylwen/ShopGUIPlus-DynaShop)
- [Issues & Support](https://github.com/Tylwen/ShopGUIPlus-DynaShop/issues)
- [ShopGUIPlus Documentation](https://docs.brcdev.net/#/shopgui/shops-items-setup)

---

*Ce wiki a été mis à jour pour la version 1.2.0 de ShopGUIPlus-DynaShop.*