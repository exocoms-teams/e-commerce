# EXOCOMS — Demande d'inscription portail

Odoo 19.0 — version du module `19.0.3.0.3` — licence OPL-1 (propriétaire,
EXOCOMS Group).

**Aucun utilisateur, aucun contact n'est créé tant que l'adresse email n'a pas
été confirmée.**

## Correctifs de la 3.0.3

* **Marges verticales alignées sur la carte native.** Le conteneur des trois
  pages reprend les 50 px au-dessus et en dessous de `.oe_login_form` : le titre
  ne colle plus à la barre de navigation, ni le dernier lien au pied de page.
  *(19 et 20)*

## Correctifs de la 3.0.2

* **Pages d'inscription recentrées.** Les trois gabarits — formulaire, page
  d'attente, lien expiré ou invalide — n'avaient aucun conteneur borné. Sous le
  module website, la carte de `web.login_layout` disparaît et leur contenu
  s'étalait sur toute la largeur de la page. Ils sont désormais enveloppés dans
  un conteneur centré de 300 px, la largeur de la carte native de `/web/login`.
  Vérifié par rendu HTTP réel et capture d'écran sur Odoo 19 et 20 : conteneur
  centré au pixel près sur une fenêtre de 1 600 px. *(19 et 20)*

## Correctifs de la 3.0.1

Huit corrections. **Six ne viennent pas d'Odoo 20 : elles affectent la 19 de la
même façon**, et trois d'entre elles empêchaient l'installation.

### Installation impossible

* **Vue des réglages** — `views/res_config_settings_views.xml` ciblait
  `//app[@name='base_setup']`. Ce nœud n'existe pas : la vue
  `base_setup.res_config_settings_view_form` n'en déclare qu'un seul, nommé
  `general_settings`, en 19.0 comme en 20.0. L'héritage échouait donc sur une
  `ParseError`. *(19 et 20)*
* **Vues de recherche** — les deux vues `search` du module déclaraient
  `<group expand="0" string="Regrouper par">`. Ni `expand` ni `string` ne sont
  des attributs valides de `<group>` dans une vue de recherche : le schéma
  n'admet que `colspan`, `rowspan`, `fill`, `height`, `width`, `name`, `color`
  et `invisible`, en 19.0 comme en 20.0. L'installation échouait sur une
  `ParseError`. *(19 et 20)*
* **Droits d'accès** — Odoo 20 fusionne `ir.model.access` **et** `ir.rule` dans
  un modèle unique `ir.access`. `security/ir.model.access.csv` étant le premier
  élément de `data`, `env['ir.model.access']` lève un `KeyError` et
  l'installation s'arrête net. Remplacé par `security/ir.access.csv`, dont le
  format change : `model_id` prend le nom technique du modèle au lieu d'un
  xmlid, et les quatre booléens `perm_*` deviennent un champ `operation`
  (`r`, `rud`, `crud`…). *(20 uniquement)*

### Parcours de confirmation

Les deux défauts suivants se déclenchaient au clic sur le lien reçu par email,
c'est-à-dire sur l'étape qui fait tout l'intérêt du double opt-in.

* `signup_prepare()` était appelé avec un argument `expiration` qui n'existe
  pas : la méthode ne prend que `signup_type`. D'où un `TypeError`. Depuis
  Odoo 18, la durée de validité se passe en **heures** à
  `_generate_signup_token()`. *(19 et 20)*
* Le contrôleur lisait `partner.signup_token`, champ disparu en Odoo 18 : le
  jeton est signé à la demande et n'est stocké nulle part. Il est désormais
  remonté par `_confirm_token()`, dont le retour devient
  `(état, demande, jeton)`. *(19 et 20)*

### Sécurité et robustesse

