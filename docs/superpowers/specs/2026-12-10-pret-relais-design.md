# Prêt relais plus précis dans « 1 · Budget max » — conception courte

## Pourquoi
Smaïn utilise la section « Prêt relais » du budget max avec ses clients et pour les dossiers bancaires. Le calcul actuel (quotité × prix de revente − capital restant dû) est trop simple : le budget affiché peut être trop optimiste, et ni le client ni la banque ne voient ce qui reste après la vente.

## Objectifs (pistes 1 à 7, toutes demandées)
1. **Intérêts mensuels dans l'endettement.** Relais non lissé, intérêts payés chaque mois : ils réduisent la mensualité disponible (la banque les compte). Lissé : déjà pris dans le lissage, rien ne change. Intérêts à la vente : aucune charge mensuelle.
2. **Ancien crédit du bien vendu relié au relais.** Nouveau choix « Crédit du bien vendu » : *Aucun* / *Payé jusqu'à la vente* (mensualité à saisir, comptée dans les charges, s'arrête à la fin du relais dans le plan) / *Racheté par le relais* (relais = quotité × valeur ; le capital restant dû et les indemnités sont soldés au départ ; plus de mensualité). Note : ne pas ressaisir ce crédit dans « Crédits en cours ».
3. **Ce qu'il reste après la vente** : prix de vente − frais de vente (agence, diagnostics) − capital restant dû − indemnités de remboursement anticipé − relais − intérêts payés à la vente. Montant négatif en rouge : « il manquera … € à la vente ».
4. **Quotité selon l'étape** : boutons Estimation 60 % / Estimation d'agence 70 % / Compromis signé 80 % (la case reste modifiable).
5. **Vente plus difficile** : reste si le bien se vend 10 % moins cher ; coût en plus si la vente a lieu 6 mois plus tard (intérêts du relais + mensualités de l'ancien crédit).
6. **Durée** : alerte au-delà de 24 mois (durée habituelle maximale, renouvellement compris).
7. **Documents** : bloc « Prêt relais » dans la fiche de solvabilité du budget et dans celle du plan (valeur, quotité, crédit du bien vendu, montant, intérêts, frais, reste après la vente).

## Non-objectifs
- Pas de nouvel onglet ; pas de changement du « Diagnostic détaillé » (08) ni de l'ancienne « Suite patrimoniale ».
- Pas de calcul fiscal (plus-value) : résidence principale, exonérée.
- Le reste après la vente n'est pas réinjecté automatiquement dans le financement.

## Contraintes
- Les dossiers déjà enregistrés sans les nouveaux champs gardent exactement le même calcul qu'aujourd'hui, sauf la piste 1 (correction voulue).
- Chiffres jamais inventés : valeurs par défaut affichées comme hypothèses.

## Approches
- **Retenue :** une seule fonction de calcul du relais (`calcRelais`) dans 07, utilisée par le budget, le passage au plan, l'encadré d'information et les deux fiches. Une seule source de vérité, pas d'écart entre écrans.
- Écartée : calculs dupliqués dans chaque écran (risque d'écarts, déjà vu avec les crédits lissés).
- Écartée : déplacer le relais dans le moteur du plan (01) : beaucoup plus lourd, inutile pour ces pistes.

## Choix laissés au constructeur (mes décisions)
- Indemnités vides = estimation prudente de 3 % du capital restant dû (plafond légal), signalée comme estimation ; 0 saisi = pas d'indemnités.
- Frais de vente vides = 0 (prix net vendeur).
- Rachat : capital restant dû + indemnités passent dans « Crédits soldés » (mécanisme existant), le relais garde son montant total pour les intérêts.
