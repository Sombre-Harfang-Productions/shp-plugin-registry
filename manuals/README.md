# Manuels PDF au format SHP

Ce dossier contient le générateur qui transforme le `MANUAL_FR.md` de chaque plugin en manuel PDF au format SHP. Les pages sont en A4, avec une typographie monospace, une couverture « Rack Mount Series » et une quatrième de couverture.

| Fichier | Rôle |
|---|---|
| `build.js` | Découpe le Markdown en chapitres, remplit le gabarit et imprime le PDF avec Puppeteer. Contient `pluginConfigs`. |
| `template.html` | Couverture, page 02 (« À propos de ce document » et colophon), emplacement des chapitres, quatrième de couverture. |
| `manual.css` | Le style : polices, couleurs, en-têtes et pieds de page, composants. |
| `assets/` | Logos (incorporés en base64 dans le PDF). |

## Du Markdown au bouton MANUAL

1. Le manuel s'écrit dans **`MANUAL_FR.md`, à la racine du dépôt source du plugin** (par ex. `shp-deharsh`).
2. Un tag `vX.Y.Z` sur ce dépôt lance sa CI `release.yml`, qui :
   - récupère ce dépôt-ci (`shp-plugin-registry`) ;
   - exécute `npm ci` dans `manuals/` ;
   - lance `node build.js ../../MANUAL_FR.md "<Bundle> - Manual v<version>.pdf" <slug> <version>`.
3. Le PDF est attaché à la release `<slug>-v<version>` de `shp-builds`, à côté du zip. GitHub y remplace les espaces par des points : `SHP.Deharsh.-.Manual.v0.2.0.pdf`.
4. Le bouton **MANUAL** du SHP Plugin Manager ouvre le PDF de la version installée.

Le générateur est donc toujours pris sur `main` du registry : une modification ici touche tous les plugins dès leur prochaine release.

## Ce que contient le PDF

| Page | Contenu | Vient de |
|---|---|---|
| 01 | Couverture : titre, sous-titre, modèle, numéro de série, version, année | `pluginConfigs` + version de la release |
| 02 | « À propos de ce document » et colophon | texte fixe de `template.html` |
| 03 et suivantes | **Un chapitre par titre `##`** du Markdown | `MANUAL_FR.md` |
| Dernière | Quatrième de couverture | `template.html` |

## 1. Déclarer le plugin (une seule fois)

Ajoutez une entrée dans `pluginConfigs` de `build.js`, sous le **slug** du plugin (le même que dans `manifest.json`). **Sans cette entrée, la CI échoue avec `Unknown plugin slug: <slug>` et aucune release n'est publiée.**

```js
'deharsh': {
  title: 'De<br/>harsh',              // titre de couverture, très gros : <br/> pour couper la ligne
  fulltitle: 'DEHARSH',               // nom en majuscules : en-têtes de page, page 02, couverture
  subtitle: 'DYNAMIC RESONANCE SUPPRESSOR — RACK MOUNT SERIES',  // sous le titre de couverture
  code: 'SHP-DH-RACK',                // « MODEL » : couverture et pieds de page
  sn: 'DH'                            // numéro de série : S/N · SHP·DH·001984
},
```

Convention : `code` = `SHP-<2 lettres>-RACK`, et `sn` = les mêmes 2 lettres.

## 2. Écrire `MANUAL_FR.md`

### Les règles qui comptent

- **Tout ce qui précède le premier `##` est ignoré.** Le titre `#` et l'introduction ne sont pas imprimés : la couverture et la page 02 les remplacent. Gardez-les quand même pour la lecture sur GitHub, mais ne mettez rien d'important avant le premier `##`.
- **Chaque `##` produit exactement une page A4, et ce qui dépasse est coupé sans aucun avertissement.** Le texte passe sous le pied de page, puis disparaît. Un chapitre tient environ **40 lignes de texte**, ou une quinzaine de puces de deux lignes. Les titres `###` et les tableaux prennent plus de place. Si un chapitre est long, découpez-le en plusieurs `##` (« 6. Sidechain (1/2) », « 6. Sidechain (2/2) »), et vérifiez toujours l'aperçu (voir plus bas).
- **Titres `##` courts** (40 caractères au plus). Le titre est aussi recopié en majuscules dans l'en-tête de la page : un titre long y passe sur deux lignes.
- **Numérotez les chapitres** comme les manuels existants : `## 1. Section Principale`, `## 2. Bottom Bar`… L'en-tête affiche aussi `CH. 01`, `CH. 02` dans l'ordre.
- **Écrivez les termes de l'interface en MAJUSCULES, comme sur la face avant, sans les traduire** : **DRIVE**, **MIX**, **SC HP**. La page 02 l'annonce au lecteur.
- Format habituel d'un contrôle : `- **NOM** (plage) : description.`, par exemple `- **ATTACK** (0,1 ms à 500 ms) : temps de réaction.`