* **Captcha natif rétabli** — la route `/web/signup` était redéclarée en entier,
  ce qui écrasait ses métadonnées, dont `captcha='signup'` — présent en 19.0
  comme en 20.0. Le captcha se trouvait donc désarmé pour tout `/web/signup`, y
  compris le parcours par invitation, et le piège à robots du formulaire ne le
  remplace pas. La route est maintenant déclarée nue (`@http.route()`) et hérite
  du parent. En contrepartie, le formulaire porte `data-captcha="signup"` :
  l'interaction cliente ne s'attache qu'aux `form[data-captcha]` et c'est elle
  qui injecte `recaptcha_token_response`. Sans cet attribut, la vérification
  serveur rejetterait chaque soumission dès que reCAPTCHA est configuré.
  *(19 et 20)*
* **Langue du contact** — `res.partner.lang` est une `Selection` bornée aux
  langues installées. Le repli en dur sur `fr_FR` levait une `ValueError`, donc
  une 500 sur la page de confirmation, sur toute base où cette langue n'est pas
  activée. La langue n'est désormais renseignée que si elle est disponible.
  *(19 et 20)*
* **Adresse déjà prise par un autre compte** — le module ne testait que
  `partner.user_ids`. Le cœur refuse en outre toute inscription dont l'adresse
  appartient à un utilisateur rattaché à un *autre* contact
  (`res.users._signup_create_user`) : le visiteur ne rencontrait l'erreur
  qu'après avoir choisi son mot de passe. Ce cas redirige maintenant vers la
  page de connexion. *(19 et 20)*
* **`base_setup`** ajouté aux dépendances : le module hérite une de ses vues, et
  ne l'obtenait que par transitivité via `auth_signup`. *(19 et 20)*

### Limitation connue, non corrigée

`exocoms.signup.domain` porte `unique(name, kind, company_id)`. PostgreSQL
traite deux `NULL` comme distincts : la contrainte ne protège donc pas les
règles globales, qui ont toutes `company_id` vide — dont la centaine de domaines
livrés par `data/signup_domain_data.xml`. Les doublons restent possibles sur ces
lignes. `NULLS NOT DISTINCT` (PostgreSQL 15 et plus) ou un index unique partiel
règleraient le point, mais la migration échouerait sur une base contenant déjà
des doublons : à traiter à part, après contrôle des données.

## Statut de validation

Audit par lecture comparée des branches 18.0, 19.0 et 20.0 d'Odoo, relecture
indépendante, **puis exécution réelle sur les deux versions** : le module a été
installé sur une instance Odoo 19.0 neuve et sur une instance Odoo 20.0 neuve
(PostgreSQL 16), et son comportement exercé par deux scénarios — **42
assertions, toutes passées sur chacune des deux versions**, installation sans
erreur ni avertissement.

Ce qui est vérifié par exécution :

* l'installation aboutit, sans erreur ni avertissement du module ;
* un dépôt de demande ne crée **ni contact ni utilisateur** ;
* la confirmation crée le contact, émet un jeton signé que le cœur résout
  (`res.partner._signup_retrieve_info`), et ne crée toujours aucun utilisateur ;
* `res.users.signup()` avec ce jeton crée bien un compte **portail**, rattaché
  au contact de la demande et à la société du site ;
* le jeton n'est ni rejouable ni réutilisable après consommation ;
* la purge supprime un contact inabouti, et épargne les trois cas protégés :
  contact devenu titulaire d'un compte, contact préexistant seulement réutilisé,
  contact référencé ailleurs ;
* une adresse jetable est refusée et le refus tracé ;
* la purge des demandes par ancienneté fonctionne, et `_cron_purge` s'exécute
  de bout en bout sans erreur.

Ce qui **reste à vérifier chez vous**, hors de portée d'un banc d'essai :

* l'envoi réel des emails, donc le SPF/DKIM du domaine expéditeur ;
* le captcha, qui ne s'arme que dans une requête HTTP avec reCAPTCHA configuré ;
* le parcours dans un navigateur, de la page d'inscription au choix du mot de
  passe ;
* le comportement multi-société sur plusieurs sites réels : le banc d'essai ne
  comporte qu'un site et qu'une société.

Note de banc d'essai, qui n'est **pas** un défaut du module : appelée hors
requête HTTP, `res.users.signup()` échoue dans le cœur d'Odoo, car
`website/models/res_users.py` y construit `Command.link(False)` faute de site
courant. Le même échec se produit sur une base vierge sans aucun module maison.
Le contournement en banc d'essai est un contexte `host_id`. En production, le
visiteur arrive toujours par une requête portant un site : le cas ne se
présente pas.

