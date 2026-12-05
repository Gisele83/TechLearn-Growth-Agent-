# Évaluation de maturité — en vue du déploiement

**Date :** 5 décembre 2026
**Portée :** branche `claude/zen-cannon-fi0kqj`, commit `7f83268`
**Méthode :** épreuves rejouées sur un conteneur neuf, sans réutiliser aucun
résultat des sessions précédentes. Lecture du code pour tout ce qu'une
épreuve ne couvre pas.

---

## Verdict

**Growth Agent est prêt à être déployé en interne, en mode simulé. Il n'est
pas prêt pour une campagne réelle.**

Ce verdict est le même qu'au terme du développement, et c'est en soi une
information : rien de ce qui a été livré depuis n'a dégradé l'ensemble, et
rien n'a levé les bloquants, parce qu'aucun d'eux ne dépend du code.

Sur les onze points qui séparent l'état actuel d'une première campagne,
**trois sont techniques et huit ne le sont pas.**

---

## Maturité par axe

L'échelle : **Mûr** (éprouvé, utilisable tel quel) · **Suffisant** (fait,
mais non éprouvé en conditions réelles) · **Insuffisant** (manque quelque
chose avant tout usage réel) · **Absent**.

| Axe | Niveau | Ce qui le fixe |
|---|---|---|
| Qualité du code et des épreuves | **Mûr** | 663 épreuves vertes ce jour sur conteneur neuf ; garde-fous de dérive entre langages ; défauts éprouvés par mutation |
| Sécurité applicative | **Mûr** | RBAC hiérarchique à quatre paliers, signatures de webhook, aucun secret, masquage à l'écriture |
| Parcours fonctionnel | **Suffisant** | Va de la découverte à la conversion, mais n'a jamais tourné sur des données réelles |
| Données personnelles et purge | **Suffisant** | Politique écrite, purge implémentée et éprouvée — **désactivée par défaut**, jamais exécutée en production |
| Exploitation (déployer, revenir en arrière) | **Insuffisant** | Procédure écrite et sauvegarde/restauration éprouvées, mais la procédure **cite un fichier qui n'existe pas** (F3) |
| Supervision | **Insuffisant** | Règles d'alerte écrites et testées ; **aucun destinataire configuré** — une alerte sans destinataire n'alerte personne |
| Fiabilité des indicateurs | **Insuffisant** | Honnêteté structurelle acquise, mais un motif de blocage est attribué au hasard sous concurrence (F1) |
| Intégrations extérieures | **Insuffisant** | Tout en doublure. SendGrid jamais éprouvé en réel ; D1, D3, D4 non autorisés |
| Conformité juridique | **Insuffisant** | Cadre camerounais non établi. Ce n'est pas un retard de développement |
| Organisation | **Insuffisant** | Approbateurs non nommés, suppléant non confirmé, destinataire d'alerte non nommé |

---

## Ce qui a été vérifié aujourd'hui

Tout ce qui suit a été rejoué sur un conteneur vide, dépendances
réinstallées depuis zéro.

| Épreuve | Résultat |
|---|---|
| Suite API | **602 réussies**, 5 ignorées, 7 désélectionnées, en 3 min 14 |
| Suite interface | **61 réussies** |
| `ruff check` et `ruff format --check` | propres |
| `tsc --noEmit` | propre |
| Construction de l'interface | 67 ko compressés |
| Recherche de secrets | aucun |
| PostgreSQL 16 réel, cluster temporaire isolé | **4 épreuves sur 5** (voir F1) |

Les 5 épreuves ignorées sont celles qui exigent un PostgreSQL ; je les ai
relancées séparément sur un cluster temporaire, socket Unix uniquement,
aucun port TCP, supprimé après usage. Les 7 désélectionnées portent le
marqueur `integration` : elles parlent à un vrai SendGrid et à un vrai CRM,
et n'ont donc **pas** été exécutées.

---

## Défauts relevés pendant cette évaluation

Six constats, aucun introduit par les livraisons récentes. Je les ai tous
vérifiés sur le code, pas déduits.

### F1 — Sous concurrence, le motif d'un envoi bloqué est tiré au sort

**Gravité : moyenne. Observabilité, pas correction.**

L'épreuve des douze travailleurs simultanés échoue environ une fois sur
deux. Ce qu'elle garantit tient à chaque exécution : **un seul envoi, un
seul appel au fournisseur, un seul événement en base.** Aucun message n'est
jamais parti deux fois.

Ce qui varie, c'est le motif du refus opposé aux onze perdants. Attendu :
`duplicate`. Obtenu : `duplicate` **et** `stale_inbox`, selon le hasard de
l'ordonnancement.

La cause est nette. Le contrôle 5 bis ne s'applique qu'à une relance :

```python
if contact_sends > 0:
    freshness = check_freshness(session, settings=settings, now=moment)
```

