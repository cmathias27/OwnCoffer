# Nouveautés

Les versions suivent le [versionnage sémantique](https://semver.org/lang/fr/). L'image Docker de chaque version est `ghcr.io/cmathias27/owncoffer:<version>` ; l'installation et la mise à jour sont décrites dans [docs/INSTALLATION.md](docs/INSTALLATION.md).

## 1.39.1 (décembre 2026)
### Test de restauration : plus de volume Docker oublié
- **Espace disque** : le test de restauration de chaque nuit supprime désormais le volume de sa base jetable. Il en laissait un d'environ 56 Mo à chaque passage.
- Les volumes déjà laissés par les versions précédentes ne sont pas supprimés automatiquement.

## 1.39.0 (novembre 2026)
### Débit différé configuré et sélection multi-comptes dans le budget (décision 0052)
- **Cycle de débit différé et en-cours** : configuration du jour d'arrêté (ex. 28) et du jour de prélèvement (ex. 4) sur les comptes de type carte à débit différé. Le solde du compte n'affiche que l'en-cours de la période active en cours.
- **Prélèvement en attente** : entre la date d'arrêté et la date de prélèvement, affichage distinct du prélèvement du cycle précédent en attente de débit sur le compte courant lié.
- **Sélection multi-comptes dans le budget** : possibilité de filtrer simultanément sur plusieurs comptes (ex. compte courant + carte débit différé) dans les écrans Budget, Comparaison, Bilan et leurs points d'accès.

## 1.38.0 (novembre 2026)
### Solde prévu : paie repérée et fin de mois
- **Paie repérée** : quand la paie arrive chaque mois sur le compte (même libellé, montant proche, vers le même jour, au moins trois mois de suite) sans être une opération prévue, le solde prévu la propose. « Ajouter à la prévision » ouvre le formulaire pré-rempli à vérifier ; « Ignorer » ne la propose plus sur cet appareil. Repérage fait par le moteur, sans IA.
- **Repère de fin de mois** : trait pointillé sur la courbe à chaque fin de mois, nommé dans l'info-bulle, et solde prévu à la prochaine fin de mois sous le solde de fin. Au choix sur l'appareil : fin du **mois de budget** (veille du jour de début du mois du foyer) ou du **mois civil**.

## 1.37.0 (novembre 2026)
### Audit de cohésion, sécurité et robustesse
- **Résilience de l'interface** : fiabilisation des actions asynchrones dans l'application Flutter avec vérification du montage des composants, gestion explicite des erreurs réseau sur la configuration 2FA, et affichage systématique des erreurs utilisateur lors des mutations.
- **Sécurité et intégrité serveur** : suppression des fuites potentielles de mots de passe ou tokens dans les journaux de session, validation stricte de l'état des invitations lors de la révocation, et transmission exacte des erreurs d'authentification double facteur.
- **Précision financière** : fiabilisation des calculs d'opérations planifiées et du montant périodique dans la simulation de contrats à intervalles espacés.
- **Isolation renforcée** : couverture complète des tests d'isolation (décision 0016) sur l'ensemble des points d'accès des opérations et invitations.
- **Outillage** : alignement des vérifications locales pré-push (`tool/check.sh`) avec la CI (contrôle des migrations SQLite autonomes et traductions).

## 1.36.0 (novembre 2026)
### Opérations et catégories hors solde — débit différé (décision 0051)
- **Débit différé sans doublon** : le total mensuel prélevé en fin de mois pour régler une carte à débit différé n'est plus déduit du solde du compte par défaut, évitant le double débit avec les paiements carte individuels.
- **Catégories hors solde** : toute catégorie peut être exclue du solde des comptes (« Exclure du solde des comptes » dans Catégories). La catégorie standard « Débit différé de carte » est hors solde par défaut.
- **Dérogation par opération** : dans le détail d'une opération (Suivi > Prise en compte dans le solde), choisissez entre « Selon la catégorie », « Déduite du compte (incluse) » ou « Hors solde (non déduite) ».
- **Repérage visuel** : badge « Hors solde » affiché sur les opérations et catégories exclues du solde.

## 1.35.0 (novembre 2026)
### Projets, patrimoine, dépenses à plusieurs et suivi (décision 0050)
- **Projets** (Prévoir) : projets d'épargne avec la somme à mettre de côté chaque mois pour tenir la date ; grosses dépenses de l'année (annuelles, semestrielles, trimestrielles) **lissées** en mensualités.
- **Patrimoine** (Prévoir) : patrimoine net (comptes + biens déclarés − crédits restant dus) ; **livrets réglementés** (Livret A, LDDS, LEP, Livret jeune) avec plafond et intérêts estimés par quinzaine ; **santé financière** notée sur 100 (épargne de précaution, taux d'épargne, endettement, régularité) ; **bilan de l'année** avec les montants des catégories utiles à la déclaration de revenus.
- **À plusieurs** (Argent) : dépenses partagées entre membres, le moins de remboursements possible pour être quittes, **pot commun** au prorata des revenus.
- **Suivi** (Papiers) : **remboursements attendus** reconnus à leur arrivée, **contrats** avec le dernier jour pour résilier, **événements** regroupant leurs opérations, **rappels** personnels ; notifications à l'échéance.
- **Clôture des mois** (Budget, administrateur) : les opérations des mois vérifiés ne peuvent plus être modifiées ni reclassées ; les imports continuent.
- **Vues enregistrées** dans Opérations : une recherche et des filtres retrouvés en un geste.
- Trois nouveaux widgets d'Accueil : **Projets**, **Patrimoine**, **Santé financière**.
- L'export et le transfert de données reprennent toutes ces nouveautés.

## 1.34.0 (novembre 2026)
### Widgets Mois écoulé, Comparaison et Tendances (décision 0049)
- **Mois écoulé** : le bilan du dernier mois terminé sur l'Accueil (ce qui est resté, le mois d'avant, objectifs dépassés, frais bancaires, plus grosse dépense) ; un toucher ouvre son Bilan du mois.
- **Comparaison** : ce mois-ci face à la moyenne des trois mois précédents, catégorie par catégorie, en hausse et en baisse.
- **Tendances** : revenus et dépenses des six derniers mois en barres, avec la moyenne des mois terminés.
- Correction : le Bilan du mois et le choix de période ne débordent plus sur un écran étroit.

## 1.33.0 (novembre 2026)
### Coût et volume de l'IA par fonction (décision 0048)
- **Assistant : réglages** montre votre **consommation de l'IA** ce mois-ci et le mois précédent, par fonction (Discussion, Tickets et factures, Documents de crédit) : demandes, jetons envoyés et reçus, et coût estimé.
- **Administration > IA** : deux **prix facultatifs** par fournisseur (million de jetons envoyés, million de jetons reçus) et la **consommation de tout le serveur** sur six mois, par fournisseur et par fonction, avec le nombre d'utilisateurs ; jamais le détail d'un utilisateur.
- Le coût est calculé par le serveur sur les totaux du mois, en entiers ; c'est un repère, le plafond reste compté en demandes. Les demandes en échec sont comptées aussi.

## 1.32.0 (novembre 2026)
### Widget « Répartition des dépenses » (décision 0047)
- Nouveau widget de l'Accueil : le **camembert des dépenses du mois** par catégorie, comme la vue Camembert de Budget (petit : l'anneau ; moyen et grand : la légende avec les pourcentages).
- Correction : « Ce mois-ci » en grand affiche de nouveau les catégories où vous dépensez le plus.

## 1.31.0 (novembre 2026)
### Toutes les fonctions en widgets (décision 0046)
- **Chaque fonction de l'application peut devenir un widget** de l'Accueil : Rechercher, Saisir une opération, Scanner un ticket, Catégories, Règles, Membres, Exporter mes données, Sécurité, Assistant, Applications, Affichage, Aide, Raccourcis clavier, Donner un avis, Administration du serveur. Un toucher ouvre la fonction.
- Deux nouveaux widgets vivants : **Objectifs du budget** (reste sur les objectifs du mois, objectifs dépassés, catégories proches de leur limite) et **Récapitulatif** (les 30 prochains jours en bref).
- Le catalogue « Ajouter un widget » sépare les résumés des pages et les raccourcis ; seules les fonctions permises à l'utilisateur sont proposées.

## 1.30.0 (novembre 2026)
### L'Accueil en widgets (décision 0045, remplace 0044)
- L'Accueil devient une **grille de widgets** : deux colonnes sur un téléphone, quatre sur un grand écran. Chaque widget est **petit, moyen ou grand** et se pose **sur la case de votre choix** ; les cases vides restent vides.
- **Un widget par page** en plus des cartes d'avant : Comptes, Prévision (courbe des 30 jours), Opérations récentes, À classer, Abonnements, Crédits, Factures, Imports, Notifications. Chacun montre un **résumé vivant** de sa page, plus détaillé quand il est plus grand, et l'ouvre d'un toucher.
- **Modifier l'accueil** (ou un appui long sur un widget) : glisser un widget par sa poignée, changer sa taille, le déplacer d'une case par son menu, le retirer, **ajouter un widget** depuis le catalogue ; « Rétablir », « Annuler », « Terminé ».
- La disposition est gardée sur l'appareil, une pour le téléphone et une pour le grand écran ; le choix fait en 1.29.0 est repris.

## 1.29.0 (novembre 2026)
### Accueil personnalisable (décision 0044)
- **Personnaliser l'accueil**, en bas de l'Accueil : cochez les cartes à afficher (Pépite, Tout va bien ?, Premiers pas, À surveiller, Conseils du moment, Total des comptes, Reste à vivre, Bilan du mois, Cette semaine, Ce mois-ci) et faites-les glisser pour choisir leur ordre. « Rétablir » revient à l'Accueil d'origine.
- Le choix est gardé sur l'appareil, comme le mode simple ; rien n'est envoyé au serveur.

## 1.28.0 (novembre 2026)
### Crédits : indemnité de remboursement anticipé (décision 0043)
- La simulation d'un remboursement anticipé montre l'**indemnité** et l'**économie nette**, calculées par le moteur.
- La clause de l'offre de prêt (mois d'intérêts et/ou pourcentage de la somme remboursée) se saisit dans la fiche du crédit ou est **lue par l'IA** dans l'offre et proposée dans Mon conseiller.
- Jamais au-delà du maximum légal : prêt immobilier, 6 mois d'intérêts et au plus 3 % du capital dû ; crédit à la consommation, 1 % (0,5 % la dernière année), au plus les intérêts économisés, rien jusqu'à 10 000 € sur 12 mois. Sans clause connue, ce maximum est montré. Rien sur un crédit renouvelable ni un paiement en plusieurs fois.
- L'outil de simulation de l'assistant donne aussi l'indemnité.

## 1.27.0 (novembre 2026)
### Crédits : tableau d'amortissement lu en entier (décision 0042)
- **Report d'échéances (pause)** dans « Ajouter un changement » : nombre de mois, puis intérêts payés (report partiel) ou rien payé (report total, les intérêts s'ajoutent à ce qui reste dû). Le crédit finit d'autant plus tard ; l'échéancier marque les mois en pause.
- **Tableau de la banque lu en entier** : l'IA recopie chaque ligne (jusqu'à 12 pages, au lieu de 5). Le moteur, sans IA, compare chaque échéance à son calcul et **en déduit les changements** (nouveau taux, nouvelle mensualité, pause, remboursement anticipé, avec leur date), proposés dans Mon conseiller comme les changements du crédit. Ceux que vous aviez saisis avant la première ligne lue sont gardés.
- Une ligne que rien n'explique (chiffre mal lu) est signalée, jamais devinée ; Mon conseiller montre les échéances lues, les changements trouvés et les écarts restants.
- La ligne 1 du tableau donne les intérêts intercalaires de la première échéance.