## Pourquoi cette architecture

Les tentatives précédentes créaient le compte immédiatement puis l'archivaient
en attendant la confirmation. Cela obligeait à manipuler le cycle de vie de
`res.users` — archiver, débloquer, purger, empêcher la connexion — et à
réécrire la validation du formulaire d'Odoo. Chaque interaction avec le code
natif était une source de régression.

Ici, le POST de `/web/signup` avec jeton reste **intégralement natif**. Le
module n'ajoute qu'une table à lui et un aiguillage.

## Déroulé

1. Le visiteur saisit **nom + adresse email**. Rien d'autre.
2. L'adresse est contrôlée : format, domaine jetable, DNS, liste blanche
   facultative. Un refus s'affiche sur le formulaire.
3. Une ligne est écrite dans `exocoms.signup.request` et un lien à usage unique
   est envoyé. **Aucun `res.users`, aucun `res.partner` n'existe encore.**
4. Le clic sur le lien crée le contact, appelle `signup_prepare()` dessus et
   redirige vers `/web/signup?token=…`.
5. Odoo affiche **sa propre page**, le visiteur choisit son mot de passe, Odoo
   crée l'utilisateur et ouvre la session.

C'est le parcours d'invitation standard d'Odoo, déclenché après vérification de
l'adresse.

## Ce que l'architecture supprime

* Plus d'archivage / désarchivage de `res.users`.
* Plus de blocage de connexion à écrire : un compte inexistant ne se connecte
  pas.
* Plus de mot de passe conservé en attente.
* Plus d'adresse non vérifiée dans la base contacts.
* Le cron ne touche **que** `exocoms.signup.request`.

## Nettoyage

Cron quotidien « EXOCOMS : purge des demandes d'inscription ». Il commence par
supprimer les contacts d'inscriptions inabouties (voir plus bas), puis bascule
en *expirée* toute demande dont le lien a dépassé sa validité — elles restent
visibles en back-office — puis supprime selon quatre durées distinctes :

| Catégorie | Défaut | Effet de la valeur 0 |
|---|---|---|
| Demandes expirées | 7 jours | conservation indéfinie |
| Demandes confirmées | 30 jours | conservation indéfinie |
| Demandes refusées | 3 jours | conservation indéfinie |
| Contacts inaboutis | 7 jours | conservation indéfinie |

Supprimer une demande confirmée n'a **aucun effet sur le compte créé** : seule
la trace de la demande disparaît. Chaque suppression tourne dans son propre
savepoint, une ligne qui résiste ne bloque pas le lot.

### Contacts d'inscriptions inabouties

Un visiteur peut confirmer son adresse, ce qui crée le `res.partner`, puis ne
jamais choisir son mot de passe sur la page native. Aucun `res.users` n'est
alors créé — c'est l'intérêt de cette architecture — mais le contact subsiste
sans compte, et la purge des demandes finirait par effacer le lien permettant de
le retrouver.

Le cron supprime donc ces contacts passé le délai ci-dessus, sous trois
garde-fous :

* **seuls les contacts que la confirmation a créés** sont concernés. Quand elle
  réutilise un contact déjà présent en base, le champ `partner_created` reste
  faux et ce contact n'est jamais supprimé ;
* **un contact devenu titulaire d'un compte est épargné**, l'inscription ayant
  abouti entre-temps ;
* **un contact référencé ailleurs est conservé** : un devis, une facture ou une
  pièce jointe le rendent indestructible, la suppression échoue dans son
  savepoint et la ligne est signalée dans le journal. Un contact qui a servi à
  autre chose n'est plus un déchet d'inscription.

Un `res.users` n'est jamais touché, dans aucun cas : ce module n'en crée pas.

Le nettoyage ne dépend pas de l'ordre des deux délais. Si la demande confirmée
est purgée avant que le délai « contacts inaboutis » ne soit atteint, le contact
est supprimé juste avant elle — dernier moment où le lien existe encore.