Dès que le gagnant a validé sa réservation, les perdants qui lisent après
lui voient un envoi antérieur à ce contact. Ils deviennent donc des
« relances », et le contrôle de fraîcheur du relevé les arrête **avant**
qu'ils n'atteignent l'étape où ils auraient été reconnus comme doublons.

Pourquoi cela compte au-delà d'une épreuve instable : ce motif alimente
l'écran « Envois bloqués, par motif » et la métrique
`growth_agent_sends_blocked_24h`. Un double-clic ou une reprise de tâche
s'afficherait donc comme **« Boîte de réponse non relevée »**. La direction
irait demander des comptes sur le relevé de la boîte, alors que la boîte
n'est pour rien dans l'affaire — et pourrait conclure que ce garde-fou est
bruyant, donc le relâcher.

**Correction proposée.** Reconnaître le doublon avant d'évaluer la
fraîcheur, ou porter dans le refus le motif réel plutôt que le premier
contrôle atteint.

### F2 — Les preuves PostgreSQL ne tournent jamais en intégration continue

**Gravité : moyenne.**

La chaîne d'intégration n'a pas de service PostgreSQL et ne pose pas
`GA_TEST_PG_URL`. Les cinq épreuves de concurrence et de reprise après
panne sont donc **systématiquement ignorées**, et la chaîne reste verte.

Ce sont pourtant les garanties les plus fortes du projet : SQLite sérialise
les écrivains et ne peut pas démontrer ce qu'elles démontrent. F1 explique
sans doute pourquoi elles n'ont jamais été branchées — mais une épreuve
instable est une raison de la réparer, pas de l'écarter.

### F3 — La procédure de déploiement cite un fichier qui n'existe pas

**Gravité : moyenne. Bloquant au moment du déploiement.**

`docs/03-deploiement.md` appelle `docker-compose.prod.yml` à deux reprises :
pour appliquer les migrations (étape de mise en service) et pour revenir en
arrière. Ce fichier n'existe nulle part dans le dépôt, et son contenu n'est
pas donné dans le document. Seul un `docker-compose.yml` local est présent.

La procédure n'est donc pas exécutable telle qu'elle est écrite — y compris
la procédure de retour arrière, c'est-à-dire précisément celle qu'on suit
sous pression.

### F4 — Un piège sur les devises, latent mais à 650 ×

**Gravité : moyenne. Inerte aujourd'hui, à corriger avant tout devis.**

Le catalogue tarifaire du Proposal Assistant est **en EUR**, en dur. Les
dossiers commerciaux, eux, sont en **XAF** :

```python
def _currency_for(session: Session, product_id: uuid.UUID) -> str:
    """Devise du produit. XAF au Cameroun, EUR en France — le catalogue
    tranche, pas le code."""
    product = session.get(Product, product_id)
    return getattr(product, "currency", "") or "XAF"
```

Le commentaire dit que le catalogue tranche. Il ne tranche rien :
**`Product` n'a pas de colonne `currency`**, ni dans le modèle, ni dans
aucune migration. Le `getattr` retourne donc toujours la chaîne vide, et la
fonction rend invariablement `XAF`.

Aujourd'hui, aucun indicateur ne somme de montants : le défaut dort. Il se
réveille le jour où quelqu'un reporte le total d'un devis — « 4 500 » — dans
le montant d'un dossier. Le système lira 4 500 XAF là où le devis disait
4 500 EUR, soit un rapport d'environ 650, sans la moindre alerte.

À noter au crédit du code : les tarifs sont marqués `is_provisional` et le
devis porte la mention « grille tarifaire provisoire, montants à confirmer
avant toute transmission ». L'honnêteté est là ; la cohérence des unités ne
l'est pas.

### F5 — Deux documents cités n'existent pas

**Gravité : faible.**

`docs/09-dossier-deploiement.md` et `docs/10-decisions-a-confirmer.md` sont
référencés depuis la chaîne d'intégration, `docker-compose.yml`,
`api/middleware.py` et `agents/proposal_assistant.py`. Ils ont vraisem-
blablement été renommés en `03-` et `04-` sans mise à jour des renvois.

Le renvoi le plus gênant est celui du Proposal Assistant : il pointe la
décision « grilles tarifaires » vers un document introuvable — c'est-à-dire
vers la décision même que F4 rend urgente.

### F6 — L'interface n'a aucun analyseur de style

**Gravité : faible.**

`package.json` déclare `"lint": "eslint src --max-warnings 0"`. ESLint n'est
pas dans les dépendances, aucun fichier de configuration n'existe, et la
chaîne d'intégration n'appelle jamais cette commande. Le contrôle est
annoncé et absent. Seul `tsc` passe sur le code de l'interface.

---

## Ce qui est réellement mûr

