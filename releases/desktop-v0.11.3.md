# LiveCam 0.11.3

Version du 2 décembre 2026.

LiveCam réagit mieux quand le service de visage est très demandé ou retire une version du moteur vidéo, la création d'une voix sait quoi faire d'un enregistrement inutilisable, et les bibliothèques qui protègent ses connexions et ses téléchargements sont à jour. Au premier démarrage après cette mise à jour, LiveCam télécharge de nouveau son moteur.

### Modifications

#### Appels

- Quand le service de visage est très demandé, LiveCam attend maintenant le temps que le service lui indique avant de réessayer : votre visage revient plus vite quand une place se libère rapidement.

### Corrections

#### Appels

- Quand le service de visage retire une version du moteur vidéo, LiveCam indique maintenant que cette version n'est plus disponible et revient à la version recommandée si vous en aviez choisi une autre, au lieu de dire que le service a refusé la session.

#### Voix

- Quand un enregistrement ne permet pas de reproduire fidèlement la voix, la création de la voix vous propose maintenant d'essayer un autre enregistrement, au lieu de vous demander de réessayer dans quelques minutes avec le même.
- Un enregistrement assez long pour être découpé en plusieurs extraits n'échoue plus parce que l'un d'eux est inutilisable : la voix est créée à partir des extraits qui fonctionnent, tant qu'au moins la moitié d'entre eux fonctionnent.

### Sécurité

- Trois bibliothèques du moteur de LiveCam passent à des versions corrigées : la liste des autorités de certification auxquelles LiveCam fait confiance pour ses connexions sécurisées ne contient plus une autorité dont les clés de signature ont été compromises, et deux corrections ferment des failles dans le verrouillage des fichiers et le décodage des données. Comme le moteur a changé, LiveCam le télécharge de nouveau au premier démarrage après la mise à jour.
- Les bibliothèques qui sécurisent les connexions de LiveCam et décompressent ses téléchargements passent à des versions qui corrigent des failles connues. Rien ne change dans l'utilisation de LiveCam.

---

Le programme d'installation ci-dessus est le seul fichier à télécharger. Les archives « Source code » sont ajoutées automatiquement par GitHub et ne contiennent pas LiveCam.