Une adresse n'est jamais « occupée » par un compte fantôme : un visiteur qui
recommence son inscription le lendemain n'est pas bloqué.

## Protection contre les dépôts automatisés

Deux garde-fous complémentaires, en plus du plafond d'emails par adresse.

**Plafond par origine** — 5 demandes par heure et par connexion, réglable, 0
pour désactiver. Le contrôle s'applique **avant** la validation de l'adresse,
pour qu'un robot ne puisse pas sonder les règles de filtrage sans limite. Le
message renvoyé est neutre et ne révèle pas le seuil.

L'adresse IP n'est **jamais stockée** : seul un HMAC-SHA256 tronqué, calculé
avec le secret de la base, est conservé dans le champ `ip_hash`. Le sel étant
propre à l'instance, l'empreinte est inexploitable ailleurs, et elle disparaît
avec la demande lors de la purge.

Derrière le proxy d'Odoo.sh, l'IP réelle n'est correcte que si le serveur
tourne en mode proxy — c'est le cas par défaut sur la plateforme.

**Piège à robots** — un champ masqué, retiré de la navigation clavier et de la
lecture d'écran, qu'un formulaire rempli automatiquement renseignera. S'il est
rempli, la demande est silencieusement ignorée et la page de confirmation
habituelle s'affiche : le robot n'apprend pas qu'il a été repéré.

Ces deux mesures n'ajoutent aucune friction pour un visiteur légitime. Si le
site subit une attaque soutenue, il faudra passer à un captcha.

## Réglages

Paramètres généraux → bloc « Inscription portail (EXOCOMS) » : les trois durées
de conservation ci-dessus, la validité du lien (24 h), le délai entre deux
envois (120 s), le plafond d'emails (5), et les trois contrôles d'adresse.

Ces réglages sont dans `ir.config_parameter` : ils sont **globaux, pas par
société**. C'est le comportement de tout champ `config_parameter=` dans Odoo.

Suivi des demandes : Paramètres → Utilisateurs et sociétés → **Demandes
d'inscription**. Liste des domaines : Paramètres → Technique → Email →
**Domaines d'inscription** (53 domaines jetables fournis).

## Prérequis

L'inscription libre doit être activée : Paramètres → Autoriser les utilisateurs
externes à s'inscrire (`auth_signup.invitation_scope = b2c`). Sinon
`/web/signup` redirige vers la page de connexion.

Le contrôle DNS utilise `dnspython` — à ajouter dans `requirements.txt` sur
Odoo.sh. Absent, le contrôle est ignoré et journalisé, jamais bloquant. Il ne
refuse que sur une réponse DNS explicitement négative : un timeout ou une panne
réseau laisse passer.

## Adresse déjà rattachée à un compte

Le formulaire répond la même page dans tous les cas, sans révéler si l'adresse
est connue. Après confirmation, le jeton natif s'applique à un contact qui
possède déjà un utilisateur : Odoo propose alors la définition d'un nouveau mot
de passe. La sécurité est équivalente à une réinitialisation classique, puisque
le lien n'est accessible qu'au titulaire de la boîte mail.

## Multi-société / multi-site

Le `login` étant unique sur toute la base, un client qui s'inscrit sur le site
de la société A puis sur celui de la société B possède **un seul compte**.
C'est une contrainte d'Odoo, pas un choix du module : la contourner impose des
bases séparées.

**Rattachement automatique.** Chaque demande enregistre sa société d'origine. À
la création du compte, les sociétés de toutes les demandes confirmées pour
cette adresse sont ajoutées à `company_ids`. Sans cela, le client ne verrait
dans son portail que les documents de la première société, et ses commandes
chez l'autre entité lui resteraient invisibles. Le rattachement n'ajoute
jamais que des sociétés — aucun retrait, et la société principale n'est pas
modifiée. Il ne s'applique qu'aux comptes portail : les droits d'un utilisateur
interne ne sont jamais touchés.

**Demandes cloisonnées.** Une demande en attente sur le site A n'empêche pas
d'en déposer une pour le site B : la recherche est portée par société.