Un dossier qui n'énumère que des manques donne une image fausse. Ce qui
suit est solide, et vérifié.

**Les garde-fous sont fermés par défaut, tous.** Fournisseurs en doublure,
envoi réel désactivé, bac à sable SendGrid actif, purge désactivée,
simulation par défaut, clé du webhook vide, suivi d'ouverture désactivé.
Un déploiement accidentel n'envoie rien à personne.

**Les épreuves ne se contentent pas de passer.** Les défauts qu'elles
couvrent ont été reproduits avant d'être corrigés, et plusieurs garde-fous
ont été éprouvés en les neutralisant : signature de webhook, fenêtre
temporelle, rapprochement des identifiants de message, échelles de rôles
entre les deux langages, étapes et faits annexes lus par l'écran.

**L'honnêteté des indicateurs est une propriété du code, pas une intention.**
Aucune moyenne cumulée ; les taux par cohorte ; la médiane plutôt que la
moyenne ; « donnée insuffisante » plutôt que zéro ; les cohortes jeunes
signalées sans être masquées ; et chaque volume accompagné de son origine,
constatée ou déclarée.

**Les oppositions priment, partout.** Y compris sur les tâches confiées à
des personnes : un rendez-vous manqué ne produit plus « reprogrammer » pour
quelqu'un qui vient d'écrire STOP.

**La purge ne laisse pas de trace réidentifiante.** Un balayage de toutes
les tables, conservé comme épreuve, n'accepte une survivance que motivée
par écrit.

---

## Les onze points avant une campagne réelle

Dans l'ordre où je les traiterais.

### Bloquants non techniques — personne ne peut les lever à ma place

1. **Cadre juridique camerounais.** Rien ne part tant que la base légale de
   la prospection n'est pas établie. C'est le premier bloquant depuis le
   début.
2. **D2 — domaine d'expédition.** La demande est rédigée ; aucune
   modification DNS n'a été faite. Sans séparation, une campagne qui se
   passe mal dégrade la délivrabilité des courriels **transactionnels** de
   Maintrix et d'EduCore : convocations, notifications, factures. Le dommage
   toucherait des clients existants.
3. **Approbateurs nommés.** Aucun message ne peut être validé par un rôle
   abstrait.
4. **Destinataire des alertes nommé.** Les règles existent et sont
   éprouvées ; les champs de configuration sont vides.
5. **Suppléant du relevé de boîte.** Merveille Nguetse relève chaque jour
   ouvré. Une personne seule, sans suppléant confirmé, est un point unique
   de défaillance — et le garde-fou de fraîcheur suspendra les relances dès
   son premier congé.
6. **Grille tarifaire validée.** Les montants actuels sont des valeurs de
   démonstration, marquées comme telles.

### Bloquants techniques

7. **F3** — écrire `docker-compose.prod.yml`, ou corriger la procédure. Sans
   cela, ni la mise en service ni le retour arrière ne s'exécutent.
8. **F4** — trancher la devise avant qu'un seul devis ne circule.
9. **F1** — rendre le motif de blocage déterministe, avant que l'écran ne
   serve à décider.

### À faire juste avant la première campagne

10. **Brancher et éprouver le webhook SendGrid en réel.** Il est implémenté
    et couvert par 37 épreuves contre une doublure qui signe réellement,
    mais **il n'a jamais vu le vrai SendGrid**. Sans lui, tout ce qui suit
    le premier contact reste déclaratif, et l'écran le dira en toutes
    lettres.
11. **Activer la purge par étapes**, selon la procédure de mise en service
    de la politique de rétention.

### Arbitrages validés, non encore implémentés

Deux décisions prises lors de la dernière séance attendent leur
réalisation : le filtrage côté API du bloc nominatif « actions en retard par
personne », et la borne de conservation sur l'adresse portée par les jetons
de désinscription. Ni l'un ni l'autre n'est bloquant pour un usage interne.

---

## Ce que cette évaluation ne couvre pas

- **Aucune épreuve en charge.** Les volumes visés sont faibles et
  l'architecture l'assume explicitement, mais rien ne l'a mesuré.
- **Aucun déploiement réel.** Les images se construisent ; elles n'ont
  jamais tourné sur un serveur.
- **Aucune revue de sécurité extérieure.** Les contrôles sont éprouvés par
  les épreuves du projet, c'est-à-dire par leur auteur.
- **Aucune épreuve de bout en bout pilotée par navigateur.** Les captures
  sont reproductibles ; le parcours ne l'est pas automatiquement.
- **Aucune donnée réelle n'a été manipulée**, ni celles de Maintrix, ni
  celles d'EduCore, ni aucun secret de production.

---

## En une phrase

Le logiciel est en avance sur l'organisation qui doit s'en servir : la dette
restante est principalement une dette de décisions, et les trois défauts
techniques à corriger tiennent en quelques heures de travail chacun.
