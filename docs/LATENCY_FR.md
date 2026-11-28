# Fréquences et latence — 1.53.1 / build 1057

## Distinguer capture et affichage

Le sélecteur de résolution/fréquence représente ce que le pilote du boîtier livre par USB. La résolution de l’écran et l’agrandissement FSR sont indépendants. Une entrée 1080p60 peut être agrandie sur un écran 2560 × 1440 ou 3840 × 2160 ; cela ne transforme pas le boîtier en capture 1440p60 et ne crée pas d’images supplémentaires.

La liste inclut désormais la cadence nominale et les fréquences minimale/maximale explicitement déclarées par le pilote. Certains pilotes annoncent par exemple 30 fps comme valeur nominale et 60 fps comme maximum. Le logiciel configure alors la fréquence choisie sur le format natif avant la conversion d’image. Aucun 60 fps n’est ajouté si le pilote ne le déclare pas. Une plage ne garantit pas toutes les fréquences intermédiaires ; elles ne sont pas inventées.

Référence : [fréquence maximale Media Foundation](https://learn.microsoft.com/en-us/windows/win32/medfound/mf-mt-frame-rate-range-max).

## Changement de traitement en 1.53.1

L’encodage automatique du replay et l’enregistrement pouvaient retenir le thread de capture, qui ne demandait l’image USB suivante qu’après leur traitement. La 1.53.1 les déplace sur un worker séparé. Sous charge, une seule image récente attend l’encodage ; la suivante remplace celle qui n’a pas encore été traitée. Les horodatages d’origine restent conservés. Le fichier peut présenter des images manquantes ou des pauses si l’encodeur ne suit pas, tandis que la capture continue à alimenter l’aperçu.

Ce correctif traite une cause de retard trouvée dans le code. Il ne mesure pas le délai physique du boîtier, de la console, du GPU ou de l’écran. Aucun résultat de performances sur RTX 4060 n’est déduit d’une autre carte graphique.

## Comparaison chez le testeur

1. Comparez 1.53.0 et 1.53.1 avec le même boîtier, la même source HDMI, la même résolution/fréquence, le même écran et les mêmes réglages Image/ICC. Commencez en mode **Douce**, puis refaites la comparaison avec FSR si souhaité.
2. Notez la résolution choisie, les fps sélectionnés et le débit réellement indiqué. Si « 2K » désigne l’écran, laissez l’entrée sur un format pris en charge par le boîtier et utilisez l’agrandissement pour remplir l’écran.
3. Comparez le retard sur une action manette répétable, au démarrage puis après quelques minutes, en fenêtre et en plein écran. Indiquez si l’enregistrement était actif.
4. Après reproduction, ouvrez **Paramètres > Avancé > Exporter le diagnostic**. Le résumé contient le format demandé/négocié, les fps mesurés, les modes déclarés par le pilote, le choix FSR, l’adaptateur GPU réellement utilisé et les images d’enregistrement remplacées sous charge. Le dossier contient aussi la configuration et le journal ; relisez-le avant de le partager.

Pour un retour exploitable, précisez la version de l’application, le modèle exact du boîtier, le format HDMI de la console, la résolution/fréquence sélectionnées et si le délai persiste avec FSR désactivé.