## 1.26.0 (novembre 2026)
### Refonte de l'interface (décision 0041)
- **Cinq rubriques** partout (Accueil, Argent, Prévoir, Papiers, Conseiller), en onglets quand une rubrique a plusieurs écrans, avec un **fil d'Ariane** (« Prévoir › Crédits › Maison »). Les écrans rares passent dans **Réglages** ; en haut ne restent que le foyer, la recherche, la cloche et Réglages.
- **Mon conseiller en avant** : une rubrique à part, avec le nombre de conseils nouveaux depuis la dernière visite, et une carte « Conseils du moment » sur l'Accueil.
- **Recherche globale** (touche `/`) : opérations de tous les comptes visibles, crédits, factures et fonctions de l'application (« exporter », « mot de passe »…). Hors ligne, les fonctions seules.
- **Bouton « + »** : saisir une opération, scanner un ticket, importer un relevé.
- **Accueil « tout va bien ? »** : une phrase de synthèse, les points à regarder triés par urgence (découvert, échéance de crédit non prélevée, opérations à classer, hausse d'abonnement, nouveaux conseils), ce qui va bien replié, et **Premiers pas** en trois étapes pour bien démarrer.
- **« Pourquoi ce chiffre ? »** sous le total des comptes, le reste à vivre, le bilan et le solde prévu ; un petit **?** sur les cartes principales ; des **pages vides qui disent quoi faire**.
- **Budget** : barre de période (ce mois, mois précédent, cette année), la vue du mois d'abord et l'analyse derrière « Voir le détail ». **Fiche crédit en onglets** : Résumé, Échéancier, Opérations, Documents, Simuler. Le compte choisi est gardé d'un écran à l'autre.
- **Notifications filtrées** : alertes, conseils, système.
- **Confort** : mode simple, grand texte et contraste élevé dans Réglages ; glisser une opération sur téléphone (droite : classer, gauche : ouvrir) ; raccourcis clavier `/`, `N`, `1` à `5`, `?`.
- Libellés plus simples (« Solde prévu » au lieu de « Prévisions ») et aide mise à jour.

## 1.25.0 (novembre 2026)
### Crédits : échéances rapprochées des prélèvements (décision 0040)
- **Chaque échéance vérifiée** : sur la fiche d'un crédit lié à un compte, le moteur compare l'échéancier aux prélèvements réels et signale une échéance **sans prélèvement**, **prélevée deux fois**, **d'un autre montant** (avec les deux montants), ou un prélèvement loin de toute échéance.
- Seule la période des relevés importés est vérifiée ; un retard de quelques jours ou un centime d'arrondi ne sont pas signalés, l'assurance prélevée à part non plus.
- Calcul du moteur, sans IA, avec la période et la méthode affichées ; le tableau de la banque fait foi.

## 1.24.0 (novembre 2026)

### Scan des tickets : recadrage automatique (décision 0039)
- **Ticket trouvé seul** : quand le papier est trouvé à coup sûr sur la photo, il est aussitôt redressé et rendu lisible ; il reste à le garder, ou à ajuster les coins s'il manque un morceau.
- **Ticket de travers** : les bords sont trouvés même pour un ticket tourné ou posé en biais.
- **Photo floue signalée** : « La photo semble floue », avec « Reprendre la photo » quand elle vient de l'appareil photo.
- **Plus lisible** : l'ombre du téléphone et l'éclairage d'un seul côté sont égalisés, l'impression thermique pâlie redevient foncée.
- Tout se fait sur l'appareil (web, Android, Windows), sans service Google ni envoi.

## 1.23.0 (novembre 2026)

### Hors-ligne : saisie sans réseau (décision 0038)
- **Applications Windows et Android connectées à un serveur** : une opération saisie à la main quand le serveur ne répond pas est gardée sur l'appareil (chiffrée sous Windows), puis envoyée toute seule dès qu'il répond à nouveau.
- **Jamais en double** : chaque opération porte un identifiant créé sur l'appareil ; le serveur ne la crée qu'une fois, même si la réponse s'est perdue.
- **Page « À synchroniser »**, ouverte depuis la ligne affichée sous le bandeau : opérations en attente et opérations refusées par le serveur, avec la raison, à renvoyer ou abandonner. Rien n'est perdu en silence ; la déconnexion demande avant d'effacer ce qui n'est pas parti.
- Modifier ou supprimer reste impossible hors ligne : aucun conflit possible entre deux appareils.
- Opérations : la page ne signale plus d'erreur quand les catégories ne peuvent pas être lues hors ligne.

## 1.22.0 (novembre 2026)

### Hors-ligne : consultation sans réseau (décision 0037)
- **Applications Windows et Android connectées à un serveur** : quand le serveur ne répond pas (pas de réseau, serveur de la maison éteint), les dernières données lues restent consultables : comptes, opérations, prévisions, récapitulatif, factures, crédits, notifications…
- **Bandeau « Serveur injoignable : données du …, en lecture seule »** au-dessus de toutes les pages ; les modifications échouent comme avant, rien n'est enregistré en douce.
- **Copie protégée** : chiffrée sous Windows (clé gardée par Windows), dans le dossier privé de l'application sous Android ; gardée 30 jours au plus, effacée à la déconnexion et au changement de serveur. L'application web ne garde toujours rien.

## 1.21.0 (novembre 2026)

### Scan des tickets : pré-remplissage et opération créée depuis le ticket (décision 0036)
- **Ticket lu à l'envoi** : sur Android, une photo de ticket ajoutée aux factures à rattacher est lue sur le téléphone (sans IA, sans réseau) ; montant, date et commerçant arrivent pré-remplis dans la fenêtre de vérification. Ailleurs, ou si rien n'est lu, la saisie à la main reste proposée.
- **Rapprochement** : ces indices servent à proposer l'opération bancaire correspondante, le ticket joint comme justificatif.
- **Créer l'opération depuis le ticket** : pour un achat en espèces ou sur un compte non importé, un bouton crée la dépense pré-remplie (compte, date, montant, libellé, catégorie ou règles du groupe) et y joint le ticket.

## 1.20.0 (novembre 2026)

### Récapitulatif mensuel (décision 0035)
- **Les 30 prochains jours sur une page**, depuis la carte « À surveiller » de l'accueil : pour chaque compte courant, solde du jour, solde prévu dans 30 jours, point bas, passage sous le seuil d'alerte, sorties et entrées prévues, échéances en retard.
- **Alertes non lues, propositions en attente et hausses d'abonnement annoncées** rassemblées sur la même page, chacune menant à sa page pour agir.
- **Explication par l'IA, facultative** : si une IA est configurée, un bouton lui demande d'expliquer les chiffres calculés par OwnCoffer, sans les refaire.

## 1.19.0 (novembre 2026)

### Abonnements mis en évidence et hausses de prix (décision 0034)
- **Filtre « Abonnements » dans Opérations** : total mensuel des abonnements actifs et leur nombre en tête de liste, avec un lien vers la page Abonnements.
- **Hausse constatée** : une opération d'abonnement plus chère que prévu porte un badge « Hausse +X » ; sa fiche propose de mettre l'abonnement au nouveau montant en un geste.
- **Hausse annoncée** : sur un abonnement, « Prévoir une hausse de prix » enregistre une date et un nouveau montant (fin de promotion, tarif annoncé). Le rappel s'affiche dans Opérations, la page Abonnements et la fiche ; « Appliquer » le reporte sur l'abonnement le jour venu.

## 1.18.0 (novembre 2026)

### Chiffrement de la base en mode autonome (décision 0033)
- **Base chiffrée sur le disque** : le fichier SQLite du mode autonome est chiffré avec SQLite3 Multiple Ciphers (AES-256).
- **Clé sécurisée sous Windows** : générée au premier lancement et conservée dans le gestionnaire d'identifiants Windows (Credential Manager), jamais écrite en clair à côté de la base. Android protège quant à lui le dossier privé avec le chiffrement de l'appareil.
- **Migration automatique** : une base créée avec une version précédente est chiffrée sur place au premier démarrage sans perte de données.
- **Sauvegardes portables** : les sauvegardes locales ou vers un dossier restent scellées par votre phrase secrète et restaurables sur n'importe quel appareil.
- **En cas de clé perdue** : si le fichier chiffré ne peut plus être ouvert (ex. réinitialisation des identifiants Windows), « Repartir de zéro » archive le fichier sans rien effacer pour permettre une restauration propre.

## 1.17.0 (novembre 2026)

### Mises à jour des applications depuis l'application (décision 0032)
- **« Installer »** dans la bannière « Nouvelle version » et la page Applications : la version du serveur est téléchargée depuis GitHub, vérifiée avec `SHA256SUMS` (fichier effacé s'il ne correspond pas), puis installée.
- **Android** : nom du paquet, version et **clé de signature** comparés à l'application installée avant d'ouvrir l'installateur d'Android (qui demande de confirmer) ; autorisation « installer des applications » demandée la première fois.
- **Windows** : la nouvelle version est décompressée à côté, OwnCoffer se ferme, remplace son dossier et se relance ; l'ancien dossier est gardé jusqu'au lancement suivant. Refusé si le dossier de l'application contient d'autres fichiers : rien de l'utilisateur n'est déplacé ni effacé.
- **Mode autonome** : « Rechercher une nouvelle version » (page Applications) demande la dernière version à GitHub, seulement quand vous cliquez.
- Chaque échec a son message et « Télécharger à la main ».

## 1.16.0 (novembre 2026)

### « Ton année avec Pépite » (décision 0031)
- **Le bilan de ton année**, raconté par Pépite : semaines de comptes, graines gagnées, nouveaux badges, défis du mois réussis, objectifs tenus (en % des mois suivis), catégorie la mieux tenue, abonnements arrêtés et ce qu'ils coûtaient par mois et sur un an.
- **Quand** : l'année en cours dès le 1er décembre, l'année passée tout le mois de janvier sur l'accueil, puis chaque année reste dans **Pépite et ma réserve**.
- Calculé par OwnCoffer d'après tes propres actions et les comptes que tu vois, jamais par une IA ; aucune comparaison avec personne.

## 1.15.0 (novembre 2026)

### Le défi du mois de Pépite (décision 0030)
- **Un petit défi par mois, si tu veux** : dans **Pépite et ma réserve**, choisis parmi ranger 20 opérations, rattacher 5 factures, créer 3 règles de classement, déclarer 2 abonnements ou te fixer un objectif.
- **Pépite le suit toute seule** : la barre avance avec ce que tu fais, sur n'importe quel appareil, à partir du moment où tu l'as choisi.
- **Réussi : 10 graines**, une fois par mois, annoncées par Pépite. Abandonné ou pas fini : rien n'est perdu. Aucun défi ne porte sur un montant.
- **Désactivable** sur chaque appareil : « Proposer un défi chaque mois ».

## 1.14.0 (novembre 2026)

### Pépite remarque toute seule ce que tu fais (décision 0029)
- **Étapes cochées automatiquement** : un relevé importé, une opération vérifiée ou modifiée, la prévision ouverte — sur n'importe quel appareil pour les deux premières.
- **Semaine comptée toute seule** dès que les trois étapes sont vues : Pépite fête ça sans attendre « Fêter ça » (10 graines, une fois par semaine).
- **Badges annoncés en chemin**, dès qu'ils sont gagnés.

## 1.13.1 (novembre 2026)

### Android : import de relevés
- **Choix du compte conservé** : changer de compte dans l'écran d'import ne vide plus le fichier partagé ou choisi ; l'aperçu est refait pour le nouveau compte (doublons propres à chaque compte).
- **Sélecteur de fichiers** : pour un relevé, il s'ouvre directement sur le dossier **Téléchargements** au lieu de « Récents », qui peut omettre les fichiers `.qif` et `.ofx` (type inconnu d'Android).

## 1.13.0 (novembre 2026)

### La boutique de Pépite
- **Les graines se dépensent** (décision 0028, points 4 et 5) : depuis **Pépite et ma réserve**, une boutique propose 7 **accessoires** (écharpe, lunettes, bonnet, casquette, nœud papillon, fleur, sac à dos), portés un à la fois, et 6 objets pour le **terrier** (coussin, tournesol, roue, cabane, lanterne, tapis), installés autour de Pépite autant qu'on veut.
- **Le total gagné ne baisse jamais** : la réserve garde le total des graines gagnées et compte à part celles dépensées ; la boutique affiche les graines à dépenser.
- **Essayer avant d'acheter** : toucher un accessoire le montre sur Pépite ; l'achat demande confirmation. Pépite porte son accessoire partout où elle apparaît (accueil, rituel, panneau de discussion).
- **Vérifié par le serveur** : objet du catalogue, pas déjà acheté, assez de graines. Le **sac à dos** ne s'achète que dans l'application Android ou Windows (ou la version autonome), puis se voit partout.
- **Version autonome** : la migration vers un serveur emporte les objets et les graines dépensées, dans la limite des graines gagnées.
- Nouvelle table `pepite_items` et colonne `spentSeeds` ; migrations PostgreSQL et SQLite.

## 1.12.0 (novembre 2026)

### Pépite, interface universelle de l'IA et des conseils d'application
- **Mascotte Pépite comme interface unique** : remplacement du bouton de discussion flottant en bas à droite par l'avatar animé de Pépite sur toutes les pages.
- **Poses dynamiques de Pépite** : *coucou* au repos, *encouragement* lorsqu'elle réfléchit ou interroge le moteur financier, *joyeuse* en cas de réponse non lue ou d'astuce contextuelle disponible.
- **Regroupement visuel des conseils** : suppression de l'encart supérieur d'astuce et du bouton d'en-tête sur l'accueil ; le rituel hebdomadaire reste sur le tableau de bord, et les astuces contextuelles « Le savais-tu ? » s'ouvrent à la demande directement dans le panneau de Pépite avec accès direct à l'aide.
- **Mode hors-ligne / sans IA** : même lorsqu'aucun fournisseur IA n'est configuré, Pépite reste accessible pour expliquer l'application, guider avec les astuces de la page en cours et naviguer dans l'aide.
- **Personnalité de Pépite** : consigne système mise à jour pour donner à l'assistant IA la voix chaleureuse et bienveillante de la mascotte, tutoyant l'utilisateur et sobre en cas de découvert.

### Android : import direct de fichiers de relevés
- **Ouverture directe** depuis les téléchargements ou une autre application via le menu Partager / Ouvrir avec (intents `ACTION_VIEW` et `ACTION_SEND` pour les fichiers `.qif`, `.ofx` et `.csv`), basculant automatiquement vers l'onglet d'import avec prévisualisation.
- **Sélecteur de fichiers Android** : contournement des restrictions de types MIME sur Android pour sélectionner sans blocage les fichiers `.qif` et `.ofx`.

## 1.11.0 (novembre 2026)

### Nouveaux badges de Pépite : silhouettes et indices
- **16 nouveaux badges** (décision 0028, point 1), 5 graines chacun :
  - **Découverte** : *Bien rangé* (10 règles de classement créées), *Voyant* (première opération prévue saisie), *Archiviste* (10 factures rattachées à une opération), *Maître des prêts* (un prêt avec son tableau d'amortissement), *Chasseur d'abonnements* (3 abonnements réguliers déclarés) ;
  - **Sécurité** : *Coffre-fort* (double authentification activée), *Pattes de velours* (déverrouillage par empreinte ou Windows Hello sur l'appareil), *Prévoyant* (première sauvegarde chiffrée réussie), *Vigilant* (alerte de connexion consultée) ;
  - **Rapprochement** : *Au centime près* (solde rapproché sans écart avec la banque), *Bilan du mois* (revue de fin de mois consultée 3 mois) ;
  - **Objectifs** : *Premier cap* (premier objectif de dépenses fixé), *À mi-chemin* (mi-mois passé en tenant son cap), *Objectif tenu* (mois complet sans dépasser son objectif), *Coup de ciseaux* (un abonnement résilié ou terminé) ;
  - **Foyer** : *En équipe* (un proche invité dans son groupe).
- **Aucun badge ne dépend d'un montant** : les objectifs sont mesurés en pourcentage du cap fixé.
- **Silhouettes et indices** (décision 0028, point 3) dans **Pépite et ma réserve** : chaque badge à gagner affiche une silhouette avec son icône caractéristique et un indice pour faire découvrir les fonctions de l'application ; le badge obtenu affiche le trophée doré.
- Nouvelle table `pepite_marks` gardant les actions sans autre trace (revues du mois, alertes de connexion ouvertes, faits validés par l'appareil) ; migrations PostgreSQL et SQLite.

## 1.10.0 (novembre 2026)

### Pépite conseille sur l'application
- **« Bien démarrer »** (décision 0028) : la liste de ce qui rend l'application utile, chaque étape cochée d'après vos données : un premier relevé importé, une règle, une opération prévue, un objectif, la double authentification, le déverrouillage par empreinte ou Windows Hello, la sauvegarde chiffrée (version autonome), une application installée, le rappel du rituel, les membres du foyer. **« Ouvrir »** mène à la page de chaque étape. Une carte sur l'accueil la propose tant qu'il reste des étapes ; **« Pas maintenant »** la retire pour de bon, la liste reste dans **Pépite et ma réserve**.
- L'administrateur du serveur a sa propre liste : sauvegardes récentes, test de restauration, mises à jour automatiques, invitations, assistant IA, proxy.
- **« Le savais-tu ? »** : à la première visite d'une page, Pépite y donne une astuce (vingt pour commencer), **une par jour au plus** ; **« Compris »** ou **« En savoir plus »** (sa page d'aide), et elle ne revient plus, sur aucun appareil. **« Afficher les astuces »** les coupe sur cet appareil, à part de **« Afficher Pépite »**.
- Des conseils sur l'application, jamais sur l'argent (qui reste à Mon conseiller), choisis d'après vos données, jamais par une IA ; une phrase sobre quand un compte est à découvert.

## 1.9.0 (novembre 2026)

### Pépite part en voyage
- Dans un navigateur, **Pépite propose d'installer l'application** Android ou Windows à qui n'en a jamais utilisé (décision 0027) : une carte sur l'accueil, un jour par semaine au plus ; un mot à la fin du rituel ; un **bandeau** sur un téléphone Android, reconnu par le navigateur lui-même (rien n'est envoyé). **Plus tard** l'oublie une semaine, **Ne plus proposer** pour de bon, sur cet appareil ; rien quand un compte est à découvert, ni quand Pépite est masquée.
- La page **Applications** montre, dans un navigateur, ce qu'elles ajoutent : rappel du rituel, empreinte ou Windows Hello, mode autonome.
- Nouveau badge **Pépite nomade** (5 graines) : la première session dans l'application Android ou Windows, ou dans la version autonome.

## 1.8.0 (novembre 2026)
### Sécurité : lieux et alertes de connexion
- **Mes sessions** montre la **ville et le pays approximatifs** de chaque session (décision 0027), trouvés dans une base installée avec le serveur (DB-IP Lite City, licence CC BY 4.0) : aucun service extérieur n'est interrogé ; sans base, le lieu reste « inconnu ».
- **Alertes de connexion** sur vos autres appareils :
  - **nouvel appareil** : une application ou un navigateur jamais vus pour vous dans cette ville ;
  - **pays inhabituel**, mis en évidence, aussi quand une session ouverte y change d'adresse ;
  - « **C'est vous ?** » : **Oui**, ou **Non, déconnecter**, qui ferme la session et propose de changer le mot de passe ; une adresse IP déjà bloquée est signalée.
- **À propos et licences** en bas de la page d'aide.
- L'image Docker grossit d'environ 130 Mo (la base des lieux) ; `OWNCOFFER_GEOIP_DB=` (vide) désactive la recherche des lieux.

## 1.7.0 (novembre 2026)
### Sécurité : mes sessions
- **Mes sessions** dans **Sécurité** (décision 0027) : chaque appareil ou navigateur où vous êtes connecté, avec l'application (Android, Windows, navigateur), sa version, l'adresse IP, depuis quand et la dernière activité ;
  - **fermer** une session ou **toutes les autres** ; **renommer** un appareil pour le reconnaître ;
  - une session fermée (ou un compte bloqué) est refusée **dans les 30 secondes**, sans attendre la fin de son jeton ;
  - l'administrateur du serveur voit les sessions de chaque compte avec l'**IP masquée** (bouton **Sessions** de l'onglet Utilisateurs) et peut les fermer ; la personne est prévenue par une notification ;
  - les chiffres de l'administration comptent les personnes qui utilisent les applications Android et Windows ;
  - ces informations font partie de l'export et sont effacées 30 jours après la fin de la session ; rien de tout cela dans la version autonome.
## 1.6.0 (novembre 2026)
### Pépite, la mascotte
- **Pépite**, un hamster, vous accompagne pour faire vos comptes **chaque semaine** (décision 0026) :
  - sur la page d'accueil, un rituel en 4 étapes d'une dizaine de minutes : importer les relevés, vérifier les opérations, regarder la prévision, fêter ça ;
  - une **réserve de graines** (10 par semaine faite, 5 par badge) et des **badges** (premier relevé, 4, 12, 26 et 52 semaines, un an ensemble), gardés par le serveur, sur l'appareil dans la version autonome et emportés par la migration vers un serveur ;
  - des semaines, pas une série de jours : une semaine manquée n'efface rien, la réserve ne se vide jamais ;
  - **Plus tard** reporte le rappel au lendemain ; **rappel par notification** en option sur Android et Windows (jour et heure au choix) ;
  - des messages toujours bienveillants, sobres quand un compte passe sous zéro, jamais écrits par une IA ;
  - Pépite fait la sieste sur l'écran de verrouillage ; on peut le masquer dans **Pépite et ma réserve** (menu du compte).
## 1.5.0 (novembre 2026)

### Sécurité

- **Verrouillage automatique** (décision 0025), désactivé par défaut, à activer dans **Sécurité** :
  - après 15 minutes sans utilisation (ou 5, 30, 60), l'écran est masqué ; la session reste ouverte et ce qui était en cours continue ;
  - déverrouillage par le mot de passe du compte (vérifié par le serveur), ou par l'empreinte ou le code du téléphone sur Android, Windows Hello sur Windows ; proposé après le premier déverrouillage ;
  - bouton **Verrouiller maintenant** dans le menu ;
  - déconnexion complète après 5 mots de passe erronés ou 8 heures de verrouillage ; recharger la page ne lève pas le verrou ;
  - version autonome : déverrouillage par l'appareil uniquement ;
  - option **Masquer l'écran hors du premier plan** (bloque aussi les captures d'écran sur Android).
- Un appareil inutilisé pendant **30 jours** doit se reconnecter (14 jours auparavant).

## 1.4.7 (novembre 2026)

### Crédits

- **Saisie des intérêts intercalaires** dans la fiche du prêt :
  - **Date de déblocage des fonds** (facultative) : si les fonds ont été versés avant le mois précédant la première échéance, OwnCoffer calcule les intérêts intercalaires et les applique à la première échéance ;
  - **Intérêts de la 1ʳᵉ échéance** (facultatif) : permet de renseigner le montant exact indiqué par la banque sur le contrat ou l'échéancier si les règles de calcul diffèrent.
- **Prélèvements prévisionnels et rapprochement exacts** :
  - la première échéance intercalaire est projetée dans le solde prévisionnel avec son montant exact (mensualité + intérêts intercalaires + assurance) ;
  - les échéances ajustées (dernière échéance avec arrondi, échéances consécutives à un changement de taux ou une renégociation) sont également prises en compte avec leur montant réel ;
  - le calendrier des échéances affiche le montant exact propre à chaque échéance du prêt.

## 1.4.6 (novembre 2026)

### Crédits

- **Première échéance avec intérêts intercalaires** calculée de la même façon partout (moteur de calcul) :
  - un déblocage pile un mois avant la première échéance donne un mois d'intérêts normal ;
  - une simulation de remboursement anticipé avant la première échéance garde les intérêts intercalaires, en proportion du capital restant ;
  - sur un prêt avec changements (taux variable, renégociation), le remboursement anticipé repart de l'échéance normale ;
  - une date de déblocage après la première échéance, ou plus d'un an avant, est refusée.
  La saisie de la date de déblocage dans la fiche du crédit arrive dans une prochaine version.

### Licence

- OwnCoffer reste sous **AGPL-3.0**, avec une **exception pour Serverpod** (`LICENSE-EXCEPTION.md`, décision 0024) qui autorise à le distribuer avec le paquet `serverpod`, sous une autre licence. Rien ne change pour l'utilisation. Le fichier est joint à l'image Docker et à l'archive Windows.

## 1.4.5 (novembre 2026)

### Version autonome : sauvegardes

- **Dossier au choix sur Android** : le sélecteur du système permet de choisir n'importe quel dossier du téléphone, de la carte mémoire ou d'une application synchronisée (Nextcloud, Drive…) ; l'application garde le droit d'y écrire après un redémarrage. Sous Windows, le choix existait déjà.
- **Chiffrement affiché** : la page Sauvegardes rappelle que chaque fichier est chiffré avec votre phrase de passe (AES-256-GCM) et illisible sans elle.
- **Tous les documents inclus** : factures, tickets, offres et tableaux de prêt sont gardés dans la base, donc dans chaque sauvegarde ; la page le dit.
- **Grosses sauvegardes** : nouveau format chiffré par blocs de 1 Mo, écrit et relu bloc par bloc — une sauvegarde de plusieurs Go (beaucoup de documents) ne passe plus par la mémoire du téléphone. Chaque bloc est authentifié avec sa place : un bloc modifié, déplacé, retiré ou un fichier coupé est refusé. Les anciennes sauvegardes restent lisibles.

## 1.4.4 (novembre 2026)

### Version autonome : sauvegardes

- **Restauration sûre** : la sauvegarde est d'abord déchiffrée et contrôlée à côté, sans rien toucher ; l'ancienne base est ensuite gardée dans `before-restore/` et remise en place si l'échange échoue.
- **Sauvegarde plus récente que l'application refusée** : une sauvegarde faite par une version plus récente (schéma inconnu) est refusée avec un message clair, au lieu d'empêcher le démarrage.
- **Contrôle d'intégrité** : chaque sauvegarde et chaque restauration vérifient la base (`integrity_check`) ; une base abîmée est signalée.
- **Sauvegarde quotidienne plus fiable** : vérification toutes les heures (et plus seulement au lancement), échec affiché sur la page Sauvegarde avec sa date et sa raison, fichiers partiels nettoyés.

### Version autonome : migration vers un serveur

- **Copie vérifiée** : après l'envoi, la copie sur le serveur est comparée à vos données (nombre d'éléments, montants, opérations et soldes de chaque compte) ; un écart est affiché et le passage au serveur n'est pas proposé.
- **Reprise** : après un échec, un nouvel essai n'envoie que les groupes restants.

### Moteur de calcul

- **Date du jour** : crédits et analyses prennent la même date que le reste de l'application (UTC) ; dans l'application autonome, l'échéancier ne passe plus au lendemain entre minuit et 2 h.
- **Objectifs** : une opération planifiée en retard de plus de 10 jours n'est plus comptée dans la projection, comme dans la prévision de solde ; fini la fausse alerte « dépassement prévu ».
- **Achat en 3 ou 4 fois de quelques centimes** : plus d'échéance nulle ou négative.

### Correction de la note 1.4.3

- L'**échéance intercalaire** est calculée par le moteur, mais la date de mise à disposition des fonds ne se saisit pas encore sur un crédit : elle n'est donc pas appliquée pour l'instant.

## 1.4.3 (novembre 2026)

### Crédits et tableaux d'amortissement

- **Échéance intercalaire et brisée** : prise en compte du décalage entre la mise à disposition des fonds et la première date d'échéance avec calcul prorata temporis des intérêts sur base réelle 365 jours.
- **Affichage de la mensualité globale** : affichage du montant total prélevé par la banque (capital amorti + intérêts dégressifs + assurance fixe) dans le tableau d'amortissement et le résumé du crédit.
- **Fidélité au tableau bancaire** : modélisation de la dégressivité des intérêts et de la progressivité du capital amorti garantissant l'alignement exact du capital restant dû à chaque échéance.

## 1.4.2 (novembre 2026)

### Crédits et tableaux d'amortissement

- **Déduction automatique de la durée** : ajout de la fonction de calcul inverse permettant de déduire la durée exacte du crédit en mois à partir du capital emprunté, du taux d'intérêt nominal et de la mensualité observée sur le compte.
- **Décomposition en direct des mensualités** : affichage en temps réel de la répartition nette (`crédit + assurance = total prélevé`) sous le champ de prélèvement pour éviter les confusions entre mensualité hors assurance et montant global prélevé.
- **Actions rapides dans le formulaire** : boutons permettant de calculer la durée depuis le prélèvement ou de pré-remplir le prélèvement total à partir de la durée et de l'assurance.
- **Aperçu des crédits en cours** : affichage instantané de l'état actuel du crédit lorsque la date de première échéance est passée (nombre d'échéances déjà échues, capital restant dû exact à date, part d'intérêts de la prochaine échéance).

## 1.4.1 (novembre 2026)

### Correctifs

- **Conversion PDF sur le Web** : intégration locale des bibliothèques `pdf.js` et `pdf.worker` dans l'application web (Mozilla pdfjs-dist v4.6.82, Apache-2.0), sans appel réseau externe, corrigeant l'échec de conversion côté navigateur.
- **Détection des types d'images** : détection automatique du format réel (PNG, JPEG, WebP, GIF) par magic bytes lors de la lecture de documents par l'IA, résolvant les rejets de requêtes vision lorsque le navigateur envoie du PNG issu d'un canvas.
- **Gestion d'erreurs et messages utilisateur** : restitution de messages clairs et localisés en cas d'erreur de conversion PDF (fichier vide, trop lourd, chiffré ou non supporté) à la place du message générique inconnu.

## 1.4.0 (novembre 2026)

### Lecture des PDF avec les modèles de vision

- **Conversion locale en images** : les justificatifs et factures au format PDF ainsi que les documents de prêt peuvent désormais être lus par n'importe quel fournisseur IA disposant de capacités de vision (OpenAI, Gemini, Ollama, Anthropic), grâce à un rendu local en images JPEG des pages (jusqu'à 5 pages, en mémoire).
- **Consentement explicite et préservation des données** : une boîte de dialogue informe l'utilisateur avant tout transfert d'images vers le modèle configuré, tout en maintenant le fichier PDF original intact dans l'espace de stockage OwnCoffer.
- **Validation serveur multi-images** : contrôle strict des permissions d'accès et d'isolation de groupe, bornage de la volumétrie (taille par page et totale) et transmission par blocs `image_url`.

## 1.3.0 (novembre 2026)

### Degrés d'autonomie et champ d'action de l'IA (décision 0017)

- L'administrateur du serveur configure le degré d'autonomie global de l'IA selon une échelle graduée de 1 à 5 :
  1. **Lecture seule** : consultation du contexte et réponses aux questions ; aucune proposition d'action ni analyse de justificatifs.
  2. **Consultation de documents** : extraction des justificatifs et contrats soumis (tickets, factures, crédits) pour présentation et vérification par l'utilisateur ; aucune proposition proactive.
  3. **Propositions avec validation (par défaut)** : l'IA prépare des propositions structurées (catégorisations, crédits) validées explicitement par l'utilisateur (décision 0009).
  4. **Automatisation limitée** : exécution automatique des actions simples et réversibles avec journal d'audit complet ; confirmation requise pour le reste.
  5. **Contrôle total interne** : gestion autonome au sein d'OwnCoffer (budgets, règles, alertes). Frontière stricte : OwnCoffer n'effectue jamais d'opération bancaire réelle (virements, paiements).
- La restriction est appliquée de façon étanche au niveau du protocole (passerelle IA, outils déclarés au modèle, serveur MCP).
- Sélecteur dédié avec descriptions interactives dans l'onglet Administration > IA.

### Lecture locale et scan des tickets de caisse (décision 0023)

- **Extraction locale du texte** : détection pure Dart du total, de la date, de l'heure, du commerçant et des lignes de TVA sur les tickets.
- **OCR natif Android** : reconnaissance optique de caractères intégrée avec Tesseract4Android (hors-ligne, respect total de la vie privée, sans fuite de données).
- **Écran de contrôle et de vérification** : avant tout enregistrement, l'utilisateur visualise le ticket et les champs extraits, corrige les incertitudes éventuelles et valide.

## 1.2.0 (novembre 2026)

### Tableau d'amortissement vérifié par le moteur

- Quand l'IA lit le document d'un crédit, elle relève aussi les premières échéances du tableau et le total des intérêts. OwnCoffer les compare à son propre calcul (tolérance de 1 € pour les arrondis des banques) et montre les écarts dans la proposition de « Mon conseiller ».
- L'IA lit, le moteur calcule : tous les chiffres affichés viennent du moteur, et rien n'est modifié tant que vous n'avez pas accepté la proposition.

### Conversation avec l'IA plus lisible

- Les réponses de l'assistant sont maintenant structurées en paragraphes, titres, listes, gras et code, avec une largeur de conversation adaptée aux écrans larges.
- L'IA reçoit une consigne de mise en forme claire, sans modifier ses règles de sécurité ni ses calculs.

### Correction

- Les dates d'échéance lues dans un document de crédit restent correctes quel que soit le fuseau horaire du serveur.

## 1.1.2 (novembre 2026)

### Application Android : le mode autonome s'ouvre

- Correction : sur certains téléphones Android, le mode « Utiliser seul sur cet appareil » échouait à la connexion (« The native Argon2 library could not be loaded… getauxval »). Le serveur intégré à l'application n'utilise plus cette bibliothèque : la session de l'appareil est désormais une session gardée par le serveur intégré lui-même.
- Rien à faire : les données déjà présentes sur l'appareil (Windows) sont gardées.
- Les APK sont désormais signés avec une clé fixe : à partir de la 1.1.1, une nouvelle version s'installe par-dessus l'ancienne, sans désinstaller ni perdre la configuration.

## 1.1.1 (novembre 2026)

### Application Android : mode autonome

- Le mode « Utiliser seul sur cet appareil » ne reste plus bloqué indéfiniment sur « Ouverture de vos comptes… ». Si l'ouverture échoue ou ne répond pas, l'application affiche la raison (bouton « Copier » pour nous l'envoyer, sans aucune donnée bancaire), avec « Réessayer » et « Retour » pour choisir plutôt un serveur.
- Avant de démarrer, l'application vérifie que sa base de données s'ouvre : en cas de problème, l'erreur réelle est affichée au lieu de nouvelles tentatives sans fin.

## 1.1.0 (novembre 2026)

### Applications Windows et Android : utiliser OwnCoffer seul, sans serveur

- Au premier lancement, deux choix : **« Utiliser seul sur cet appareil »** ou **« Se connecter à un serveur »**.
- **Seul sur cet appareil** : rien d'autre à installer. Le vrai serveur OwnCoffer tourne dans l'application, avec toutes ses fonctions : import, classement, prévisions, budget, crédits, factures, analyses, conseiller, assistant IA. Vos données restent dans le dossier privé de l'application, et seul cet appareil peut y accéder. Pas de mot de passe : l'application vous ouvre directement vos comptes.
- **« Changer de mode »** (menu du compte) revient au choix du premier lancement ; les données du mode autonome restent sur l'appareil et reviennent quand vous le choisissez à nouveau.
- **« Migrer vers un serveur »** (page « Exporter mes données ») : envoie tout sur un serveur OwnCoffer, factures et documents compris, dans un nouveau groupe dont vous devenez l'administrateur ; puis « Utiliser maintenant le serveur ». Les données restent aussi sur l'appareil. Il faut le compte d'administrateur du serveur.
- **« Importer un export »** (même page, pour l'administrateur du serveur, et en mode autonome) : recrée un export JSON d'OwnCoffer dans un nouveau groupe, par exemple pour revenir d'un serveur vers l'appareil, ou changer de serveur.
- **Sauvegardes de l'appareil** (page « Exporter mes données », mode autonome) : chaque jour, une sauvegarde complète **chiffrée avec votre phrase de passe** est écrite dans un dossier (sous Windows, au choix : un dossier Nextcloud ou OneDrive en garde une copie ailleurs ; sous Android, le dossier de l'application, et « Partager la dernière sauvegarde » l'envoie où vous voulez). Les 10 dernières sont gardées. **« Restaurer une sauvegarde »** remet tout, sur cet appareil ou un nouveau. Notez la phrase de passe ailleurs : sans elle, une sauvegarde ne peut pas être relue.
- Les applications déjà connectées à un serveur ne changent pas.

## 1.0.4 (novembre 2026)

### Applications : versions et téléchargement

- Nouvelle page **« Applications »** (menu du compte, ou icône en haut sur grand écran) : la version de l'application et celle du serveur, et les **téléchargements Windows et Android** dans la version du serveur, avec le lien vers toutes les versions, empreintes et signatures.
- Dans les applications Windows et Android, une **bannière** prévient quand une version plus récente est disponible (le serveur a été mis à jour) ; « Plus tard » la cache jusqu'à la version suivante. Si l'application est plus récente que le serveur, la page le dit.
- Les messages « Donner un avis » indiquent aussi la version de l'application quand elle diffère de celle du serveur.

## 1.0.3 (novembre 2026)

### Factures : un fichier, ou un scan avec le téléphone

- **Application Android** : « Scanner avec l'appareil photo » ouvre maintenant **directement l'appareil photo** (il ouvrait le choix d'un fichier). La photo passe ensuite par le recadrage, comme sur le web.
- Deux boutons clairs partout : **« Joindre un fichier »** / **« Ajouter un fichier »** pour un PDF ou une image déjà sur l'appareil, et **« Scanner avec l'appareil photo »** sur téléphone. L'application Windows, sans appareil photo, ne propose que le fichier.

## 1.0.2 (novembre 2026)

- **Publication** : la version GitHub (applications Windows et Android, listes des composants, signatures) n'avait pas pu être créée pour la 1.0.0 ni pour la 1.0.1, identique à la 1.0.0 ; elle l'est pour celle-ci. Rien ne change dans le serveur ni dans l'application.

## 1.0.0 (novembre 2026)

Première version stable du serveur et de l'application web (fin de la phase 5), et premières applications Windows et Android.

### Sauvegardes chiffrées, restauration vérifiée chaque nuit

- Chaque sauvegarde est **chiffrée** (gpg, AES-256) avec la clé `docker/backup.key`, créée à la première sauvegarde. **Gardez-en une copie hors du serveur** : sans elle, aucune sauvegarde ne peut être relue. Les copies de `docker/backups/` peuvent ainsi aller sur un disque USB ou en ligne sans exposer vos opérations.
- Chaque nuit, juste après la sauvegarde, elle est **restaurée dans une base d'essai** jetable, sans réseau, jamais dans la vôtre : on vérifie qu'elle se relit et on compte tables et opérations. Une sauvegarde abîmée ou modifiée est signalée.
- Page **Administration → Sauvegardes** : chiffrement de chaque sauvegarde (cadenas), résultat du dernier test de restauration, bouton **« Tester la restauration »**, alerte si une sauvegarde n'a pas pu être chiffrée (gpg absent du serveur).
- Le retour arrière d'une mise à jour sait restaurer les sauvegardes chiffrées comme les anciennes. `docker/backup-cat.sh` déchiffre une sauvegarde pour la restaurer à la main ([INSTALLATION.md](docs/INSTALLATION.md)).
- Installations existantes : rien à faire. À la première mise à jour automatique, le test de nuit s'installe ; la clé est créée à la sauvegarde suivante. Installez `gnupg` sur le serveur s'il manque.

### Exporter ses données

- **« Exporter mes données »** (menu du compte, ou icône en haut sur grand écran) : un **JSON complet** (comptes, opérations, ventilations, catégories, règles, objectifs, opérations prévues, crédits, pointages, imports, factures sans leur fichier, données de l'assistant ; montants en centimes) ou les **opérations en CSV** pour LibreOffice Calc ou Excel.
- Seul ce que vous voyez est exporté (un compte restreint reste hors de l'export des autres membres), sans aucun secret. Chaque export est noté dans le journal du groupe. Une formule glissée dans un libellé n'est jamais exécutée par le tableur.

### Rapide avec 100 000 opérations

- Les prévisions, le reste à vivre et le simulateur d'achat ne chargent plus tout l'historique : les soldes sont calculés par la base. Avec 100 000 opérations, la prévision passe de 2,6 s à 0,2 s.
- Un test mesure à chaque modification les pages principales sur 100 000 opérations fictives : listes et recherche des opérations, prévisions, budget, analyses, calendrier, export.

### Accessibilité

- Tests automatiques des règles d'accessibilité sur les écrans principaux : chaque bouton a un nom lu par les lecteurs d'écran, zones à toucher assez grandes, contrastes suffisants en thème clair et sombre, texte agrandi à 200 % sur téléphone, en français et en anglais.

### Applications Windows et Android

- L'application existe maintenant pour **Windows** (zip à décompresser) et **Android** (APK à installer hors Play Store), jointes à chaque version. Elles ne sont pas encore signées par un éditeur : Windows et Android avertissent au premier lancement ([APPLICATIONS.md](docs/APPLICATIONS.md)).
- Au premier lancement, elles demandent l'adresse de votre serveur et vérifient qu'il répond ; HTTPS obligatoire hors réseau local. « Changer de serveur » sur la page de connexion. Elles ne gardent aucune donnée financière sur l'appareil.
- Import de relevés, factures et photos, enregistrement des exports et liens fonctionnent comme dans le navigateur.

### Publication signée

- Chaque version est publiée par la CI avec ses notes, l'image Docker **signée** (Sigstore) avec sa provenance, les applications, la **liste des composants (SBOM)** du code et de l'image, les empreintes `SHA256SUMS` et une signature pour chaque fichier. Vérification : [PUBLICATION.md](docs/PUBLICATION.md).
- Dépendances surveillées : Dependabot, et recherche des vulnérabilités connues à chaque pull request.

### Documentation

- [Guide d'utilisation](docs/UTILISATION.md), [questions fréquentes](docs/FAQ.md), [applications](docs/APPLICATIONS.md), [publication](docs/PUBLICATION.md), et [préparation de l'audit de sécurité](docs/AUDIT_SECURITE.md) (périmètre, modèle de menace, revue interne, points ouverts). L'audit externe reste à faire.

## 0.3.34 (1er novembre 2026)

### Changer de contrat, renégocier un crédit

- **Abonnements** : un bouton **« Changer de contrat »** sur chaque abonnement. Il compare une autre offre sur 1 à 10 ans (économie totale et par an, mois où le changement est rentabilisé, hausses de prix), puis **applique le nouveau prix** au prélèvement prévu. Prévisions, budget et alertes suivent ; les prélèvements passés ne changent pas.
- **Crédits** : une carte **« Renégocier ou changer de taux »** dans la fiche. Elle simule l'offre de la banque (nouveau taux, mensualité ou durée, frais) et compare **aujourd'hui et après** : mensualité, intérêts restants, échéances, date de fin, **économie nette des frais** et **mois où c'est rentabilisé**. « Enregistrer ce changement » l'ajoute aux changements du crédit.
- Calculs faits par le moteur commun et testés (intérêts restants, frais comptés au départ, rentabilité mois par mois).
- L'**assistant** peut simuler ces deux cas pour vous conseiller, sans rien enregistrer.

## 0.3.33 (1er novembre 2026)

### Analyses, sans IA

- Nouvelle page **Analyses** (depuis le Budget) :
  - **fiabilité des prévisions** : combien d'opérations prévues sont arrivées comme prévu ces trois derniers mois, et les dépenses variables estimées du dernier mois face à ce qui a été réellement dépensé ;
  - **opérations inhabituelles** : un prélèvement bien plus élevé que d'habitude pour son libellé (avec le montant habituel et sur combien d'opérations il est calculé), ou le même prélevé deux fois à quelques jours d'écart ;
  - **frais bancaires des 12 derniers mois** : mois par mois et par libellé. Ils sont repérés par leur catégorie ou par leur libellé (frais, commission, agios, cotisation de carte…), et les remboursements de frais sont déduits.
- Les **objectifs suggérés** se calculent maintenant sur les 3 à 6 derniers mois, sans compter les mois vides du début.

### Mon conseiller : des cartes à surveiller

- À côté des propositions : **découvert à venir** sur un compte, **opération inhabituelle** ou **prélevée deux fois**, **frais bancaires** de l'année. Chaque carte donne ses chiffres. Elle se marque « Compris » ou « Ignorer », ne change rien et ne revient pas.

### Import de plusieurs fichiers, corbeille

- **« Plusieurs fichiers »** dans la page Import : plusieurs relevés d'un coup, chacun lu d'abord, sur le compte reconnu (OFX) ou choisi ; les doublons possibles sont laissés de côté.
- **Corbeille** (page Opérations) : les opérations mises à la corbeille, à **restaurer** ou à **supprimer définitivement** ; « Vider » pour tout supprimer.

### Assistant : mémoire et historique

- **« Ce que l'assistant doit savoir »** dans les réglages : quelques phrases envoyées avec chaque question, visibles par vous seul.
- **Historique** dans la bulle : vos 30 dernières conversations, gardées sur votre serveur, à reprendre ou à supprimer.

### Crédits : trois familles, affichage et tri

- La page Crédits sépare les **crédits**, les **crédits à la consommation** (renouvelable compris) et les **paiements en plusieurs fois**, chacun avec sa mensualité totale et son reste à rembourser.
- Des puces choisissent les familles affichées, et un menu les trie par **reste à rembourser**, **mensualité**, **date de fin** ou **organisme**. Les crédits terminés passent en dernier.

### Assistant : un vrai conseiller

- L'assistant se comporte maintenant en **conseiller personnel** : il rassemble lui-même vos chiffres, puis donne un diagnostic et deux ou trois conseils chiffrés, du plus utile au moins utile. Il dit aussi ce qu'il n'a pas pu savoir.
- Il lit désormais aussi vos **crédits**, vos **abonnements**, les **analyses** et les propositions de **Mon conseiller**.
- Il peut faire **simuler** un achat (solde, point bas, comptant ou en plusieurs fois) et un **remboursement anticipé** de crédit : les calculs sont faits par OwnCoffer, rien n'est enregistré.
- Raccourcis dans la bulle : « Bilan de mon mois », « Où économiser ? », « Puis-je me permettre… ? ».
- **Menu du modèle** dans l'en-tête de la bulle : on change de modèle sans passer par les réglages.

### Assistant : l'icône ✨ ouvre ses réglages

- L'icône ✨ en haut à droite ouvre toujours les **réglages de l'assistant** ; la conversation reste dans la bulle en bas à droite.

### Donner un avis

- **« Donner un avis »** (menu du compte, ou icône en haut sur grand écran) : un problème, une idée, une question, envoyés à l'administrateur du serveur avec la page et la version. L'administrateur les lit dans l'onglet **Retours** et les marque traités ; l'auteur voit où en est son message.

## 0.3.32 (1er novembre 2026)

### Assistant : une bulle de discussion

- La conversation avec l'assistant s'ouvre maintenant dans une **bulle en bas à droite**, comme une messagerie : elle **reste ouverte d'une page à l'autre**, signale une réponse arrivée pendant qu'elle était réduite, et prend tout l'écran sur téléphone.
- La page **Assistant : réglages** ne garde que la configuration : fournisseur, modèle, activation, jetons MCP. L'icône ✨ ouvre la conversation quand l'assistant est activé, ses réglages sinon.

### Fournisseurs d'IA

- **« Tester la connexion »** essaie maintenant une vraie petite conversation avec le premier modèle, et affiche **la réponse exacte du fournisseur** en cas d'erreur (clé refusée, modèle inconnu, quota…).
- Seuls les **modèles courants** sont proposés quand la liste est demandée au fournisseur : sans versions d'essai (« preview », « exp »), sans versions datées, sans variantes spécialisées, les plus récents d'abord, 12 au plus.
- La **température n'est plus imposée** : les modèles récents (modèles de raisonnement d'OpenAI, Gemini 3) refusent ou déconseillent toute autre valeur que la leur.

## 0.3.31 (1er novembre 2026)

### Lire les tickets, factures et documents de crédit avec l'IA

- Avec l'assistant activé et un modèle qui lit les images, **« Lire avec l'IA »** apparaît dans le menu d'une facture et sur chaque document d'un crédit (✨) :
  - **ticket joint à une opération** : ses lignes sont regroupées par catégorie et la **ventilation** de l'opération est proposée. Ce que les lignes n'expliquent pas (remise, arrondi, ligne illisible) devient une part à classer, **calculée par OwnCoffer** ;
  - **facture en attente** : son **montant**, sa **date** et son **commerçant** sont proposés ;
  - **document de crédit** (tableau d'amortissement, offre) : les **conditions** qu'il indique sont proposées pour le crédit, avec l'avant et l'après.
- L'IA ne fait que **relever ce qui est écrit** ; OwnCoffer vérifie (un ticket qui dépasse le montant de l'opération est refusé, un taux hors limites n'est pas retenu), fait les sommes, et tout arrive dans **Mon conseiller** : rien ne change sans votre accord, et tout s'annule.
- Avec un fournisseur en ligne, OwnCoffer demande d'abord votre accord pour envoyer le document. Seul le document part, rien d'autre. Les images sont lues par tous les modèles qui lisent les images ; les PDF, par Claude.

### Crédits : taux variable, renégociation, crédit renouvelable

- **« Ajouter un changement »** dans la fiche d'un crédit : **nouveau taux** (taux variable), **renégociation** (nouveau taux, nouvelle mensualité ou nouvelle durée), **remboursement anticipé**. Le tableau, le capital restant, les échéances prévues et la prévision du solde suivent ; un changement se retire d'un geste. Un changement qui ne permettrait jamais de rembourser est refusé.
- Nouveau type **« Crédit renouvelable »** : montant utilisé, mensualité, taux et **plafond**. Chaque **nouvelle utilisation** s'ajoute ; la fiche montre ce qui reste **disponible**, et une utilisation au-delà du plafond est refusée.
- Calculs faits par le moteur commun et testés (capital remboursé au centime près, date de fin gardée ou mensualité gardée selon le cas).

### Réglages des notifications

- Page Notifications, bouton **réglages** : pour chaque alerte (découvert prévu, objectif à 80 %, dépassé, dépassement annoncé, fin de garantie), **dans l'application** et **aussi par courriel** quand elle peut l'être. Chacun règle les siennes.

### Journal du foyer

- Les **administrateurs d'un foyer** ont maintenant leur **journal**, depuis la page Membres : qui a fait quoi dans le foyer, et quand, sans le contenu des changements (#37).

### Aide

- Les pages d'aide Crédits, Factures, Notifications, Membres, Mon conseiller, Assistant et Vos données sont à jour.

## 0.3.30 (1er novembre 2026)

### Aide dans l'application

- Un bouton **?** en haut de chaque page ouvre **l'aide de cette page** : à quoi elle sert, comment s'en servir, ce qu'il faut savoir. Sur téléphone, l'aide est dans le menu « Mon compte ».
- **« Toute l'aide »** réunit les 17 pages : premiers pas, accueil, comptes, opérations, import, catégories et règles, budget, prévisions, crédits, factures, Mon conseiller, assistant IA, notifications, membres, sécurité, administration du serveur, et vos données.
- En français et en anglais, selon la langue de l'application. Les textes sont livrés avec l'application : l'aide marche sans connexion et n'appelle rien à l'extérieur.
- Les pages sont aussi lisibles sur GitHub, dans `app/assets/help/`.

## 0.3.29 (1er novembre 2026)

### IA : Gemini, ChatGPT et Claude prêts à l'emploi

- **Administration > IA > Ajouter un fournisseur** propose maintenant **Google Gemini**, **OpenAI ChatGPT** et **Anthropic Claude** déjà réglés : il suffit de **coller la clé d'API**. L'aide indique où obtenir chaque clé (guide : `docs/INSTALLATION.md`, « Brancher une IA »).
- Laissée vide, la **liste des modèles est demandée au fournisseur** à l'enregistrement, ce qui vérifie aussi la clé : une clé refusée n'est pas enregistrée.
- Les erreurs disent maintenant **ce que répond le fournisseur** (« API key not valid », quota dépassé…), jamais la clé.
- **Claude** est appelé par l'API d'Anthropic elle-même (ses blocs de réponse renvoyés tels quels entre deux appels de fonctions), sans basculement automatique vers un autre modèle.

### Correction

- **Gemini** refusait les demandes de l'assistant : la description des fonctions sans paramètre ne lui convenait pas, et ses modèles étaient listés sous la forme `models/gemini-…`. C'est corrigé.

## 0.3.28 (1er novembre 2026)

### Assistant IA : une règle avec la catégorie

- Quand l'assistant propose une catégorie pour une opération dont le commerçant reviendra, il peut aussi **proposer la règle** qui classera les suivantes (« libellé commence par « BOULANGERIE » → Alimentation »).
- C'est **OwnCoffer qui vérifie** la règle avant de la proposer : elle doit correspondre au libellé de l'opération, ne pas exister déjà, et avoir un texte d'au moins trois caractères ; sinon elle n'est pas proposée.
- La carte de **Mon conseiller** dit **combien d'opérations déjà importées seront classées** (compté par le moteur, sur les comptes que vous voyez, sans toucher à vos choix faits à la main), avec quelques exemples. La règle et la catégorie s'acceptent séparément.
- Rien ne change avant votre accord ; une fois acceptée, la règle s'applique aussitôt et **peut être annulée** : elle est supprimée et ses opérations sont classées à nouveau sans elle. Si la même règle a été créée entre-temps, la proposition est retirée sans rien modifier.
- Dans l'écran **Assistant**, un raccourci **« Classer les opérations à classer »** pose la question pour vous.
- Fonctionne aussi depuis un autre assistant (MCP).

## 0.3.27 (1er novembre 2026)

### Instance de démonstration

- Pour montrer OwnCoffer **sans aucune vraie donnée** : une instance à part, lancée avec `OWNCOFFER_DEMO=true` dans son propre projet Docker (guide : `docs/DEMO.md`).
- Sur une telle instance, **Administration > Santé > « Remplir avec le foyer de démonstration »** charge dans le foyer (vide) un **foyer fictif** : trois comptes, douze mois d'opérations (salaires, loyer, courses, carburant, restaurants, abonnements…), quelques opérations à classer, des échéances et abonnements, trois objectifs, un crédit auto et un paiement en 4 fois en cours. Toujours les mêmes données, datées par rapport au jour du remplissage.
- Un **bandeau « Démonstration : toutes les données sont fictives »** s'affiche sur chaque page.
- Sur une instance normale, le remplissage est impossible (vérifié par un test).

### Correction

- **Administration** : les onglets « IA » et « Sauvegardes » affichaient chacun le contenu de l'autre (depuis la 0.3.25). C'est corrigé.

## 0.3.26 (1er novembre 2026)

### OwnCoffer depuis un autre assistant (MCP)

- OwnCoffer est maintenant aussi un **serveur MCP** (*Model Context Protocol*), à l'adresse `/mcp` de votre instance : un assistant que vous utilisez déjà (Claude Desktop ou tout client MCP) peut **lire vos chiffres et faire des propositions**, avec exactement les mêmes fonctions et les mêmes limites que l'assistant intégré.
- Dans l'écran **Assistant**, section « Depuis un autre assistant (MCP) » : **créer un jeton personnel** pour le foyer (affiché une seule fois, avec l'adresse à donner à l'assistant), voir sa dernière utilisation, le **révoquer** à tout moment.
- Le jeton agit **avec vos droits, sur les comptes que vous voyez** ; il cesse de fonctionner si vous quittez le foyer ou si votre compte est bloqué. Seule son empreinte est gardée sur le serveur.
- **Rien ne s'écrit directement** : les propositions (catégorie, crédit lu dans un document) arrivent dans Mon conseiller, comme celles de l'assistant intégré. Chaque appel est noté au journal.
- Avec MCP, les données lues partent vers le modèle de l'assistant que vous avez choisi : c'est rappelé à la création du jeton (décision 0018).
- Fonctionne même sans fournisseur d'IA configuré sur le serveur.

## 0.3.25 (1er novembre 2026)

### Assistant IA (facultatif) et passerelle IA

- **L'IA est facultative** : OwnCoffer fonctionne entièrement sans, et elle est **désactivée par défaut** pour chacun.
- **Administration > IA** (administrateur du serveur seulement, décision 0017) : ajouter des fournisseurs — un **modèle local avec Ollama** (les données restent chez vous) ou un **fournisseur en ligne compatible OpenAI** (Mistral, OpenAI, OpenRouter…). Adresse, clé d'API (chiffrée, jamais réaffichée ni écrite au journal), modèles proposés, capacités (appel des fonctions, lecture d'images), plafond mensuel de demandes par utilisateur, bouton « Tester la connexion ».
- **Assistant** (icône ✨ en haut) : chacun choisit un fournisseur et un modèle, active l'assistant, et pose ses questions.
  - L'IA lit vos chiffres **uniquement par les fonctions d'OwnCoffer** (aperçu des comptes, opérations, budget, échéances, prévisions, objectifs, catégories), **sur les comptes que vous voyez** ; elle ne lit jamais la base et ne calcule aucun montant elle-même.
  - Elle **ne modifie rien** : elle peut **proposer** une catégorie pour une opération, ou **un crédit lu dans un document** (joignez une photo ou une capture d'un tableau d'amortissement à un modèle qui lit les images). Les propositions arrivent dans **Mon conseiller**, marquées « proposé par l'IA (fournisseur, modèle) », et ne s'appliquent qu'après votre accord.
  - Chaque réponse dit quelles fonctions ont été consultées et, pour un fournisseur externe, ce qui lui a été envoyé ; un avertissement le rappelle avant d'écrire.
  - Un fournisseur qui ne répond pas est signalé : **jamais de bascule** vers un autre.

### Budget

- Le Budget s'ouvre maintenant sur le **camembert**.

## 0.3.24 (1er novembre 2026)

### Mon conseiller (sans IA) et circuit des propositions

- Nouvel écran **Mon conseiller** (bouton dans le Budget, lien depuis l'Accueil) : ce qu'OwnCoffer vous propose, calculé par le moteur, **sans IA**.
  - **Fixer un objectif** pour une catégorie dépensée chaque mois qui n'en a pas ;
  - **le relever** quand il a été dépassé au moins deux mois sur trois ;
  - **le baisser** quand les dépenses sont restées sous la moitié trois mois de suite.
- Chaque proposition montre **ses chiffres et son calcul** (dépenses des trois derniers mois complets, moyenne arrondie à la dizaine d'euros supérieure) et dit qu'elle est calculée sans IA.
- **Rien ne change sans votre accord** : « Accepter » applique, « Refuser » écarte. Tout ce qui est accepté **peut être annulé** depuis l'historique des 30 derniers jours.
- Les propositions sont faites **pour vous seul**, d'après les comptes que vous voyez : leurs chiffres ne révèlent jamais un compte restreint à un autre membre.
- Garanties (décision 0009), vérifiées par des tests : les droits sont revérifiés au moment d'accepter ; une proposition dont les données ont changé est **retirée sans rien modifier** ; un double clic ne l'applique **qu'une fois** ; tout est noté au journal ; un lecteur peut consulter mais pas accepter.
- Le circuit sait aussi **créer un crédit** à partir de champs lus dans un document : il servira à l'assistant IA (tableau d'amortissement → crédit dans l'onglet Crédits, après votre validation).

## 0.3.23 (1er novembre 2026)

### Accueil

- Nouvel onglet **Accueil**, ouvert en premier : où en est l'argent aujourd'hui et ce qui arrive, sur les comptes que vous voyez.
  - **Total des comptes** en grand, avec le **point bas des 30 prochains jours** (compte, montant, date) et le solde de chaque compte ;
  - le **reste à vivre** jusqu'à la fin du mois budgétaire ;
  - le **bilan du mois** (revenus, dépenses, épargne) ;
  - **cette semaine** : les échéances des 7 prochains jours (abonnements, crédits, opérations prévues) ;
  - **ce mois-ci** : dépensé, reçu, et les opérations à classer ;
  - **à surveiller** : comptes qui passeront sous leur seuil d'alerte, notifications non lues.
- Chaque carte mène à sa page (Comptes, Budget, Prévisions, Notifications). Une colonne sur téléphone, deux sur grand écran.
- Sur téléphone, la barre du bas devient : Accueil, Comptes, Opérations, Budget et « Plus ».

## 0.3.22 (1er novembre 2026)

### Comparer avec une simulation : et si je changeais de contrat ?

- Nouveau choix **« Simulation »** dans l'écran Comparer (page Budget) :
  - partir d'un de vos **abonnements** (son prix mensuel est repris) ou d'un **montant libre** ;
  - indiquer le **nouveau prix**, l'éventuel **coût du changement** (frais de résiliation, d'installation, de dossier) et, si besoin, la **hausse annuelle** de chaque offre ;
  - sur **1, 3, 5 ou 10 ans** : l'économie (ou le surcoût) sur la durée, par mois et par an en moyenne, le **mois où le changement est rentabilisé**, et les deux courbes du total payé, en gardant le contrat ou en changeant.
- Le calcul est fait par le moteur commun et testé (coût du changement compté au départ, prix relevés chaque année, arrondis au centime). C'est une simulation : rien n'est modifié.
- Les modes de comparaison sont maintenant des puces qui passent à la ligne sur téléphone.

### Opérations : pointer une ou plusieurs opérations

- **Toucher le rond** à gauche d'une opération la pointe (ou la dépointe) directement, sans ouvrir sa fiche ; « Annuler » est proposé.
- **Appui long** sur une opération : mode sélection. On coche une ou plusieurs opérations (ou « Tout sélectionner »), puis **« Pointer »** ou **« Dépointer »** en une fois ; « Annuler » remet chacune comme elle était.
- Le serveur vérifie les droits sur chaque compte et applique tout ou rien.

### Budget : les opérations affichées comme dans la page Opérations

- La liste des opérations d'une catégorie utilise les mêmes lignes que la page Opérations (pointage, catégorie, montant en couleur, compte quand il y en a plusieurs).

## 0.3.21 (1er novembre 2026)

### Affichage adapté au téléphone et à la tablette

- **Tablette** (600 à 1 200 px de large) : menu compact sur le côté, au lieu de la barre du bas du téléphone. **Grand écran** (1 200 px et plus) : menu latéral déplié, avec les noms. Le menu défile quand la fenêtre est basse (téléphone tenu en paysage).
- **Téléphone** : la barre du haut ne garde que le foyer et les notifications ; membres ou administration, sécurité et déconnexion passent dans le menu **« Mon compte »**. La barre du bas garde ses 4 onglets et « Plus ».
- Les listes déroulantes des formulaires ne débordent plus sur un petit écran (le type de crédit dépassait de 120 px à 360 px de large).
- Les écrans principaux sont vérifiés automatiquement à 360, 768 et 1 200 px de large.

### Le style doux partout

- La fenêtre flottante et arrondie de la fiche d'opération est utilisée par les autres fenêtres du bas : opérations d'une catégorie du budget, menu « Plus », actions d'un abonnement.
- Dans toute l'application : cartes plus arrondies et sans ombre dure, dialogues arrondis, champs de saisie remplis aux coins arrondis, puces en pilule, lignes arrondies au toucher, messages flottants.
- Sections en cartes et tuiles icône + texte réutilisables par les autres écrans (`widgets/soft.dart`).

## 0.3.20 (1er novembre 2026)

### Administration : mise à jour suivie pas à pas, espace disque

- **« Installer » une mise à jour fige maintenant la page** sur son avancement, jusqu'au bout :
  - demande transmise, téléchargement, sauvegarde de vos données, redémarrage, vérification, terminé ;
  - chaque étape est cochée quand le serveur l'a faite ;
  - pendant le redémarrage, la page explique que le silence du serveur est normal ;
  - à la fin, **« Recharger la page »** pour utiliser la nouvelle version.
  - Si la mise à jour échoue, la page dit qu'OwnCoffer est revenu à la version précédente avec vos données. Si la nouvelle version n'est pas encore téléchargeable, elle dit que le serveur réessaiera tout seul.
  - Au-delà de 15 minutes, on peut quitter la page : la mise à jour continue sur le serveur.
- **Espace disque du serveur** dans la Santé : place libre sur la place totale, relevée toutes les 15 minutes. La ligne passe en rouge, avec une explication, sous 10 % libres (la base de données et les sauvegardes risqueraient d'échouer).

## 0.3.19 (1er novembre 2026)

### Fiche d'opération : opérations passées et nouvelle allure

- La fiche montre les **opérations passées au même libellé** (même fournisseur), sur tous les comptes que vous voyez : combien, depuis quand, le total et la moyenne, puis les 10 plus récentes avec leur date, leur catégorie et leur montant. Pratique pour vérifier qu'un prélèvement n'a pas changé.
- **Nouvelle allure, plus douce** :
  - la fiche flotte au-dessus de la page, arrondie de tous les côtés, au lieu de finir droit en bas de l'écran ;
  - un en-tête teinté, avec des formes rondes, donne le libellé, le montant en grand et la date ;
  - le reste est rangé en cartes arrondies : Fournisseur, Classement, Suivi, Opérations passées, Factures et tickets ;
  - les actions (ventiler, toujours classer ainsi, abonnement, crédit, autres paiements, recherche sur le web) deviennent des **tuiles avec une icône et leur nom**, plus faciles à repérer et à toucher sur téléphone ;
  - le bouton « Mettre à la corbeille » est centré, en forme de pilule.

## 0.3.18 (1er novembre 2026)

### Budget : comparer

- Nouveau bouton **« Comparer »** dans la page Budget, avec trois façons de comparer :
  - **Catégories** : 1 à 4 catégories (ou sous-catégories), une courbe chacune sur les 6, 12 ou 24 dernières périodes, et un tableau période par période avec le total et la moyenne ;
  - **Périodes** : par défaut cette période, la précédente et la même un an plus tôt ; on en ajoute ou en retire, jusqu'à 4. Une barre par période, d'abord pour le total, puis catégorie par catégorie, avec l'écart en euros et en pourcentage par rapport à la première ;
  - **Comptes** : 2 à 4 comptes sur la même période, présentés de la même façon.
- Semaine, mois, trimestre ou année ; dépenses ou revenus ; tous les comptes ou un seul.
- Les chiffres viennent du même calcul que le budget, sur les seuls comptes que vous voyez.

## 0.3.17 (1er novembre 2026)

### Correction

- **Fiche d'opération grise** (depuis la 0.3.16) : toucher une opération, dans la page Opérations comme dans le Budget, ouvrait une fenêtre grise au lieu de sa fiche. C'est corrigé, et un test vérifie maintenant que la fiche s'affiche dans les deux cas.

### Crédits : micro-crédits et paiements en plusieurs fois repérés

- L'onglet Crédits montre **« Repérés dans vos opérations »** : les paiements en plusieurs fois (Oney, Alma, Klarna, 4x CB…) et petits crédits (Cofidis, Floa…) prélevés ces derniers mois, qui ne sont pas encore dans vos crédits. Pour chacun : nombre de prélèvements, dernier montant, date du premier, et le nombre d'échéances quand le libellé le donne (« 4X », « 2/4 », « en 3 fois »).
- **« Ajouter »** ouvre la fiche du crédit déjà remplie à partir du premier prélèvement : organisme, mensualité, taux à 0 % pour un paiement en plusieurs fois, et nombre de mensualités proposé.
- **Nombre de mensualités réglable** avec les boutons − et + : le montant total suit (mensualité × nombre), et reste modifiable à la main. Les prélèvements passés sont rattachés au crédit, et les suivants sont prévus.
- Un paiement terminé (toutes les échéances prélevées) ou sans prélèvement depuis plus de deux mois n'est plus proposé. Un paiement déjà dans vos crédits non plus.
- Seules les opérations classées dans « Paiements en plusieurs fois » ou « Crédits à la consommation » sont examinées, et seulement sur les comptes que vous voyez.

## 0.3.16 (1er novembre 2026)

### Budget : plusieurs vues des dépenses et des revenus

- Page Budget, nouveau choix **« Affichage »** pour les classements des dépenses et des revenus :
  - **Lignes** : le classement habituel ;
  - **Tableau** : montant, part du total, période précédente, moyenne des 3 précédentes et nombre d'opérations, côte à côte ; on trie en touchant un en-tête, et une catégorie s'ouvre sur ses sous-catégories ;
  - **Camembert** : les 7 plus grosses catégories et « Autres » ; toucher une catégorie montre la répartition de ses sous-catégories, puis leurs opérations ;
  - **Graphique** : l'évolution des 5 principales catégories, une courbe chacune, avec les montants de chaque période au toucher.
- Nouvelle période **Trimestre**, en plus de la semaine, du mois et de l'année. Elle suit le jour de début du mois budgétaire.
- **Sur 6, 12 ou 24 périodes** : le graphique d'évolution et l'historique des revenus et dépenses peuvent couvrir 2 ans de mois, 6 ans de trimestres, etc.

### Budget : gérer une opération sans changer de page

- Dans la liste des opérations d'une catégorie, **toucher une opération ouvre sa fiche**, la même que dans la page Opérations : catégorie, ventilation, règle, abonnement, crédit, pointage, note, factures, corbeille.
- Une fois la fiche fermée, la liste et le budget sont recalculés. Une opération changée de catégorie quitte donc la liste.

## 0.3.15 (31 octobre 2026)

### Factures : photo recadrée comme par un scanner

- Quand on joint une photo (appareil photo ou image), un écran **« Recadrer la facture »** s'ouvre :
  - la feuille est repérée sur la photo ;
  - on fait glisser ses **4 coins** si besoin ;
  - la facture est **redressée** (perspective corrigée) et le reste de la photo est retiré.
- **« Améliorer la lisibilité »** (activé par défaut) : fond blanc, texte foncé.
- Boutons « Toute la photo », « Coins trouvés » et « Garder telle quelle ».
- La facture recadrée est enregistrée en JPEG de 2 000 pixels au plus sur son grand côté : lisible et légère (quelques centaines de Ko au lieu de plusieurs Mo).
- Tout se fait **sur l'appareil**, dans le navigateur : la photo d'origine n'est envoyée nulle part. Les calculs (repérage, redressement, contraste) sont dans le cœur commun et serviront aussi en version autonome.

Les factures sont complètes : jointes, page Factures, noms automatiques, export ZIP, garantie et rappel, envoi par courriel, factures à rattacher et photo recadrée.

## 0.3.14 (31 octobre 2026)

### Factures à rattacher

- Page Factures, **« Ajouter une facture »** (ou « Prendre en photo ») pour une facture dont l'opération n'est pas encore là : pas encore sur le relevé, ou pas encore importée. On peut indiquer le **montant**, la **date** et le **commerçant** ; tout est facultatif.
- OwnCoffer **propose les opérations qui correspondent**, les plus probables en premier : même montant, date proche, commerçant dans le libellé. On peut aussi chercher une opération par son libellé. Rien n'est rattaché sans votre choix.
- Filtre **« À rattacher »** dans la page Factures.
- Dans le détail d'une opération, les **factures en attente qui pourraient être celle-ci** sont proposées, avec un bouton « Rattacher ici » : après un import, on retrouve la facture au bon endroit.
- Tant qu'elle attend, une facture est visible par tous les membres du groupe. Une fois rattachée, elle ne l'est plus que par ceux qui voient le compte de l'opération.
- Le calcul des propositions est fait dans le cœur commun (`shared/`) : il servira aussi en version autonome.

## 0.3.13 (31 octobre 2026)

### Administration du serveur

- Les pages **Membres** et **Sécurité** sont maintenant des onglets de la page d'administration : « Membres du groupe » (membres du groupe ouvert, invitations) et « Ma sécurité » (double authentification). Pour l'administrateur du serveur, les deux boutons de la barre du haut disparaissent.
- Les autres utilisateurs, qui n'ont pas accès à l'administration, gardent ces deux boutons pour gérer leur propre sécurité.
- Santé du serveur : la taille des documents stockés compte maintenant aussi les factures.

## 0.3.12 (31 octobre 2026)

### Corrections

- Administration du serveur : la **durée de fonctionnement** restait toujours proche de zéro, car l'heure de démarrage était relevée au premier affichage de la page et non au démarrage du serveur. Elle est maintenant juste, et s'affiche en heures et minutes pendant le premier jour.

## 0.3.11 (31 octobre 2026)

### Factures

- **Joindre une facture à une opération** : dans le détail d'une opération, « Joindre une facture » (PDF ou image, 10 Mo au plus) ou « Prendre en photo » (sur téléphone, l'appareil photo s'ouvre directement). Les opérations qui ont une facture sont marquées d'un trombone dans la liste.
- **Noms automatiques** tirés de l'opération : `2026-10-31 - DARTY - Lave-linge - 499,00 EUR.pdf`. Une description facultative (« Lave-linge ») s'ajoute au nom.
- **Nouvelle page « Factures »** : recherche, année, filtre « Garantie en cours », ouverture, et **export ZIP** des factures affichées, sous leurs noms.
- **Fin de garantie** : 1, 2, 3 ou 5 ans après l'achat, ou une date au choix. Un **rappel** arrive dans les notifications et par courriel un mois avant la fin.
- **Envoi par courriel** d'une facture en pièce jointe (comptable, service après-vente…), avec un message facultatif. Il faut que le SMTP soit réglé dans `docker/.env` ; 20 envois par jour et par personne au plus.
- Confidentialité : une facture n'est visible que par ceux qui voient le compte de son opération. Elle est cachée tant que l'opération est dans la corbeille, et supprimée si l'opération l'est définitivement. Les factures sont dans la base de données, donc dans les sauvegardes.

À venir : factures « à rattacher » (enregistrées sans opération, avec propositions), puis photo recadrée sur la facture seulement.

## 0.3.10 (31 octobre 2026)

### Administration du serveur : mises à jour

- Nouvel onglet **Mises à jour** :
  - version en service, dernière version publiée et date de la dernière vérification ;
  - interrupteur **« Mises à jour automatiques »**. Désactivées, les nouvelles versions sont signalées et attendent qu'on les installe ;
  - bouton **« Installer vX.Y.Z »**, après confirmation. Le serveur sauvegarde d'abord, installe, vérifie que l'application répond, et sinon revient à la version précédente avec la sauvegarde. Bouton **« Vérifier maintenant »** ;
  - **notes des versions** à venir (dépliées) et installées, tirées du CHANGELOG de la dernière version ;
  - **historique** : installée, retour en arrière, refusée ;
  - une version qui n'a pas démarré est signalée. Elle n'est plus réessayée automatiquement, mais peut être réinstallée à la main.
- Sur le serveur, `docker/auto-update.sh` accepte `--check` et `--install vX.Y.Z`. Il ne tourne qu'en un exemplaire à la fois et s'exécute depuis une copie de lui-même.

L'administration du serveur est complète : santé et chiffres, mises à jour, sauvegardes, utilisateurs, invitations, IP bloquées et journal.

## 0.3.9 (31 octobre 2026)

### Administration du serveur : invitations

- Nouvel onglet **Invitations**, à côté de l'onglet Utilisateurs :
  - toutes les invitations en attente, **de tous les groupes** : adresse, groupe et rôle, qui l'a envoyée, date de fin de validité ;
  - bouton **« Révoquer »** : le lien cesse de marcher ;
  - bouton **« Inviter »** : l'administrateur du serveur peut inviter dans n'importe quel groupe, même un groupe dont il n'est pas membre. La personne reçoit le lien par courriel, valable 7 jours ;
  - liste des groupes du serveur avec leur nombre de membres et de comptes bancaires.
- Les administrateurs de groupe continuent d'inviter depuis la page Membres de leur groupe.

## 0.3.8 (31 octobre 2026)

### Administration du serveur : sauvegardes

- Nouvel onglet **Sauvegardes** :
  - date de la dernière sauvegarde de nuit, en rouge si elle a plus de 36 heures ou si la dernière sauvegarde a échoué (avec la raison) ;
  - bouton **« Sauvegarder maintenant »**, une sauvegarde toutes les 10 minutes au plus ;
  - liste des sauvegardes (de nuit, manuelles, avant mise à jour) avec leur date et leur taille ;
  - comment restaurer : sur le serveur seulement, la commande est donnée.
- Les sauvegardes ne sont ni téléchargeables ni restaurables depuis le web : elles contiennent toutes les données bancaires.
- Sont gardées les 30 dernières de nuit, les 10 dernières manuelles et les 10 dernières d'avant mise à jour, pour que des sauvegardes manuelles ne fassent jamais disparaître celles de nuit.
- **Sur le serveur**, un dossier d'échange `docker/state/` relie l'application aux scripts de l'hôte, sans jamais contenir de données bancaires. Une unité systemd `owncoffer-request.path` exécute aussitôt les demandes de la page. Avec les mises à jour automatiques, l'ensemble s'installe tout seul à la mise à jour suivante ; sinon, relancez `sudo ./docker/install-auto-update.sh`.
- L'utilisateur de l'image a désormais un identifiant fixe (10001), à qui le dossier d'échange appartient.

## 0.3.7 (31 octobre 2026)

### Administration du serveur

- Nouveau bouton **« Administration du serveur »** dans la barre du haut, visible seulement par l'administrateur du serveur.
- **Santé et chiffres** :
  - version installée, durée de fonctionnement, base de données (joignable, taille), place des documents ;
  - dernière vérification des alertes, écart d'horloge, envoi des courriels (SMTP ou journal), avec un bouton « Envoyer un courriel de test ».
  - Chiffres du serveur, sans aucun montant : comptes utilisateurs (double authentification, bloqués), groupes, comptes bancaires, opérations, imports, règles, invitations en attente, et **taux de classement automatique** des 90 derniers jours par rapport à la cible de 70 %.
- **Utilisateurs** : tous les comptes avec leurs groupes et rôles, double authentification, date de création et dernière activité. On peut **bloquer** un compte (il est déconnecté dans les minutes qui suivent et ne peut plus se connecter, rien n'est supprimé) ou le débloquer.
- **IP bloquées** après trop d'échecs de connexion, avec un bouton pour les débloquer.
- **Journal** des 100 dernières actions sensibles : qui, quoi, quand. Le contenu des changements n'est pas montré.
- À venir : les sauvegardes et les mises à jour (automatiques ou non, à la demande, notes de version).

## 0.3.6 (31 octobre 2026)

### Simulateur d'achat

- Dans la page Prévisions, **« Simuler un achat »** : on saisit un montant, la date de l'achat et la date à laquelle on veut connaître son solde (par défaut le 25 du mois suivant), et éventuellement une catégorie.
- Cinq cartes côte à côte : **sans l'achat** (pour comparer), **comptant**, **en 3 fois**, **en 4 fois** et **le mois suivant**. Chacune donne ses prélèvements, le solde à la date choisie, le point bas et sa date, et prévient en cas de découvert prévu ou d'objectif du mois dépassé.
- Le calcul passe par le moteur de prévision, avec les opérations prévues et, au choix, les dépenses variables estimées. Rien n'est enregistré tant qu'on ne choisit pas.
- **« Choisir et enregistrer »** : le choix comptant ou le mois suivant devient une opération prévue ; en 3 ou 4 fois, il devient un paiement en plusieurs fois dans la page Crédits. Les échéances sont arrondies au centime supérieur, la dernière ajuste, sans frais.

## 0.3.5 (31 octobre 2026)

### Prévisions

- **Dépenses variables estimées dans la courbe du solde** : courses, carburant, sorties… Pour chaque catégorie, l'estimation reprend la **médiane des trois derniers mois complets**, si bien qu'un mois exceptionnel ne la gonfle pas. Les opérations prévues, les virements entre vos comptes et les revenus ne sont pas comptés. Les débits non classés forment une catégorie à part.
- Ce mois-ci, seul le reste est compté (le montant habituel moins ce qui est déjà dépensé), réparti jour par jour jusqu'à la fin du mois. Les mois suivants comptent le montant habituel.
- Sous la courbe : « Dont … de dépenses variables estimées ». Un clic montre le calcul : les mois utilisés, chaque catégorie avec ses montants et sa médiane, ce qui est déjà dépensé ce mois-ci et ce qui reste attendu.
- Un filtre **« Dépenses variables »** permet de les retirer pour ne voir que les opérations prévues.
- Les mois antérieurs à la première opération du compte ne sont pas utilisés. Sans au moins un mois complet d'historique, l'application le signale.
- L'alerte de découvert et le reste à vivre ne changent pas : ils restent calculés sur les seules opérations prévues.

## 0.3.4 (31 octobre 2026)

### Objectifs

- **Projection en fin de mois** sous chaque jauge d'objectif de la page Budget : « À ce rythme : 380 € en fin de mois », ou, si l'objectif risque d'être dépassé, « À ce rythme : 120 € de trop, dépassement vers le 26 » en rouge.
- Le calcul additionne ce qui est déjà dépensé, les opérations prévues de la catégorie encore attendues ce mois-ci, et le rythme des autres dépenses de la catégorie (dépensé depuis le début du mois ÷ jours écoulés, pour chaque jour restant). Le rythme n'est compté qu'après 7 jours, pour qu'un gros achat en début de mois ne soit pas multiplié.
- **Alerte anticipée** : une notification « dépassement prévu vers le … » arrive dès que la projection annonce un dépassement, une seule fois par objectif et par mois, en plus des alertes à 80 % et 100 %.

## 0.3.3 (31 octobre 2026)

### Opérations

- **Les abonnements sont mis en évidence** : chaque opération rattachée à un abonnement porte une icône ↻ et la mention « Abonnement ».
- Nouveau filtre **« Abonnements »** pour ne voir que leurs prélèvements, et bouton **« Liste des abonnements »** pour ouvrir la page des abonnements.
- La fiche d'une opération d'abonnement indique son abonnement, avec un lien vers la liste, au lieu de proposer « Marquer comme abonnement ».

## 0.3.2 (31 octobre 2026)

### Corrigé

- Le bandeau « Annuler » qui apparaît après une action ne restait plus à l'écran indéfiniment en cachant les boutons du bas : il flotte au-dessus de la page et disparaît seul au bout de dix secondes.

## 0.3.1 (31 octobre 2026)

### Crédits

- **La mensualité prélevée fait foi** : un nouveau champ « Mensualité prélevée (assurance comprise) » est rempli tout seul quand le crédit est déclaré ou rattaché depuis un prélèvement. Le tableau d'amortissement, le capital restant, les intérêts, la date de fin et les échéances prévues partent de ce montant. La durée qui en découle est affichée comme une estimation. Sans ce montant, la mensualité est calculée comme avant et présentée comme telle.
- La fiche du crédit indique si la mensualité est prélevée ou calculée, et rappelle que le reste est estimé et que le tableau de la banque fait foi.
- **Documents du crédit** : tableau d'amortissement, offre de prêt, captures d'écran (PDF, image, CSV, texte ou tableur, 10 Mo au plus, 30 par crédit) sont gardés sur le serveur. On les ouvre ou les télécharge depuis la fiche du crédit quand on veut. Ils sont stockés dans la base de données, donc compris dans les sauvegardes, et ne sont envoyés nulle part ailleurs.
- Plus tard (phase 4, avec l'IA en option) : lire ces documents pour proposer les conditions du crédit à valider.

## 0.3.0 (31 octobre 2026)

Suite des ajouts demandés pendant le mois d'essai : on peut annuler une action, et la page Budget s'enrichit.

### Annuler

- Après chaque action dans la fiche d'une opération, un bouton **« Annuler »** remet les choses comme avant. C'est le cas pour un changement de catégorie, une ventilation, le pointage, « Toujours classer ainsi », « C'est un abonnement », « C'est une échéance de crédit » et la mise à la corbeille. Annuler une règle ou un crédit classe à nouveau, sans eux, les opérations qu'ils avaient classées.
- Même chose pour fixer, modifier ou supprimer un objectif.

### Budget

- **Page Budget réorganisée** pour se lire de haut en bas :
  - **bilan de la période** en tête : « Il vous reste… » ou « Vous avez dépensé … de plus que vos revenus », avec deux barres sur la même échelle (revenus en bleu, dépenses et épargne en orange) et l'évolution par rapport à la période précédente ;
  - **reste à vivre** à côté du bilan (ou dessous sur téléphone) ;
  - bandeau des **opérations à classer** avec un bouton « Classer » ;
  - carte **Objectifs du mois** qui réunit tous les objectifs, du plus entamé au moins entamé. Chaque jauge porte un trait qui marque où on devrait en être aujourd'hui pour tenir l'objectif jusqu'à la fin du mois ;
  - **classements** des dépenses et des revenus avec leur total. Les six premières catégories sont affichées et « Voir les … catégories » montre les autres. L'écart avec la moyenne est indiqué par une flèche de couleur, et un drapeau signale les catégories qui ont un objectif ;
  - Revue du mois, Calendrier, Abonnements et réglage du début du mois en raccourcis sous la période.
- **Catégories parentes et sous-catégories mieux distinguées** dans les classements, la page Catégories et le choix d'une catégorie. La catégorie parente est en gras, sur un fond teinté et avec son icône. La sous-catégorie est décalée le long d'un trait, en plus clair et avec une barre plus fine. Pendant une recherche, une sous-catégorie affiche le nom de sa catégorie parente.
- **Reste à vivre** jusqu'à la prochaine paie : solde des comptes courants, moins les prélèvements prévus d'ici la fin du mois de budget, plus les rentrées prévues. Il est aussi ramené à un montant par jour.
- **Alertes d'objectif** : une notification quand une catégorie atteint 80 % puis 100 % de son objectif du mois, une seule fois par seuil. Le calcul se fait sur les comptes que chaque membre peut voir.
- **Calendrier des échéances** : toutes les opérations prévues du mois (loyer, abonnements, échéances de crédit), avec leur état : passée, en retard, sautée ou à venir.
- **Revue du mois** :
  - reste du mois comparé au mois précédent ;
  - catégories en hausse ou en baisse par rapport à la moyenne des trois mois précédents ;
  - objectifs dépassés ;
  - frais bancaires du mois ;
  - plus grosses dépenses ;
  - abonnements prélevés pour un autre montant que prévu, et nouveaux abonnements.

### Opérations et comptes

- **Ventilation** : une opération (un ticket de supermarché, par exemple) se répartit entre plusieurs catégories. Les parts comptent dans le budget, les objectifs et le filtre par catégorie.
- **Solde de contrôle** : saisir le solde affiché par la banque à une date pour le comparer au solde calculé. En cas d'écart, OwnCoffer montre ce qui peut l'expliquer : opérations saisies à la main et non pointées, ou relevé manquant.

### Crédits

- **Rattacher un prélèvement passé à un crédit déjà saisi** : « C'est une échéance de crédit » propose de choisir un crédit existant ou d'en déclarer un nouveau.
  - Le prélèvement est relié à l'échéance la plus proche, même décalée de quelques jours, et classé dans la catégorie du crédit.
  - Un crédit sans compte prend celui du prélèvement. Un crédit sans libellé reconnu prend celui du prélèvement, avec une règle qui classera les prochains automatiquement.
  - Les autres échéances passées retrouvées sur le compte sont rattachées aussi.
  - Le bouton « Annuler » fonctionne comme pour les autres actions.
- **Opérations du crédit** dans la fiche d'un crédit : les prélèvements du compte qui le concernent (rattachés à ses échéances ou classés par sa règle), du plus récent au plus ancien, avec le total payé. Modifier un crédit ne fait plus perdre le rattachement des prélèvements déjà reliés.
- **Paiements en plusieurs fois** (3 ou 4 fois, Alma, Oney…) : un nouveau type dans la page Crédits, sans taux, rangé à part. Il peut être déclaré depuis le premier prélèvement : le montant total est alors calculé à partir du prélèvement.

## 0.2.1 (31 octobre 2026)

### Crédits déclarés depuis une opération

- Dans la fiche d'un prélèvement : **« C'est une échéance de crédit »** ouvre le formulaire du crédit prérempli (organisme, compte, date, catégorie).
- **Capital calculé à partir du prélèvement** : avec le taux, la durée et l'assurance, le capital est déduit de la mensualité constatée. Avec la date de ce prélèvement et la durée restante, on obtient le capital restant dû sans connaître le contrat d'origine. Un avertissement s'affiche si la mensualité calculée s'écarte de plus de 5 % du prélèvement.
- Les prélèvements sont reconnus à leur libellé : une **règle de classement** est créée dans la catégorie du crédit (par défaut celle de son type, par exemple Crédit immobilier), avec une fourchette de ±20 % sur le montant pour ne pas prendre les autres prélèvements du même organisme. Les opérations déjà importées sont classées tout de suite, sauf celles classées à la main.
- Les **échéances passées** retrouvées sur le compte sont rattachées au crédit, et les prochaines le seront à l'import. Une opération prévue créée auparavant pour ces prélèvements est remplacée par celle du crédit.
- Changer la catégorie du crédit change celle de sa règle. Supprimer le crédit supprime sa règle, et les opérations gardent leur catégorie.

### Opérations

- Dans la fiche d'une opération : **« Autres paiements de ce prestataire »** liste les opérations du compte qui ont le même libellé nettoyé, avec leur nombre, leur total et leur moyenne. Le filtre se retire d'un clic.

## 0.2.0 (31 octobre 2026)

Ajouts demandés pendant le mois d'essai de l'alpha.

### Budget et classement des dépenses

- Nouvelle page **Budget** : revenus, dépenses, épargne et reste sur une **semaine**, un **mois** ou une **année**, avec l'écart par rapport à la période précédente.
- **Classement des dépenses** et **des revenus** par catégorie, du plus gros au plus petit : part du total, montant de la période précédente, moyenne des trois périodes précédentes ; un clic déplie les sous-catégories ou ouvre les opérations correspondantes. Les opérations à classer ont leur propre ligne.
- Graphique **revenus et dépenses** des six dernières périodes, avec le détail au survol ou au toucher.
- Les virements entre ses comptes et les catégories « Mouvements internes » ne sont jamais comptés, pour ne rien compter deux fois.
- **Début du mois réglable** (administrateur du groupe) : le mois de budget peut commencer le jour de la paie, du 1er au 28 (par exemple du 27 au 26).
- Opérations : filtre par **catégorie**, sous-catégories comprises.

### Objectifs par catégorie

- Un **objectif mensuel** par catégorie de dépenses (sous-catégories comprises), avec une jauge verte, orange à partir de 80 %, rouge au-delà, et ce qu'il reste à dépenser.
- **Objectif suggéré** d'après la moyenne des trois mois précédents, arrondie aux 10 € supérieurs.

### Abonnements

- Dans la fiche d'une dépense : **« C'est un abonnement »** crée l'opération prévue mensuelle correspondante (même montant, libellé et catégorie, 10 % de tolérance pour les hausses de prix) ; l'opération elle-même en est la première échéance.
- Liste des **abonnements** (depuis la page Budget) avec leur coût par mois et par an ; les abonnements annuels ou hebdomadaires sont ramenés au mois.
- Interrupteur « Abonnement » dans la fenêtre des opérations prévues.

### Crédits

- Nouvelle page **Crédits** : reste à rembourser, total des mensualités et **taux d'endettement** indicatif (mensualités / revenus moyens des trois derniers mois, repère à 35 %).
- Saisie d'un crédit à taux fixe : organisme, type, capital, taux nominal, TAEG, durée, première échéance, assurance mensuelle, frais, compte de prélèvement, catégorie ; la mensualité s'affiche pendant la saisie.
- **Tableau d'amortissement** calculé, année par année ; capital restant dû, intérêts payés et à payer, coût total, pourcentage remboursé, date de fin.
- Avec un compte de prélèvement, les échéances deviennent une **opération prévue** : elles entrent dans le solde prévu et sont rapprochées des prélèvements réels.
- **Simulation de remboursement anticipé** : intérêts économisés et nouvelle date de fin, en gardant la mensualité.
- Calculs indicatifs ; le tableau de la banque fait foi.

## 0.1.2 (31 octobre 2026)

- Fiche d'une opération : elle tient toujours dans l'écran, même petit, son contenu défile, et on l'agrandit ou la réduit en la faisant glisser.
- Choix d'une catégorie : un champ de recherche filtre la liste dès qu'on tape (accents et majuscules ignorés, Entrée choisit la seule catégorie trouvée). Il remplace les longues listes déroulantes dans la fiche d'une opération, les opérations prévues et les règles.
- Nouvelle catégorie **Animaux** : alimentation animale, vétérinaire, assurance, toilettage, garde et pension, accessoires et jouets, autres dépenses. Elle remplace la sous-catégorie « Animaux » d'« Enfants et famille » : dans les foyers existants, celle-ci est déplacée dans « Animaux › Autres dépenses animaux » au démarrage du serveur, avec ses opérations, ses règles et son nom s'il avait été personnalisé. Six règles communautaires en plus (animaleries en ligne, vétérinaires, assurances animaux).
- Fiche d'une opération : « Rechercher ce libellé sur Google » ouvre un nouvel onglet avec le libellé nettoyé, pour identifier un prélèvement inconnu ; le libellé complet de la banque n'est jamais envoyé.
- Classement d'une opération : « Créer la catégorie… » en bas de la recherche ajoute une catégorie (nom, type, catégorie parente) sans quitter la fiche, et l'opération y est classée aussitôt.

## 0.1.1 (31 octobre 2026)

- Correction : après la création du compte administrateur, l'étape de création du groupe était sautée et l'application indiquait « vous ne faites partie d'aucun groupe ». L'accueil propose désormais de créer son foyer quand on n'a aucun groupe.

## 0.1.0 — alpha (31 octobre 2026)

Première version utilisable, pour un usage personnel (décision 0010). À utiliser un mois avant d'ajouter quoi que ce soit (#20).

### Comptes et opérations

- Comptes bancaires : solde initial, seuil d'alerte (découvert autorisé), compte restreint à certains membres.
- Solde actuel, solde pointé et point bas à 30 jours sur chaque compte.
- Opérations : recherche, filtres « À classer » et « Non pointées », pointage, note personnelle, corbeille avec annulation, saisie manuelle.
- Montants en centimes entiers de bout en bout ; un montant ambigu est refusé plutôt que deviné.

### Import des relevés

- Caisse d'Épargne en QIF, OFX et CSV (et tout CSV dont on choisit les colonnes) ; accents, virgule décimale et dates françaises gérés.
- Aperçu avant import : nouvelles opérations, doublons écartés par empreinte (même entre QIF et OFX), doublons possibles à cocher.
- Solde de la banque (OFX) comparé au solde qu'aura OwnCoffer après l'import.
- Compte reconnu d'après le numéro du fichier OFX, sans stocker ce numéro.
- Historique des imports, avec annulation.

### Classement

- 90 catégories standard, renommables, et 154 règles communautaires pour les grandes enseignes.
- Libellés nettoyés : « PRLV SEPA EDF SA REF… » devient « EDF ».
- Ordre : règles du groupe, puis règles communautaires, puis vos choix passés ; l'origine de chaque catégorie est affichée.
- « Toujours classer ainsi » crée une règle et reclasse les opérations concernées ; écran des règles avec testeur de libellé.
- Sur le relevé de démonstration, 70 % des opérations sont classées sans intervention.

### Solde prévu et alertes

- Opérations prévues (loyer, salaire, abonnements), courbe du solde jour par jour sur 30 jours, 90 jours ou 1 an.
- Rapprochement des opérations réelles avec les échéances prévues ; échéances en retard signalées.
- Alerte de découvert prévu dans l'application et par email, vérifiée dès qu'une opération change.

### Sécurité

- Inscription sur invitation seulement ; double authentification (TOTP et codes de secours).
- Blocage automatique des adresses IP après des échecs répétés ; limite de requêtes.
- Chaque point d'accès vérifie groupe, rôle et visibilité du compte, et a son test d'isolation (décision 0016).
- Un seul port publié, derrière Cloudflare ; aucune télémétrie.

### Installation

- Mise à jour automatique des versions publiées : sauvegarde avant, contrôle après, retour à la version précédente et à la sauvegarde en cas d'échec.
- Sauvegarde de la base chaque nuit (30 dernières gardées) et à la demande (`docker/backup.sh`).

### Limites connues

- Une seule banque testée : la Caisse d'Épargne.
- Sauvegardes sur le même serveur seulement : copiez `docker/backups/` ailleurs (chiffré).
- Pas d'IA ni d'objectifs : ils viennent en phase 4.
