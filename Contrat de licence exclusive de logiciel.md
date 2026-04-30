---
title: Contrat de licence exclusive de logiciel — Phase 1 (version 2)
scope: Contrat final v2 prêt à présenter au Concessionnaire, intégrant les améliorations validées et le modèle de coefficient objectif
status: prêt_à_présenter
last_update: 2026-04-23
---

# Contrat de licence exclusive de logiciel

*Entre deux micro-entreprises — Phase 1 — Version 2*

---

## Table des matières

- [[#Entre les soussignés]]
- [[#Préambule]]
- [[#Titre I — Objet et cadre général]]
	- [[#Article 1 — Définitions]]
	- [[#Article 2 — Objet du contrat]]
	- [[#Article 3 — Fondement juridique]]
	- [[#Article 4 — Durée et reconduction]]
	- [[#Article 5 — Territoire et segments d'exploitation]]
	- [[#Article 6 — Exclusivité mutuelle]]
- [[#Titre II — Propriété intellectuelle, remise du logiciel et transfert]]
	- [[#Article 7 — Nature de la licence]]
	- [[#Article 8 — Propriété du Concédant]]
	- [[#Article 9 — Propriété des évolutions développées]]
	- [[#Article 10 — Remise du logiciel]]
	- [[#Article 11 — Interdictions techniques]]
	- [[#Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire]]
- [[#Titre III — Rémunération]]
	- [[#Article 13 — Architecture générale]]
	- [[#Article 14 — Redevance de base permanente]]
	- [[#Article 15 — Redevance additionnelle par fonctionnalité]]
	- [[#Article 16 — Plafonnement mensuel global]]
	- [[#Article 17 — Plancher annuel à compter du vingt-cinquième mois]]
	- [[#Article 18 — Grille des coefficients]]
	- [[#Article 19 — Frais d'infrastructure]]
	- [[#Article 20 — Modalités de versement]]
- [[#Titre IV — Obligations techniques et contrôle]]
	- [[#Article 21 — Maintenance corrective]]
	- [[#Article 22 — Délais d'intervention]]
	- [[#Article 23 — Périodes d'indisponibilité des Parties]]
	- [[#Article 24 — État des encaissements, calcul et facturation]]
	- [[#Article 25 — Droit d'audit]]
- [[#Titre V — Évolution de la relation]]
	- [[#Article 26 — Transformation juridique du Concessionnaire]]
	- [[#Article 27 — Clause de révision automatique]]
	- [[#Article 28 — Confidentialité]]
- [[#Titre VI — Résiliation et ses effets]]
	- [[#Article 29 — Résiliation amiable]]
	- [[#Article 30 — Jalons de croissance]]
	- [[#Article 31 — Résiliation pour faute]]
	- [[#Article 32 — Résiliation de plein droit]]
	- [[#Article 33 — Cessation définitive du Concédant]]
	- [[#Article 34 — Cessation de bonne foi et sort des soldes]]
	- [[#Article 35 — Extinction progressive après sept ans]]
	- [[#Article 36 — Retrait des binaires et continuité d'exploitation]]
- [[#Titre VII — Dispositions générales]]
	- [[#Article 37 — Protection des données personnelles]]
	- [[#Article 38 — Non-concurrence]]
	- [[#Article 39 — Force majeure]]
	- [[#Article 40 — Cession et sous-licence]]
	- [[#Article 41 — Notifications]]
	- [[#Article 42 — Indivisibilité et nullité partielle]]
	- [[#Article 43 — Loi applicable et juridiction compétente]]
	- [[#Article 44 — Annexes]]
- [[#Signatures]]

---

## Entre les soussignés

**Le Concédant**

[Nom commercial], micro-entreprise immatriculée sous le numéro SIREN [......], dont le siège est situé [adresse], représentée par [nom du représentant légal], agissant en qualité de [qualité],

Ci-après dénommé « **le Concédant** »,

*D'une part,*

**Le Concessionnaire**

[Nom commercial], micro-entreprise immatriculée sous le numéro SIREN [......], dont le siège est situé [adresse], représentée par [nom du représentant légal], agissant en qualité de [qualité],

Ci-après dénommé « **le Concessionnaire** »,

*D'autre part.*

Le Concédant et le Concessionnaire étant ensemble désignés par « **les Parties** » et individuellement par « **la Partie** ».

---

## Préambule

Les Parties collaborent à la réalisation, à la maintenance et à l'exploitation d'une application mobile destinée à une diffusion sur les plateformes mobiles de distribution *Apple App Store* et *Google Play* (ci-après « **l'Application** »).

Le Concessionnaire porte le concept commercial originel de l'Application et en assure l'exploitation sous son identité commerciale, la relation avec les utilisateurs finaux, les partenariats professionnels, la constitution et l'entretien des bases de données ainsi que l'ensemble des canaux d'encaissement. Le Concédant en développe, en maintient et en fait évoluer le code source ainsi que l'infrastructure technique qui en permet l'exploitation.

Les Parties souhaitent formaliser par le présent contrat les conditions dans lesquelles le Concédant accorde au Concessionnaire, pour une durée déterminée, le droit exclusif d'exploiter l'Application sur les segments définis ci-après, en contrepartie d'une rémunération indexée sur le chiffre d'affaires effectivement encaissé. Les Parties conviennent en outre des modalités de financement différé des évolutions de l'Application, de la facturation des frais d'infrastructure, de la continuité technique, d'un droit d'option de transfert au bénéfice du Concessionnaire, et des conditions d'une éventuelle transformation juridique du Concessionnaire.

**En conséquence, il a été convenu ce qui suit :**

---

## Titre I — Objet et cadre général

### Article 1 — Définitions

Aux fins du présent contrat, les termes employés avec une majuscule initiale ont la signification suivante.

« **L'Application** » désigne le logiciel applicatif dans sa version livrée au jour de la signature, telle qu'identifiée par l'empreinte numérique de la branche principale du dépôt de versionnement du Concédant à cette date, ainsi que l'ensemble de ses évolutions postérieures livrées dans le cadre de l'exécution du présent contrat.

« **Fonctionnalité** » désigne un développement identifiable et devisé, ajouté à l'Application postérieurement à la signature, et faisant l'objet d'une inscription au catalogue des fonctionnalités mentionné à l'[[Annexe 4 - Catalogue initial des fonctionnalités|Annexe 4]].

« **Chiffre d'affaires** » désigne le chiffre d'affaires hors taxes effectivement encaissé par le Concessionnaire au titre de l'exploitation commerciale de l'Application, tous canaux confondus et sans considération de la forme de l'encaissement. Sont notamment comptabilisés les encaissements issus du prestataire de paiement en ligne *Stripe* ou équivalent, les encaissements issus de la facturation directe aux entreprises, aux comités d'entreprise et aux partenaires professionnels, ainsi que tout encaissement reçu par le Concessionnaire sur un compte bancaire professionnel dédié à l'exploitation de l'Application. Le Chiffre d'affaires est entendu net des remboursements effectivement accordés aux clients, des rétrofacturations constatées et des commissions prélevées par les plateformes de distribution.

« **Mois concerné** » désigne, pour le calcul des redevances dues au titre d'un trimestre civil, le mois calendaire au titre duquel le Chiffre d'affaires a été encaissé.

« **Trimestre concerné** » désigne le trimestre civil (janvier-mars, avril-juin, juillet-septembre, octobre-décembre) au titre duquel les redevances sont calculées, facturées et réglées dans les conditions du [[#Article 20 — Modalités de versement|Article 20]].

« **Mise en service d'une Fonctionnalité** » désigne le premier jour du mois calendaire suivant le déploiement effectif en production de ladite Fonctionnalité.

« **Mise en service commerciale de l'Application** » désigne la date du premier jour calendaire à partir duquel l'Application a été effectivement publiée et accessible au téléchargement sur l'une au moins des plateformes de distribution (*Apple App Store* ou *Google Play*) et a donné lieu à au moins un encaissement commercial au titre de l'exploitation. Cette date est arrêtée d'un commun accord entre les Parties et consignée dans un procès-verbal ou dans l'[[Annexe 4 - Catalogue initial des fonctionnalités|Annexe 4]] au jour de la signature.

« **Utilisateur actif** » désigne toute personne physique ou morale titulaire, au dernier jour du Mois concerné, d'un abonnement payant en cours de validité au service de l'Application, ou ayant effectué au cours des trente (30) jours précédents une action caractérisée d'usage commercial de l'Application.

### Article 2 — Objet du contrat

Le Concédant concède au Concessionnaire, qui l'accepte, une licence d'exploitation exclusive, personnelle, non cessible et révocable dans les conditions définies au présent contrat, portant sur l'Application.

Cette licence emporte, au bénéfice du Concessionnaire, les droits de diffusion, de mise à disposition et de commercialisation des binaires compilés de l'Application auprès des utilisateurs finaux et des clients professionnels, sur le territoire et les segments définis aux [[#Article 5 — Territoire et segments d'exploitation|Article 5]] et [[#Article 6 — Exclusivité mutuelle|Article 6]].

Elle n'emporte aucune cession des droits patrimoniaux ou moraux du Concédant sur le code source de l'Application, sous réserve de l'exercice du droit d'option de transfert prévu à l'[[#Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire|Article 12]]. Les droits concédés se limitent strictement à l'exploitation des binaires compilés, à l'exclusion de toute autre forme d'usage, de modification ou de transfert.

### Article 3 — Fondement juridique

Le présent contrat constitue une licence d'exploitation de logiciel au sens des articles L. 122-6 et suivants du Code de la propriété intellectuelle, en considération de la qualité d'auteur du Concédant reconnue par l'article L. 113-9 du même code, et dans le respect des dispositions générales du droit des contrats issues des articles 1101 et suivants du Code civil.

Les Parties conviennent expressément que le présent contrat ne constitue ni une cession de droits d'auteur au sens de l'article L. 131-3 du Code de la propriété intellectuelle, ni une vente de la copie du logiciel au sens de la jurisprudence de la Cour de cassation. La mise à disposition des binaires s'opère sous la forme d'un usage licencié, non cessible, révocable, et ne donne lieu à aucun épuisement des droits du Concédant sur le logiciel concerné.

### Article 4 — Durée et reconduction

Le présent contrat est conclu pour une durée initiale de **cinq (5) années** à compter de sa signature par les Parties.

À l'échéance de la durée initiale, le contrat se renouvelle automatiquement par périodes successives de deux (2) années, sauf dénonciation par l'une des Parties notifiée à l'autre par lettre recommandée avec accusé de réception, moyennant un préavis de six (6) mois avant l'échéance en cours.

Le contrat peut par ailleurs être résilié avant son terme dans les conditions prévues au [[#Titre VI — Résiliation et ses effets|Titre VI]].

### Article 5 — Territoire et segments d'exploitation

Le territoire de la licence concédée est **mondial**. Les Parties pourront, par avenant écrit, restreindre ce territoire à l'Union européenne ou à tout autre périmètre géographique si l'évolution de la stratégie commerciale du Concessionnaire le justifie.

La licence couvre tous les segments d'exploitation commerciale de l'Application mis en œuvre par le Concessionnaire, parmi lesquels et sans que cette liste soit limitative : la clientèle grand public (relation entre professionnel et particulier), les ventes aux comités d'entreprise et d'organismes sociaux, les ventes directes aux entreprises et aux partenaires professionnels, ainsi que tout autre canal de distribution ou segment commercial que le Concessionnaire développerait en cours de contrat.

### Article 6 — Exclusivité mutuelle

**6.1 — Exclusivité au bénéfice du Concessionnaire.** Le Concédant s'engage, pendant toute la durée du contrat, à ne concéder à aucun tiers de licence d'exploitation de l'Application, ni sur le territoire visé à l'[[#Article 5 — Territoire et segments d'exploitation|Article 5]], ni sur aucun des segments qui y sont énumérés.

**6.2 — Engagement symétrique du Concédant.** Le Concédant s'engage en outre, pendant toute la durée du contrat, à ne pas exploiter pour son propre compte, à ne pas développer, à ne pas concéder à un tiers, et à ne pas participer à l'exploitation d'une application logicielle directement concurrente de l'Application sur l'un quelconque des segments couverts par le contrat, **sans l'accord écrit préalable du Concessionnaire**. Cet engagement n'empêche pas le Concédant de travailler pour d'autres clients sur des projets logiciels non directement concurrents de l'Application.

---

## Titre II — Propriété intellectuelle, remise du logiciel et transfert

### Article 7 — Nature de la licence

La licence concédée est **exclusive**, **personnelle**, **non cessible** et **révocable** dans les conditions prévues au présent contrat.

Elle n'emporte en aucun cas transfert de propriété de la copie du logiciel, ni au Concessionnaire, ni aux utilisateurs finaux de l'Application. Les utilisateurs finaux acquièrent, dans le cadre des conditions générales d'utilisation que le Concessionnaire leur oppose, un simple droit d'usage personnel limité à la durée de leur abonnement, dépendant de l'existence de la licence principale entre les Parties.

### Article 8 — Propriété du Concédant

Le Concédant conserve, pendant toute la durée du contrat, la pleine et exclusive propriété du code source de l'Application, de sa documentation technique, de ses éléments d'architecture, de ses composants logiciels et de l'ensemble des droits de propriété intellectuelle qui s'y rattachent, sous la seule réserve de l'exercice par le Concessionnaire du droit d'option de transfert prévu à l'[[#Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire|Article 12]].

Sauf exercice effectif de ce droit d'option, aucune stipulation du présent contrat ne peut être interprétée comme emportant, directement ou indirectement, totalement ou partiellement, cession ou coproduction des droits patrimoniaux du Concédant au bénéfice du Concessionnaire.

### Article 9 — Propriété des évolutions développées

L'ensemble des évolutions, Fonctionnalités, adaptations et dérivés techniques développés par le Concédant au cours du contrat, y compris ceux qui ont été sollicités, spécifiés ou commercialement orientés par le Concessionnaire, demeure la propriété exclusive du Concédant dès leur création. Ils s'intègrent de plein droit au périmètre de la licence concédée, sans qu'il soit besoin d'avenant spécifique, sous réserve de leur inscription au catalogue visé à l'[[Annexe 4 - Catalogue initial des fonctionnalités|Annexe 4]].

Le Concessionnaire ne peut se prévaloir, du fait de ses demandes ou de son financement différé d'une Fonctionnalité, d'aucun droit de coauteur, de copropriété ni d'exploitation autonome de ladite Fonctionnalité, sans préjudice de l'exercice du droit d'option de transfert prévu à l'[[#Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire|Article 12]].

### Article 10 — Remise du logiciel

L'Application est mise à la disposition du Concessionnaire sous la forme de **binaires compilés et signés**, publiés par le Concédant sur les plateformes de distribution *Apple App Store* et *Google Play* via les comptes éditeurs détenus par le Concessionnaire, conformément aux modalités opérationnelles décrites à l'[[Annexe 1 - Inventaire des objets et titulaires|Annexe 1]].

Le code source de l'Application, son dépôt de versionnement, sa documentation technique interne et ses secrets d'exploitation ne sont **pas communiqués** au Concessionnaire pendant l'exécution du contrat. L'exécution du présent contrat ne requiert aucun accès direct du Concessionnaire au dépôt de versionnement du Concédant, ni en lecture, ni en écriture.

En cas de différend technique appelant une vérification du contenu du code source (par exemple, suspicion d'atteinte à la sécurité, litige sur l'exécution d'une Fonctionnalité devisée), les Parties conviennent de recourir à un **expert tiers indépendant** choisi d'un commun accord, tenu par une obligation de confidentialité renforcée, qui aura seul accès au code dans le cadre strict de sa mission de vérification.

La communication effective du code source au Concessionnaire n'intervient que dans l'hypothèse d'un exercice du droit d'option de transfert prévu à l'[[#Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire|Article 12]], dans les conditions qui y sont définies.

### Article 11 — Interdictions techniques

Le Concessionnaire s'interdit expressément, et fait interdiction à ses préposés, sous-traitants ou utilisateurs finaux :

- de procéder ou de faire procéder à toute décompilation, désassemblage, ingénierie inverse, analyse statique ou dynamique visant à reconstituer tout ou partie du code source de l'Application, en dehors des seules exceptions impératives de l'article L. 122-6-1 du Code de la propriété intellectuelle ;
- de modifier, adapter, traduire, arranger ou produire toute œuvre dérivée à partir des binaires de l'Application ;
- de sous-licencier, louer, prêter, mettre en dépôt ou transférer, à titre gratuit ou onéreux, les droits qui lui sont concédés au titre du présent contrat ;
- de reproduire l'Application, ses composants ou sa documentation, au-delà des copies strictement nécessaires à son exploitation normale sur les plateformes de distribution.

La violation de l'une quelconque de ces interdictions constitue un manquement grave justifiant la résiliation immédiate du contrat pour faute, sans préjudice des actions civiles et pénales ouvertes au Concédant, notamment au titre de la contrefaçon.

### Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire

**12.1 — Principe.** Les Parties reconnaissent que l'Application répond à un besoin commercial identifié et porté par le Concessionnaire. À ce titre, le Concessionnaire bénéficie, dans les conditions cumulatives prévues au présent article, d'un droit d'option lui permettant d'acquérir la pleine propriété du code source de l'Application et des droits patrimoniaux d'auteur associés.

**12.2 — Cas d'ouverture.** Le droit d'option peut être exercé par le Concessionnaire dans les circonstances suivantes :

- à tout moment pendant l'exécution du contrat, à l'initiative du Concessionnaire ;
- en cas de notification par le Concédant de sa volonté de cesser son activité de développement et de maintenance de l'Application, laquelle notification ne produit effet que moyennant un préavis de six (6) mois pendant lequel le Concessionnaire conserve la faculté d'exercer son droit d'option ;
- pendant une période de trois (3) mois suivant toute notification de résiliation du contrat, quelle qu'en soit la cause et quelle que soit la Partie à l'origine de la résiliation ;
- en cas de cessation définitive subie par le Concédant (décès, incapacité permanente attestée par certificat médical, liquidation judiciaire), sur demande du Concessionnaire adressée aux ayants droit, successeurs ou liquidateur du Concédant, qui sont tenus de procéder au transfert aux conditions du présent article, sans préjudice des règles de succession ou de procédure collective applicables.

**12.3 — Conditions d'exercice.** L'exercice du droit d'option est subordonné à la réunion cumulative des conditions suivantes :

- demande écrite formelle du Concessionnaire adressée au Concédant (ou à ses ayants droit, successeurs ou liquidateur), notifiée par lettre recommandée avec accusé de réception ou par tout autre moyen équivalent accepté par les Parties, précisant la date souhaitée de prise d'effet du transfert ;
- **remboursement intégral, au plafond de remboursement et par versement effectif, de l'ensemble des Fonctionnalités en financement différé existantes à la date de la demande** ; les soldes éteints par l'option de cessation de bonne foi ou par l'extinction progressive après sept ans ne sont pas réputés remboursés au sens du présent alinéa ;
- régularisation intégrale de toute redevance, de tout frais d'infrastructure ou de toute autre somme due au Concédant à la date de la demande.

**12.4 — Absence d'indemnité complémentaire.** La cession intervenant aux termes du présent article est consentie **sans indemnité spécifique** au-delà des redevances, remboursements de fonctionnalités et frais d'infrastructure déjà perçus par le Concédant à la date de l'exercice. Les Parties pourront, d'un commun accord au moment de l'exercice, convenir d'une indemnité complémentaire reflétant les circonstances particulières de la cession ; à défaut d'accord, la cession est réalisée sans indemnité complémentaire et le droit d'option reste exerçable aux conditions du présent article.

**12.5 — Forme de la cession.** Le transfert est constaté par un acte écrit séparé, respectant les exigences formelles des articles L. 131-2 et L. 131-3 du Code de la propriété intellectuelle. Cet acte énumère distinctement chacun des droits patrimoniaux cédés, parmi lesquels figurent notamment : le droit de reproduction, le droit de représentation, le droit d'adaptation, le droit de traduction, le droit de distribution et le droit de mise à la disposition du public par tout moyen de communication. L'acte précise en outre l'étendue (tous supports et tous modes d'exploitation), la destination (exploitation commerciale de l'Application et de ses dérivés sous quelque forme que ce soit), le lieu (monde entier) et la durée (jusqu'à l'échéance des droits d'auteur sur le code cédé).

Le Concédant conserve intégralement ses droits moraux sur le code source cédé, notamment son droit de paternité et son droit au respect de l'œuvre.

**12.6 — Effets de l'exercice.** La signature de l'acte de cession emporte :

- résiliation de plein droit du présent contrat à la date de prise d'effet du transfert convenue entre les Parties, sans indemnité de rupture due par aucune des Parties ;
- remise au Concessionnaire du code source, du dépôt de versionnement ou d'un miroir intégral de celui-ci, de la documentation technique interne, des procédures de déploiement, des clés et secrets nécessaires à la poursuite autonome de l'exploitation, selon les modalités opérationnelles détaillées à l'[[Annexe 1 - Inventaire des objets et titulaires|Annexe 1]] ;
- engagement du Concédant de ne pas exploiter, développer pour son propre compte, concéder ni participer à l'exploitation d'une application logicielle directement concurrente de l'Application cédée, pendant une durée de **dix-huit (18) mois** à compter de la date effective du transfert, conformément à l'[[#Article 38 — Non-concurrence|Article 38]] ;
- transfert au Concessionnaire des comptes auprès des fournisseurs techniques d'infrastructure, ou résiliation de ces comptes avec bascule préalable des données vers les comptes propres du Concessionnaire, selon le choix de ce dernier.

---

## Titre III — Rémunération

### Article 13 — Architecture générale

La rémunération due par le Concessionnaire au Concédant au titre du présent contrat se compose de trois éléments :

- une **redevance de base** permanente, rémunérant la mise à disposition de l'Application et la maintenance corrective continue ([[#Article 14 — Redevance de base permanente|Article 14]]) ;
- une **redevance additionnelle** temporaire, propre à chaque Fonctionnalité ajoutée postérieurement à la signature et financée en différé ([[#Article 15 — Redevance additionnelle par fonctionnalité|Article 15]]) ;
- des **frais d'infrastructure** distincts des redevances, couvrant les coûts techniques supportés par le Concédant pour l'exploitation de l'Application ([[#Article 19 — Frais d'infrastructure|Article 19]]).

La redevance de base et les redevances additionnelles se cumulent dans la limite du plafonnement mensuel global prévu à l'[[#Article 16 — Plafonnement mensuel global|Article 16]]. Les frais d'infrastructure sont indépendants des redevances et ne sont pas soumis à ce plafonnement.

### Article 14 — Redevance de base permanente

Le Concessionnaire verse au Concédant une redevance correspondant à **six pour cent (6 %)** du Chiffre d'affaires du Trimestre concerné.

Cette redevance rémunère, de manière indissociable : la mise à disposition continue de l'Application au bénéfice du Concessionnaire, la maintenance corrective de fond dans les conditions prévues au [[#Titre IV — Obligations techniques et contrôle|Titre IV]], les mises à jour techniques nécessaires au maintien de la compatibilité avec les systèmes d'exploitation *iOS* et *Android* et avec les exigences des plateformes de distribution, ainsi que les adaptations mineures de l'infrastructure serveur opérée par le Concédant.

Cette redevance est due pour toute la durée du contrat, sans extinction, et quelle que soit l'existence ou non de Fonctionnalités en financement différé.

Le taux de la redevance de base peut être révisé dans les conditions et selon le mécanisme automatique prévus à l'[[#Article 27 — Clause de révision automatique|Article 27]].

### Article 15 — Redevance additionnelle par fonctionnalité

Lorsqu'une Fonctionnalité est ajoutée à l'Application sans paiement comptant intégral par le Concessionnaire, son développement est financé en différé par une redevance additionnelle temporaire appliquée au Chiffre d'affaires.

**15.1 — Plafond de remboursement.** Chaque Fonctionnalité est affectée, à sa commande, d'un **plafond de remboursement** en euros, calculé selon la formule suivante :

> **Plafond = Coût devisé × Coefficient**

Le coefficient applicable est déterminé selon la méthode objective décrite à l'[[Annexe 3 - Grille des coefficients et formule|Annexe 3]], en fonction des indicateurs de traction du projet à la date de la commande et des options retenues par le Concessionnaire.

**15.2 — Pourcentage additionnel.** Chaque Fonctionnalité est affectée d'un pourcentage additionnel fixe, appliqué au Chiffre d'affaires, selon la grille tarifaire par tranche de coût ou, si le Concessionnaire a retenu l'option forfaitaire pour cette Fonctionnalité, selon un taux forfaitaire d'un pour cent (1 %), comme détaillé à l'[[Annexe 3 - Grille des coefficients et formule|Annexe 3]].

**15.3 — Compteur indépendant et extinction automatique.** Chaque Fonctionnalité dispose de son propre compteur de remboursement, indépendant des autres. La redevance additionnelle afférente à une Fonctionnalité cesse d'être due dès lors que le cumul des sommes versées au titre de cette Fonctionnalité atteint son plafond de remboursement. Son compteur est alors clos, et le Concessionnaire n'est tenu d'aucune somme complémentaire à ce titre.

**15.4 — Constat contradictoire des indicateurs de traction.** Les indicateurs de traction servant à la détermination du coefficient sont arrêtés contradictoirement entre les Parties à la date de chaque devis de Fonctionnalité, selon la procédure prévue à l'[[Annexe 3 - Grille des coefficients et formule|Annexe 3]]. Une Fonctionnalité en cours de remboursement conserve son coefficient initial, qui ne peut être revu unilatéralement par l'une ou l'autre des Parties.

### Article 16 — Plafonnement mensuel global

Afin d'éviter une charge excessive sur la trésorerie du Concessionnaire en cas de cumul simultané de la redevance de base et de plusieurs Fonctionnalités en financement différé, la somme de la redevance de base et des redevances additionnelles applicables au Chiffre d'affaires d'un Mois concerné ne peut excéder **trente pour cent (30 %)** dudit Chiffre d'affaires.

En cas d'atteinte de ce plafond, la redevance de base est servie en priorité et intégralement. La somme des redevances additionnelles est alors plafonnée au différentiel entre trente pour cent (30 %) et le taux applicable à la redevance de base ; la répartition effective entre les Fonctionnalités additionnelles en cours s'opère au prorata de leurs soldes restants à rembourser au premier jour du Mois concerné. Cette répartition prolonge mécaniquement la durée d'amortissement de chaque Fonctionnalité sans affecter son plafond de remboursement total.

Les frais d'infrastructure prévus à l'[[#Article 19 — Frais d'infrastructure|Article 19]] ne sont pas inclus dans ce plafonnement et s'y ajoutent.

### Article 17 — Plancher annuel à compter du vingt-cinquième mois

À compter du **premier jour du vingt-cinquième mois** suivant la mise en service commerciale de l'Application, le montant cumulé de la redevance de base versée au Concédant sur toute période de douze mois glissants ne pourra être inférieur à **trois cents euros hors taxes (300 € HT)**.

Si, à l'issue d'une période de douze mois glissants débutant à compter de cette date, le montant cumulé de la redevance de base effectivement versée est inférieur à ce plancher, la différence est due au Concédant par le Concessionnaire, exigible dans les trente jours suivant la clôture de la période glissante considérée.

Aucun plancher n'est applicable durant les vingt-quatre premiers mois suivant la mise en service commerciale de l'Application.

### Article 18 — Grille des coefficients

Le coefficient appliqué à chaque Fonctionnalité en financement différé est calculé selon la méthode objective décrite à l'[[Annexe 3 - Grille des coefficients et formule|Annexe 3]], reposant sur quatre indicateurs de traction observables et mesurables : le chiffre d'affaires annualisé de l'Application, la croissance mensuelle du chiffre d'affaires, le nombre d'utilisateurs actifs, et l'ancienneté du projet depuis sa mise en service commerciale.

Les paramètres numériques de cette méthode (pondérations, seuils des sous-scores, bornes de la probabilité d'échec, grille des coefficients, grille du pourcentage additionnel) sont ceux figurant à l'[[Annexe 3 - Grille des coefficients et formule|Annexe 3]] dans sa version au jour de la signature du présent contrat. Toute modification ultérieure de ces paramètres requiert un avenant signé par les deux Parties, et ne s'applique qu'aux Fonctionnalités commandées postérieurement à cet avenant.

### Article 19 — Frais d'infrastructure

En complément des redevances prévues aux articles précédents, le Concessionnaire verse au Concédant un forfait périodique couvrant les frais techniques d'exploitation de l'infrastructure (hébergement, services de base de données, supervision, stockage, services tiers nécessaires au fonctionnement de l'Application).

**19.1 — Formule de calcul.** Le forfait est déterminé selon la formule suivante, appréciée au dernier jour du Mois concerné :

- au titre de la première tranche de cent (100) Utilisateurs actifs : aucun frais ;
- au titre de chaque tranche complète additionnelle de cent (100) Utilisateurs actifs : **trente euros hors taxes (30 € HT)** par mois.

À titre d'illustration, pour un effectif mensuel de 0 à 99 Utilisateurs actifs, le forfait est nul ; de 100 à 199 Utilisateurs actifs, il est de 30 € HT par mois ; de 200 à 299 Utilisateurs actifs, il est de 60 € HT par mois ; et ainsi de suite par paliers de cent.

**19.2 — Révisabilité.** Si l'évolution technique de l'Application, des services infonuagiques utilisés ou des tarifs des fournisseurs entraîne une modification substantielle du coût d'infrastructure réellement supporté par le Concédant, les Parties se rapprochent de bonne foi pour ajuster la formule ci-dessus par avenant. La demande d'ajustement est appuyée, à la charge de la Partie demanderesse, de justificatifs des coûts réellement supportés. À défaut d'accord dans un délai de soixante (60) jours à compter de la notification de la demande, la formule initiale reste applicable.

**19.3 — Périodicité et indépendance.** Les frais d'infrastructure sont facturés selon la même périodicité trimestrielle que les redevances et payables selon les mêmes modalités. Ils ne sont pas inclus dans le plafonnement mensuel global prévu à l'[[#Article 16 — Plafonnement mensuel global|Article 16]] et ne sont pas couverts par la redevance de base.

### Article 20 — Modalités de versement

**20.1 — Périodicité trimestrielle.** Les redevances dues au titre des articles précédents et les frais d'infrastructure sont versés par le Concessionnaire au Concédant sur une base **trimestrielle**, au plus tard trente (30) jours à compter de la réception de la facture émise par le Concédant conformément à l'[[#Article 24 — État des encaissements, calcul et facturation|Article 24]], par virement bancaire sur le compte communiqué par le Concédant.

**20.2 — Intérêt de retard.** En cas de retard de paiement non régularisé dans un délai de quinze (15) jours à compter d'une mise en demeure adressée par le Concédant au Concessionnaire, sont dus de plein droit : une indemnité forfaitaire pour frais de recouvrement de quarante euros (40 €) par facture en retard, ainsi qu'un intérêt de retard calculé au taux d'intérêt légal majoré de cinq points.

**20.3 — Périodicité mensuelle sur option.** Les Parties peuvent, par simple avenant écrit, convenir de substituer à la périodicité trimestrielle une périodicité mensuelle, notamment si le Chiffre d'affaires dépasse un volume justifiant un rythme plus régulier de versement. La périodicité mensuelle devient alors applicable selon les modalités équivalentes (versement au plus tard le quinze du mois suivant le Mois concerné).

---

## Titre IV — Obligations techniques et contrôle

### Article 21 — Maintenance corrective

Le Concédant assure, dans le cadre de la redevance de base, la maintenance corrective de l'Application. Celle-ci comprend : la correction des anomalies reproductibles affectant le fonctionnement normal de l'Application, la mise en œuvre des correctifs de sécurité nécessaires à la protection des utilisateurs, l'adaptation aux évolutions mineures des systèmes d'exploitation *iOS* et *Android*, ainsi qu'aux évolutions des exigences techniques des plateformes de distribution lorsque celles-ci s'imposent pour conserver la disponibilité de l'Application.

Sont exclus de la maintenance corrective, et relèvent de la maintenance évolutive facturée séparément ou financée en différé selon les modalités de l'[[#Article 15 — Redevance additionnelle par fonctionnalité|Article 15]] et de l'[[Annexe 3 - Grille des coefficients et formule|Annexe 3]] : l'ajout de fonctions nouvelles, les refontes d'interface, les intégrations avec des services tiers non prévus initialement, et plus généralement toute évolution qui ne consiste pas en la correction d'un fonctionnement défaillant par rapport aux spécifications convenues.

### Article 22 — Délais d'intervention

Pour l'exécution de la maintenance corrective, les Parties conviennent des engagements de niveau de service suivants, exprimés en jours ouvrés sur la base du calendrier français.

Les anomalies sont classées par le Concédant, en concertation avec le Concessionnaire en cas de désaccord, selon trois niveaux de gravité.

Une **anomalie bloquante** désigne toute indisponibilité totale de l'Application, toute impossibilité généralisée d'accès au service pour les utilisateurs abonnés, ou toute atteinte caractérisée à la sécurité des données. Le Concédant s'engage à en accuser réception sous cinq (5) jours ouvrés et à mettre en œuvre les mesures correctives sous quinze (15) jours ouvrés.

Une **anomalie majeure** désigne toute défaillance d'une Fonctionnalité essentielle affectant de manière significative l'usage de l'Application par les utilisateurs, sans rendre l'Application globalement inutilisable. Le Concédant s'engage à en accuser réception sous dix (10) jours ouvrés et à mettre en œuvre les mesures correctives sous trente (30) jours ouvrés.

Une **anomalie mineure** désigne toute autre imperfection du fonctionnement de l'Application n'affectant pas significativement son usage. Elle est traitée au fil de l'eau par le Concédant, avec un objectif indicatif de résolution sous soixante (60) jours ouvrés.

Les délais d'intervention prévus au présent article sont des engagements de meilleurs efforts. Leur dépassement répété et non justifié constitue un manquement contractuel susceptible d'ouvrir le recours aux stipulations de l'[[#Article 31 — Résiliation pour faute|Article 31]].

### Article 23 — Périodes d'indisponibilité des Parties

**23.1 — Indisponibilités du Concédant.** Le Concédant peut, dans la limite de **cinq (5) semaines cumulées par année civile**, bénéficier de périodes d'indisponibilité durant lesquelles les engagements de niveau de service prévus à l'[[#Article 22 — Délais d'intervention|Article 22]] sont suspendus.

Les périodes sont notifiées au Concessionnaire par écrit au moins **vingt-et-un (21) jours calendaires** avant leur début. Pendant ces périodes, le Concédant demeure tenu d'accuser réception des signalements d'anomalie bloquante dans un délai de **sept (7) jours calendaires**, et de mettre en œuvre, selon ses meilleurs efforts, les mesures d'urgence minimales nécessaires pour limiter l'impact d'une indisponibilité totale sur les utilisateurs. Le décompte des délais d'intervention reprend à la date de fin de la période notifiée.

**23.2 — Indisponibilités du Concessionnaire.** Symétriquement, le Concessionnaire peut, dans la limite de **trois (3) semaines cumulées par année civile**, bénéficier de périodes d'indisponibilité durant lesquelles les échéances qui lui incombent au titre de l'[[#Article 24 — État des encaissements, calcul et facturation|Article 24]] sont suspendues.

Les périodes sont notifiées au Concédant par écrit au moins **quatorze (14) jours calendaires** avant leur début. Pendant ces périodes, aucune pénalité de retard ni aucun autre mécanisme sanctionnant un retard de transmission du Concessionnaire ne peut être mis en œuvre par le Concédant.

**23.3 — Circonstances exceptionnelles.** En cas de circonstance exceptionnelle imprévisible affectant la disponibilité de l'une des Parties (maladie grave, incapacité temporaire, événement familial majeur), les Parties se rapprochent de bonne foi pour convenir d'un aménagement proportionné et équitable des engagements concernés.

### Article 24 — État des encaissements, calcul et facturation

**24.1 — État des encaissements établi par le Concessionnaire.** Le Concessionnaire communique au Concédant, au plus tard le **vingtième (20) jour** suivant la clôture de chaque Trimestre concerné, un état des encaissements détaillé comportant :

- pour chaque canal d'encaissement (prestataire de paiement en ligne *Stripe*, facturation directe aux comités d'entreprise, facturation directe aux partenaires professionnels, autres canaux) : le montant hors taxes encaissé au titre du Trimestre concerné, avec la ventilation entre paiements reçus, remboursements effectués et commissions prélevées ;
- les pièces justificatives correspondant à chaque canal : extraits et tableaux de bord *Stripe*, copies des factures B2B émises et encaissées, extraits des relevés bancaires pour les encaissements directs ;
- le nombre d'Utilisateurs actifs au dernier jour du Trimestre concerné, avec ventilation mensuelle, pour les besoins du calcul des frais d'infrastructure.

**24.2 — Calcul et facturation par le Concédant.** Sur la base de l'état des encaissements et des Utilisateurs actifs ainsi transmis, le Concédant procède au calcul des redevances (base et additionnelles) et des frais d'infrastructure dus au titre du Trimestre concerné. Il émet à l'attention du Concessionnaire, dans un délai de quinze (15) jours suivant la réception complète de l'état des encaissements, une ou plusieurs factures détaillées, accompagnées d'un récapitulatif comportant :

- la redevance de base, avec son taux et son assiette ;
- les redevances additionnelles pour chaque Fonctionnalité en financement différé, avec pour chacune le pourcentage appliqué, le montant dû au titre du Trimestre concerné et le solde restant à rembourser ;
- les frais d'infrastructure, avec le nombre d'Utilisateurs actifs retenu et la tranche applicable ;
- le total hors taxes, la taxe sur la valeur ajoutée le cas échéant, et le total toutes taxes comprises.

**24.3 — Contestation.** Le Concessionnaire dispose d'un délai de quinze (15) jours calendaires à compter de la réception de la facture pour contester par écrit, auprès du Concédant, tout élément du calcul qu'il estimerait erroné. À défaut de contestation dans ce délai, la facture est réputée acceptée. En cas de contestation, les Parties se rapprochent de bonne foi pour résoudre le différend dans les quinze (15) jours, à défaut de quoi les stipulations relatives à la résolution des différends prévues à l'[[#Article 43 — Loi applicable et juridiction compétente|Article 43]] sont applicables.

**24.4 — Simple retard du Concessionnaire.** Un simple retard de transmission de l'état des encaissements par le Concessionnaire, survenant en dehors des périodes d'indisponibilité notifiées au titre de l'[[#Article 23 — Périodes d'indisponibilité des Parties|Article 23]], n'entraîne aucune pénalité automatique. La répétition d'un tel retard au-delà de trois (3) occurrences sur une période de douze mois glissants, non justifiée par des circonstances exceptionnelles, autorise le Concédant à mettre à la charge du Concessionnaire les frais d'audit prévus à l'[[#Article 25 — Droit d'audit|Article 25]] pour l'exercice concerné.

### Article 25 — Droit d'audit

Le Concédant peut, une fois par année civile, ou à tout moment en cas de doute motivé communiqué par écrit au Concessionnaire, mandater un expert-comptable indépendant inscrit à l'Ordre des experts-comptables aux fins de rapprocher l'ensemble des canaux d'encaissement du Concessionnaire du Chiffre d'affaires effectivement retenu pour le calcul des redevances, ainsi que du décompte des Utilisateurs actifs pour les besoins des frais d'infrastructure.

Le Concessionnaire s'engage à communiquer à l'expert mandaté toute pièce justificative utile (exports *Stripe*, copies de factures, relevés bancaires, extractions de la base utilisateurs) dans un délai de quinze (15) jours ouvrés à compter de la demande.

Les honoraires et frais de l'expert-comptable sont à la charge du Concédant, sauf dans les cas suivants, où ils sont à la charge du Concessionnaire :

- lorsque l'audit révèle un écart entre le Chiffre d'affaires déclaré et le Chiffre d'affaires réel supérieur à **deux pour cent (2 %)** au détriment du Concédant ;
- lorsque l'audit est déclenché à la suite de la répétition des retards de transmission constatés dans les conditions du paragraphe 24.4.

Les sommes non déclarées révélées par l'audit sont, dans tous les cas, dues par le Concessionnaire au Concédant, majorées de l'intérêt de retard contractuel prévu à l'[[#Article 20 — Modalités de versement|Article 20]], dans les trente jours de la notification des conclusions de l'audit.

---

## Titre V — Évolution de la relation

### Article 26 — Transformation juridique du Concessionnaire

En cas de transformation par le Concessionnaire de sa structure juridique (passage de la micro-entreprise à toute forme de société, quelle qu'elle soit), le présent contrat et les Fonctionnalités en cours de remboursement sont transférés de plein droit à la nouvelle structure, moyennant la signature d'un avenant de constatation par les deux Parties.

Le mécanisme de rémunération est réputé inchangé, sous réserve de l'application éventuelle de la clause de révision automatique prévue à l'[[#Article 27 — Clause de révision automatique|Article 27]].

### Article 27 — Clause de révision automatique

**27.1 — Déclencheur.** Lorsque **les deux Parties**, ensemble, exercent leur activité sous une forme juridique soumise à l'impôt sur les sociétés, le taux de la redevance de base prévue à l'[[#Article 14 — Redevance de base permanente|Article 14]] passe automatiquement de **six pour cent (6 %)** à **douze pour cent (12 %)** du Chiffre d'affaires, à compter du premier jour du mois suivant la prise d'effet fiscale du second passage à l'impôt sur les sociétés, que ce soit par voie de constitution d'une nouvelle structure ou par voie d'option fiscale d'une structure existante.

**27.2 — Effets sur les Fonctionnalités en cours.** Les Fonctionnalités en cours de remboursement à la date d'effet de la révision conservent intégralement leur coefficient et leur pourcentage additionnel initiaux, déterminés lors de leur commande respective. La révision ne s'applique qu'à la redevance de base.

**27.3 — Effets sur les Fonctionnalités futures.** Les Fonctionnalités commandées postérieurement à la date d'effet de la révision voient leur coefficient calculé selon la méthode objective de l'[[Annexe 3 - Grille des coefficients et formule|Annexe 3]] avec les indicateurs de traction alors observés ; la révision du socle n'affecte pas directement la grille des coefficients.

**27.4 — Règlement des différends.** En cas de différend sur les modalités précises de la révision (date d'effet, calcul du prorata sur le mois de bascule, interaction avec une éventuelle bascule partielle), les Parties conviennent de recourir à un expert-comptable tiers, choisi d'un commun accord ou, à défaut, désigné par le président du tribunal judiciaire territorialement compétent saisi à la demande de la Partie la plus diligente.

### Article 28 — Confidentialité

Chaque Partie s'engage, pendant toute la durée du contrat et pendant une période de cinq (5) années suivant son terme, à traiter comme strictement confidentielles toutes les informations techniques, commerciales, financières ou stratégiques de l'autre Partie dont elle aurait connaissance à l'occasion de l'exécution du contrat, et notamment : pour le Concédant, l'architecture technique de l'Application, les choix de conception, les performances techniques, les identifiants et secrets d'exploitation ; pour le Concessionnaire, les données commerciales, les indicateurs de performance, les données partenaires et les listes clients.

Chaque Partie s'engage à ne pas divulguer ces informations à des tiers, à ne pas les utiliser à des fins autres que l'exécution du contrat, et à imposer à ses préposés, sous-traitants et conseils une obligation de confidentialité équivalente.

La présente obligation ne s'applique pas aux informations qui seraient du domaine public, qui auraient été légitimement acquises par une Partie auprès d'un tiers, ou dont la divulgation serait imposée par une autorité judiciaire ou administrative compétente.

---

## Titre VI — Résiliation et ses effets

### Article 29 — Résiliation amiable

Le contrat peut être résilié à tout moment, d'un commun accord entre les Parties, moyennant un écrit signé des deux Parties fixant la date d'effet de la résiliation.

Chaque Partie peut également résilier unilatéralement le contrat, sans motif particulier, moyennant un préavis de **six (6) mois** notifié à l'autre Partie par lettre recommandée avec accusé de réception.

### Article 30 — Jalons de croissance

Les Parties reconnaissent expressément que le Concessionnaire est engagé dans une phase de validation progressive de son modèle commercial, laquelle justifie que la rentabilité de l'exploitation de l'Application ne soit pas attendue à court terme. En contrepartie de cette patience commerciale, le Concédant bénéficie d'un droit de résiliation unilatérale, avec un préavis de **six (6) mois**, notifié par lettre recommandée avec accusé de réception, dans les cas suivants :

| Échéance à compter de la mise en service commerciale | Condition déclenchante |
|---|---|
| Fin du **dix-huitième (18ᵉ) mois** | Chiffre d'affaires cumulé depuis la mise en service inférieur à cinq cents euros hors taxes (500 € HT) |
| Fin du **trentième (30ᵉ) mois** | Chiffre d'affaires cumulé depuis la mise en service inférieur à deux mille cinq cents euros hors taxes (2 500 € HT) |
| Fin du **quarante-huitième (48ᵉ) mois** | Chiffre d'affaires cumulé depuis la mise en service inférieur à dix mille euros hors taxes (10 000 € HT) |
| Fin du **soixantième (60ᵉ) mois** | Chiffre d'affaires des douze (12) derniers mois inférieur à huit mille euros hors taxes (8 000 € HT) |

Les seuils figurant au présent article peuvent être ajustés d'un commun accord par avenant écrit, en particulier si les Parties constatent conjointement que le Concessionnaire a mené un repositionnement légitime de son modèle économique justifiant une recalibration des jalons.

### Article 31 — Résiliation pour faute

Chaque Partie peut résilier le contrat pour faute de l'autre Partie, par lettre recommandée avec accusé de réception, en cas de manquement grave non corrigé dans un délai de trente (30) jours à compter d'une mise en demeure restée sans effet.

Constituent notamment des manquements graves susceptibles de justifier la résiliation pour faute, sans que cette liste soit limitative :

- le non-paiement d'une ou plusieurs redevances ou frais d'infrastructure à leur échéance contractuelle, persistant après mise en demeure ;
- le défaut répété de communication de l'état des encaissements prévu à l'[[#Article 24 — État des encaissements, calcul et facturation|Article 24]] ;
- la violation de l'une des interdictions techniques posées à l'[[#Article 11 — Interdictions techniques|Article 11]] ;
- l'atteinte manifeste à l'image, à la réputation ou aux intérêts commerciaux de l'autre Partie ;
- la violation de l'obligation de confidentialité prévue à l'[[#Article 28 — Confidentialité|Article 28]] ;
- la violation de l'obligation d'exclusivité mutuelle prévue à l'[[#Article 6 — Exclusivité mutuelle|Article 6]] ;
- le manquement caractérisé et répété du Concédant à ses obligations de maintenance corrective dans les conditions de l'[[#Article 22 — Délais d'intervention|Article 22]].

La résiliation pour faute prend effet à l'expiration du délai de trente jours en cas de maintien du manquement, sans qu'une saisine préalable du juge soit nécessaire, sous réserve, le cas échéant, du pouvoir d'appréciation a posteriori de ce dernier.

### Article 32 — Résiliation de plein droit

Le contrat est résilié de plein droit, sans qu'il soit besoin d'aucune formalité ni d'aucune intervention judiciaire, dans les cas suivants :

- ouverture à l'encontre du Concessionnaire d'une procédure de liquidation judiciaire ;
- cessation définitive et effective de l'activité du Concessionnaire sans poursuite par un repreneur.

La cessation définitive du Concédant fait l'objet des stipulations particulières de l'[[#Article 33 — Cessation définitive du Concédant|Article 33]].

### Article 33 — Cessation définitive du Concédant

**33.1 — Cessation volontaire.** Le Concédant peut à tout moment notifier au Concessionnaire, par lettre recommandée avec accusé de réception, sa volonté de cesser son activité de développement et de maintenance de l'Application. Cette notification ne produit effet qu'à l'expiration d'un préavis de **six (6) mois** à compter de sa réception, pendant lequel le Concessionnaire peut exercer son droit d'option de transfert prévu à l'[[#Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire|Article 12]].

À défaut d'exercice effectif du droit d'option à l'issue du préavis et aux conditions de l'[[#Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire|Article 12]], le contrat est résilié de plein droit à la date d'expiration du préavis, sans que le Concédant ne soit plus tenu à aucune obligation de développement ou de maintenance au-delà de cette date. Dans cette hypothèse, le Concédant s'interdit, pendant une durée de **douze (12) mois** à compter de la cessation, d'exploiter, de développer, de concéder à un tiers ou de participer à l'exploitation d'une application logicielle directement concurrente de l'Application.

**33.2 — Cessation subie.** En cas de cessation définitive subie par le Concédant (décès, incapacité permanente attestée par certificat médical, liquidation judiciaire), le Concessionnaire peut exercer le droit d'option de transfert prévu à l'[[#Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire|Article 12]], sur demande écrite adressée aux ayants droit, successeurs ou liquidateur du Concédant. Ces derniers sont tenus, sous réserve des règles de succession ou de procédure collective applicables, de procéder au transfert aux conditions prévues à l'[[#Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire|Article 12]].

À défaut d'exercice effectif du droit d'option dans un délai de six (6) mois à compter de la notification par les ayants droit, successeurs ou liquidateur au Concessionnaire de la cessation définitive subie, le contrat est résilié de plein droit à cette échéance.

### Article 34 — Cessation de bonne foi et sort des soldes

Chaque Fonctionnalité en financement différé peut être assortie, à sa commande et au choix du Concessionnaire, de l'**option cessation de bonne foi**. Lorsque cette option est activée, moyennant le supplément de coefficient prévu à l'[[Annexe 3 - Grille des coefficients et formule|Annexe 3]], le solde non amorti de la Fonctionnalité s'éteint de plein droit en cas de cessation effective et de bonne foi de l'activité du Concessionnaire, et ne peut plus être réclamé par le Concédant.

Par dérogation au paragraphe précédent, l'option cessation de bonne foi est **incluse d'office**, sans ajout de coefficient supplémentaire, pour toute Fonctionnalité dont le coût devisé est strictement inférieur à **mille euros hors taxes (1 000 € HT)**.

Pour les Fonctionnalités n'ayant pas activé l'option cessation de bonne foi, le solde non amorti à la date de cessation constitue une créance chirographaire du Concédant, qui s'inscrit à la procédure collective éventuellement ouverte ou qui est recouvrable par les voies de droit commun.

La « cessation effective et de bonne foi » suppose l'absence de poursuite, même sous une autre forme, de l'activité d'exploitation de l'Application ou d'une application directement concurrente par le Concessionnaire ou par toute entité dans laquelle il détiendrait un intérêt substantiel.

### Article 35 — Extinction progressive après sept ans

Si, à l'issue d'un délai de **sept (7) années** à compter de la mise en service d'une Fonctionnalité, son plafond de remboursement n'a pas été intégralement atteint, le solde restant dû au titre de cette Fonctionnalité bascule automatiquement en extinction progressive, à raison de **un vingt-quatrième (1/24)** du solde tel que constaté à la date de bascule en extinction progressive, par mois calendaire, jusqu'à épuisement complet.

Durant cette période d'extinction progressive, la redevance additionnelle applicable au Chiffre d'affaires du Mois concerné continue d'être due dans les mêmes conditions, mais le solde résiduel se réduit mécaniquement chaque mois du montant mensuel d'extinction, qu'un Chiffre d'affaires ait été encaissé ou non. La Fonctionnalité est réputée intégralement soldée à l'échéance des vingt-quatre (24) mois d'extinction progressive.

Cette clause d'extinction progressive est indépendante de l'option cessation de bonne foi prévue à l'[[#Article 34 — Cessation de bonne foi et sort des soldes|Article 34]] et constitue un mécanisme automatique de clôture des Fonctionnalités les plus anciennes.

### Article 36 — Retrait des binaires et continuité d'exploitation

À compter de la date d'effet de la résiliation, quelle qu'en soit la cause, et sous réserve de l'hypothèse d'exercice effectif du droit d'option de transfert prévu à l'[[#Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire|Article 12]], le Concessionnaire s'engage, dans un délai de trente (30) jours calendaires : à retirer les binaires de l'Application des plateformes de distribution ; à cesser toute exploitation commerciale de l'Application sous quelque forme que ce soit ; à ne plus distribuer, redistribuer, céder ou mettre à disposition les binaires de l'Application à quelque tiers que ce soit.

Afin de permettre au Concessionnaire de migrer son activité vers une solution alternative sans rupture de service pour les utilisateurs finaux, le Concédant s'engage à maintenir l'infrastructure technique d'hébergement opérationnelle pendant une période minimale de **quatre-vingt-dix (90) jours** à compter de la date d'effet de la résiliation. Cette prestation de continuité donne lieu à une compensation forfaitaire dont le montant et les modalités sont définis à l'[[Annexe 5 - Compensation forfaitaire de continuité|Annexe 5]].

En l'absence d'exercice du droit d'option de transfert, et sous réserve du respect de la clause de non-concurrence prévue à l'[[#Article 38 — Non-concurrence|Article 38]], le Concédant retrouve la pleine liberté d'exploitation du code source pour ses propres besoins techniques ou pour d'autres projets non concurrents.

---

## Titre VII — Dispositions générales

### Article 37 — Protection des données personnelles

L'exploitation de l'Application donne lieu au traitement de données à caractère personnel concernant les utilisateurs finaux et les partenaires du Concessionnaire. Aux fins du Règlement (UE) 2016/679 du 27 avril 2016 et de la loi n° 78-17 du 6 janvier 1978 modifiée, le Concessionnaire agit en qualité de responsable de traitement et le Concédant en qualité de sous-traitant.

Les obligations respectives des Parties au titre de cette sous-traitance font l'objet du contrat distinct figurant à l'[[Annexe 2 - Contrat de sous-traitance RGPD|Annexe 2]], qui fait partie intégrante du présent contrat.

### Article 38 — Non-concurrence

**38.1 — Durant l'exécution.** Chaque Partie est tenue, pendant toute la durée du contrat, de l'engagement d'exclusivité mutuelle prévu à l'[[#Article 6 — Exclusivité mutuelle|Article 6]].

**38.2 — Après résiliation sans transfert.** Après la résiliation du contrat pour quelque cause que ce soit, et en l'absence d'exercice effectif du droit d'option de transfert de l'[[#Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire|Article 12]], chaque Partie s'interdit, pendant une période de **douze (12) mois**, d'exploiter, de développer, de concéder ou de participer à l'exploitation d'une application logicielle directement concurrente de l'Application sur les segments couverts par le contrat.

**38.3 — Après résiliation avec transfert.** En cas d'exercice effectif du droit d'option de transfert, la durée de non-concurrence du Concédant est portée à **dix-huit (18) mois** à compter de la date effective du transfert, conformément au paragraphe 12.6.

### Article 39 — Force majeure

Aucune des Parties ne pourra être tenue responsable d'un manquement à ses obligations contractuelles lorsque celui-ci résultera directement d'un événement de force majeure au sens de l'article 1218 du Code civil. La Partie invoquant la force majeure en avise l'autre sans délai et met en œuvre ses meilleurs efforts pour limiter les effets de cet événement sur l'exécution du contrat.

Si l'événement de force majeure se prolonge au-delà de six (6) mois consécutifs, chaque Partie peut notifier la résiliation du contrat sans indemnité, moyennant un préavis de trente (30) jours.

### Article 40 — Cession et sous-licence

Aucune des Parties ne peut céder tout ou partie du présent contrat, ni consentir de sous-licence sur les droits qui lui sont concédés, sans l'accord préalable écrit de l'autre Partie, hors le cas particulier du transfert au profit d'une nouvelle structure juridique prévu à l'[[#Article 26 — Transformation juridique du Concessionnaire|Article 26]] et celui de l'exercice du droit d'option prévu à l'[[#Article 12 — Droit d'option de transfert au bénéfice du Concessionnaire|Article 12]].

### Article 41 — Notifications

Toute notification au titre du présent contrat est valablement effectuée par lettre recommandée avec accusé de réception ou par courrier électronique avec accusé de réception à l'adresse communiquée par chaque Partie lors de la signature ou ultérieurement mise à jour par écrit.

### Article 42 — Indivisibilité et nullité partielle

Les Parties conviennent que les stipulations du présent contrat forment un tout indivisible et ont été négociées en considération les unes des autres. Si l'une quelconque des stipulations venait à être déclarée nulle ou inapplicable par une décision juridictionnelle définitive, les Parties se rapprocheront de bonne foi pour lui substituer une stipulation d'effet économique équivalent, sans que la nullité ou l'inapplicabilité de ladite stipulation n'affecte la validité du reste du contrat, à moins que la stipulation concernée n'ait été réputée essentielle par le présent contrat.

### Article 43 — Loi applicable et juridiction compétente

Le présent contrat est régi par le droit français. Tout différend relatif à sa formation, son exécution, son interprétation, sa résiliation ou ses suites fera l'objet, préalablement à toute procédure contentieuse, d'une tentative de résolution amiable par échange écrit entre les Parties pendant une période d'au moins trente (30) jours à compter de la notification par l'une des Parties de l'existence du différend.

À défaut d'accord amiable à l'issue de cette période, le différend sera soumis à la compétence exclusive des tribunaux du ressort de la cour d'appel dans lequel le Concédant a établi son siège.

### Article 44 — Annexes

Les documents suivants sont annexés au présent contrat et en font partie intégrante :

- [[Annexe 1 - Inventaire des objets et titulaires]]
- [[Annexe 2 - Contrat de sous-traitance RGPD]]
- [[Annexe 3 - Grille des coefficients et formule]]
- [[Annexe 4 - Catalogue initial des fonctionnalités]]
- [[Annexe 5 - Compensation forfaitaire de continuité]]

En cas de contradiction entre le corps du contrat et une annexe, les stipulations du corps du contrat prévalent, sauf mention contraire expresse.

---

## Signatures

Fait en deux exemplaires originaux, à [lieu], le [date].

**Pour le Concédant**

[Nom, qualité, signature]

**Pour le Concessionnaire**

[Nom, qualité, signature]

---

> *Avertissement — Le présent contrat constitue un projet rédigé dans le cadre de la structuration d'une relation de licence entre deux micro-entreprises. Avant signature, les Parties sont invitées à le soumettre à la relecture d'un avocat spécialisé en droit du numérique et en propriété intellectuelle, afin de s'assurer de son adéquation au contexte particulier de chaque Partie et de la conformité aux évolutions législatives et jurisprudentielles postérieures à sa rédaction. La portée juridique éventuelle de stipulations antérieures relatives à la titularité du code source de l'Application doit par ailleurs être traitée entre les Parties préalablement ou concomitamment à la signature du présent contrat.*