### Ce qui est stylé, et ce qui ne l'est pas

Le Markdown simple fonctionne : paragraphes, **gras**, `code`, listes à puces ou numérotées, titres `###`.

Le style SHP **ne couvre pas** trois éléments Markdown, qui sortent bruts :
- **les tableaux Markdown** (`| a | b |`) : pas de bordures ni d'en-tête stylé, colonnes serrées ;
- **les citations** (`> …`) : juste un retrait ;
- **les blocs de code** : texte normal.

Pour ces cas, utilisez les composants HTML ci-dessous.

### Composants HTML disponibles

Le HTML s'écrit directement dans le Markdown. Deux contraintes :
- **pas de ligne vide à l'intérieur d'un bloc HTML**, sinon le bloc est coupé ;
- **pas de Markdown à l'intérieur** : écrivez `<strong>` au lieu de `**`.

**Phrase d'accroche**, en plus gros, en début de chapitre :

```html
<p class="lead">Le Deharsh repère les résonances et les atténue sans toucher au timbre.</p>
```

**Encadré** (fond teinté, filet rouge à gauche), à la place de `> Note :` :

```html
<div class="boxnote"><div class="label">Note</div><p>Le send vers le sidechain n'affecte pas la sortie audio.</p></div>
```

**Tableau de contrôles**, à la place d'un tableau Markdown (nom en gras, valeur par défaut en rouge) :

```html
<table class="kvtable">
<tr><th>Contrôle</th><th>Plage</th><th>Défaut</th><th>Description</th></tr>
<tr><td class="ctrl">DRIVE</td><td class="range">0–100 %</td><td class="default">35 %</td><td class="desc">Saturation d'entrée.</td></tr>
<tr><td class="ctrl">OUT</td><td class="range">-24 à +24 dB</td><td class="default">0 dB</td><td class="desc">Gain de sortie.</td></tr>
</table>
```

Les classes `ctrl`, `range`, `default` et `desc` sont facultatives. Un `<td>` sans classe convient pour un tableau générique (symptôme, cause, solution).

**Petit intertitre rouge en capitales**, plus discret qu'un `###` :

```html
<h3 class="sub">Réglages recommandés</h3>
```

`manual.css` définit aussi `.knob-spec` (fiche de potentiomètre) et `.flow` (schéma de chaîne de traitement). Aucun manuel ne les utilise encore : lisez leur structure dans `manual.css` et vérifiez le rendu avec l'aperçu avant de vous en servir.

## 3. Prévisualiser avant de taguer

Pas besoin de publier une release pour voir le résultat. Il faut Node 20 ou plus récent ; le premier `npm ci` télécharge Chrome pour Puppeteer.

```bash
cd manuals
npm ci
node build.js /chemin/vers/shp-deharsh/MANUAL_FR.md apercu.pdf deharsh 0.0.0
```

Ouvrez `apercu.pdf` et **vérifiez chaque page** : le bas du dernier paragraphe doit rester au-dessus du filet du pied de page. Un slug non déclaré dans `pluginConfigs` provoque `Unknown plugin slug`.

## Checklist

- [ ] Le slug est présent dans `pluginConfigs` (`code` et `sn` uniques).
- [ ] Rien d'important avant le premier `##`.
- [ ] Les titres `##` sont numérotés et courts.
- [ ] Aucun chapitre ne dépasse sa page (aperçu vérifié page par page).
- [ ] Tableaux et notes en composants HTML, pas en Markdown brut.
- [ ] Les termes de l'interface sont en MAJUSCULES, non traduits.
- [ ] Le manuel décrit la version qui va être taguée : le numéro de version imprimé est celui du tag.

Les librairies DecentSampler (`libraries` dans `manifest.json`) n'ont pas de manuel pour l'instant. Le générateur ne connaît que les plugins, et le manager n'affiche pas de bouton MANUAL pour une librairie.
