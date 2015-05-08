# Abandon des shaders
Un des attraits principaux du projet était de pouvoir bénéficier de la puissance des cartes graphique pour faire du calcul distribué.  
Après plusieurs tests, nous avons réalisé que la technologie WebGL n'était pas encore assez mature pour un tel projet et avons donc dû l’abandonner pour plusieurs raisons:
- Il est incroyablement complexe d'implémenter des algorithmes en WebGL à cause des limitations du langage (peu de fonctions à disposition, manque d'opérateurs, etc.). Les utilisateurs auraient donc dû passer en temps beaucoup trop élevé pour implémenter des algorithmes même basiques.
- Un des plus gros problèmes est que WebGL ne supporte pas la double précision. Faire des gros calculs pour au final n’obtenir que quelques chiffres de précision n'a pas d'intérêt.
- Dans les tests que nous avons effectués, les shaders n'étaient souvent pas portables et fonctionnaient rarement sur plus d'un navigateur.
- Il arrivait fréquemment que lorsque la charge de calcul était élevée le driver de la carte graphique plantait.

C'est donc toutes ces raisons qui nous ont incités à abandonner WebGL au profit d'asm.js. Les programmes seront nettement plus simple à écrire pour les utilisateurs et fonctionneront sans problème sur chaque navigateur.