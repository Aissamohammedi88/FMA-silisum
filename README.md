# FMA-silisum
Une instruction FMA met 4 cycles à terminer son calcul dans le silicium : avec un seul accumulateur, le CPU passe 3 cycles à attendre.  En déployant 8 accumulateurs vectoriels indépendants en parallèle (ymm0 à ymm7), le pipeline est gavé à 100% sans aucun trou : 2 FMA par cycle d'horloge, soit 32 opérations mathématiques à chaque pulsation de 0,2 