**Politiques par société.** Une société peut déroger aux réglages généraux
depuis sa fiche (onglet « Inscription portail ») : validité du lien, plafond
par origine, adresses jetables, contrôle DNS, liste blanche. Tant que la case
« Politique d'inscription propre » reste décochée, les réglages généraux
s'appliquent intégralement.

**Domaines par société.** Une règle de domaine sans société vaut partout ; une
règle rattachée à une société ne s'applique qu'aux inscriptions déposées sur
son site.

**Contacts non rattachés.** Les contacts créés le sont avec
`company_id = False`. C'est indispensable : un contact rattaché à une société
devient invisible depuis l'autre, et le client perd la vue sur une partie de
ses documents.

**Lien de confirmation.** Construit à partir du domaine réel d'inscription
(`website.domain`, repli `url_root`), pas du `web.base.url` global. Vérifier
que le champ `domain` de chaque site est renseigné.

## Déploiement

Contient du Python : déploiement par Git sur Odoo.sh.

```bash
git add exocoms_signup_request
git commit -m "feat: demande d'inscription portail avec confirmation d'adresse"
git push origin staging
```

Désinstaller au préalable `exocoms_signup_verify`, `exocoms_signup_activation`
et `exocoms_portal_signup` : un seul module doit toucher à `/web/signup`.

## Recette

1. `/web/signup` affiche le formulaire nom + email.
2. Dépôt d'une demande → page « vérifiez votre boîte mail » + email reçu.
3. Vérifier qu'**aucun** utilisateur ni contact n'a été créé à ce stade.
4. Clic sur le lien → page Odoo de choix du mot de passe → compte créé et
   connecté.
5. `test@yopmail.com` → refus affiché sur le formulaire.
6. Domaine inexistant → refus si `dnspython` est installé.
7. Deux renvois consécutifs → le second refusé avec le délai restant.
8. Clic sur un lien déjà utilisé → page « lien invalide ».
9. Antidater un `create_date`, lancer le cron à la main → purge effective.
10. Confirmer une adresse puis **ne pas** choisir de mot de passe, antidater
    `confirmed_date`, lancer le cron → le contact disparaît, et aucun
    `res.users` n'a jamais existé.
11. Même scénario, mais en rattachant d'abord un devis au contact → le contact
    est conservé et un avertissement apparaît dans le journal.
12. Même scénario sur une adresse qui existait **déjà** comme contact avant
    l'inscription → le contact est conservé (`partner_created` est faux).
13. Invitation depuis le back-office → parcours natif inchangé.
14. Multi-société : inscription sur le site A, confirmation, puis inscription
    sur le site B avec la même adresse → une seule et même connexion, et
    `company_ids` contient bien les deux sociétés.
12. Cocher « Politique d'inscription propre » sur une société avec une validité
    de lien différente → le délai appliqué est bien celui de la société.

## Points de vigilance en montée de version

* `//app[@name='base_setup']` sur la vue des réglages et `//sheet` sur la
  fiche société.
* `res.users.signup()` est surchargé pour le rattachement multi-société.
* `signup_prepare()` sur `res.partner` et la route `/web/signup?token=` :
  API d'`auth_signup`, recomparée en 20.0 et corrigée en 3.0.1 — voir
  « Correctifs de la 3.0.1 ». Le jeton n'étant plus un champ stocké, toute
  reprise de ce passage doit utiliser `_generate_signup_token()`.
* `ir.config_parameter` : `get_param()` n'existe plus depuis Odoo 20.
* Le paramètre `restrict_allowed` était livré à vide. En Odoo 20, une chaîne
  vide n'est pas un booléen lisible : la valeur de repli s'applique bien, mais
  le cœur journalise un avertissement à chaque lecture. Il est désormais livré
  à `False`. Le bloc de données étant en `noupdate="1"`, **une base déjà
  installée conserve l'ancienne valeur** : la corriger à la main dans
  Paramètres techniques → Paramètres système, ou décocher puis recocher
  « Limiter aux domaines autorisés » dans les réglages.
