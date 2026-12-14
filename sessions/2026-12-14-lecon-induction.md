# 14/12/2026 : leçon « Phénomènes d'induction électromagnétique »

Séance vocale avec Claude, environ 20 minutes. Première simulation de jury.

## Contexte

C'était la première séance sur l'épreuve de leçon, dont je ne connaissais pas encore le format.

**Format de la leçon de physique** (rapport de jury 2026, option physique) :

- le sujet est un titre bref accompagné d'un **« passage obligé »** imposé ;
- **4 h de préparation** ;
- **40 min d'exposé**, chronométrées dès l'entrée du jury ;
- **entretien de 40 min au plus** (« trente minutes environ » selon le même rapport) avec les trois membres du jury.

En 2026, la leçon « Induction électromagnétique » est tombée avec deux passages obligés possibles (rapport 2026, liste des sujets) :

- « Développer une application de l'induction électromagnétique dans la vie quotidienne. »
- « Présenter le principe du freinage par induction et l'illustrer expérimentalement. »

Le plan ci-dessous couvre les deux : la recharge sans fil pour le premier, le freinage par induction pour le second (l'expérience reste à prévoir).

## Plan construit

**Introduction** : la recharge sans fil du téléphone.

**I. Induction de Neumann** (circuit fixe, champ magnétique variable)

1. Flux magnétique à travers un circuit.
2. Loi de Faraday : e = −dΦ/dt.
3. Loi de Lenz.
4. Auto-induction : Φ = L i, donc e = −L di/dt.
5. Inductance mutuelle : Φ = M i. M dépend de la distance et de l'alignement des deux bobines, d'où la nécessité de bien poser le téléphone sur le chargeur.

**II. Induction de Lorentz** (circuit mobile, champ magnétique constant)

1. Les rails de Laplace.
2. Force de Lorentz q v ∧ B sur les électrons de la tige mobile : c'est l'origine de la force électromotrice.
3. Force de Laplace sur la tige parcourue par le courant induit : elle freine la tige (loi de Lenz).
4. Application : le freinage par induction (ralentisseurs des camions, TGV).

## Introduction

Trois essais. Le troisième est bon :

- une accroche concrète (la recharge sans fil) ;
- le phénomène nommé (induction électromagnétique) ;
- une problématique : « comment l'énergie passe-t-elle sans fil ? » ;
- le plan annoncé dans le bon ordre.

## Erreurs et lacunes relevées

| J'ai dit | Correction |
|----------|-----------|
| Faraday, **1931** | **1831** |
| « un objet » | « un **circuit** » |
| « induction magnétique » | « induction **électromagnétique** » |
| Plan annoncé dans l'ordre inverse | Annoncer les parties dans l'ordre où on va les traiter |
| « champ électromagnétique variable » | « champ **magnétique** variable » |
| Dynamo de vélo : la bobine tourne | C'est **l'aimant qui tourne**, la bobine est fixe. C'est donc plutôt un cas de Neumann (champ variable vu par un circuit fixe). Pour illustrer Lorentz, prendre les **rails de Laplace**. |
| « la dérivée du flux **sur** le temps » | « la dérivée du flux **par rapport au** temps » |
| Lenz : « le courant s'oppose au champ » | **Le courant induit, par ses effets, s'oppose à la variation du flux qui lui a donné naissance.** |

Notions que je ne connaissais pas ou mal :

- la **loi de Faraday** (e = −dΦ/dt) ;
- la **loi de Lenz** ;
- ce qu'est une **force électromotrice** : ce n'est pas une force, c'est une **tension**, en **volts** ;
- l'**auto-induction** et la relation Φ = L i ;
- la **force de Lorentz** q v ∧ B dans le contexte de l'induction (circuit mobile).

## Points positifs

- Bonne intuition du flux : le nombre de lignes de champ qui traversent une surface.
- Unité correcte : T·m², c'est-à-dire le weber (Wb).
- Accroche concrète, tirée de la vie quotidienne.
- Nette progression d'un essai d'introduction à l'autre.

## Lien avec ce que reprochent les jurys

D'après la synthèse des rapports (`rapports-de-jury/synthese-erreurs.md`) :

- **Bon point** : partir d'exemples concrets et d'applications. Les jurys reprochent souvent des leçons trop formelles, sans applications ni ordres de grandeur (reproche n° 4).
- **Risque** : des bases fragiles révélées par l'entretien (reproche n° 10). Pendant la séance, Faraday, Lenz et la fem n'étaient pas maîtrisés. Le jury poserait exactement ces questions.
- **Passage obligé** : le traiter tôt, pas dans les deux dernières minutes (reproche n° 5).

## À revoir

- [ ] Énoncer la loi de Faraday, e = −dΦ/dt, et expliquer le signe moins.
- [ ] Énoncer la loi de Lenz mot pour mot : « le courant induit, par ses effets, s'oppose à la variation du flux qui lui a donné naissance ».
- [ ] Définir la force électromotrice (une tension, en volts) et savoir l'orienter.
- [ ] Définir le flux magnétique Φ = ∬ B·dS, avec l'orientation de la surface, et son unité (Wb = T·m²).
- [ ] Auto-induction : Φ = L i, e = −L di/dt, unité de L (henry), ordre de grandeur pour une bobine.
- [ ] Inductance mutuelle : Φ₂ = M i₁, de quoi dépend M, application à la recharge sans fil.
- [ ] Rails de Laplace : établir la fem par la force de Lorentz q v ∧ B, puis l'équation du mouvement avec la force de Laplace.
- [ ] Freinage par induction : principe (courants de Foucault) et une expérience simple pour l'illustrer.
- [ ] Distinguer induction de Neumann (circuit fixe, B variable) et de Lorentz (circuit mobile, B constant), avec un exemple juste pour chacune.
- [ ] Vocabulaire : « circuit », « induction électromagnétique », « champ magnétique », « dérivée par rapport au temps ».
- [ ] Date de la découverte de Faraday : 1831.
- [ ] Annoncer le plan dans l'ordre où on le traite.

Pour réviser : `ressources/femto-physique/electromagnetisme-partie2.pdf` (cours de J. Roussel, chapitre « Induction électromagnétique »).

## Prochaine étape

Continuer la leçon : auto-induction, puis la seconde partie (induction de Lorentz). Avant cela, retravailler les bases d'électromagnétisme : Faraday, Lenz, force électromotrice.
