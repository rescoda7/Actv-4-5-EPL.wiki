# Model de desenvolupament

El model de desenvolupament en què es basa el projecte és l'anomenat **comunitari**.

El projecte comunitari es basa en una evolució natural d'un projecte monàrquic, que es regeix per un nombre significatiu de col·laboradors, i es centra en una contractació contínua per avançar en el projecte.


# Estructura social 

L'estructura social d'aquest projecte està sustentada en una **democràcia basada en el consens**.

La presa de decisions d'aquest tipus d'estructura social es fa democraticament entre tots els col·laboradors i les seves contribucions són revisades exhaustivament per tots ells.

Pel que fa la resolució de conflictes, si s'escau, una comitè directiu de membres sèniors serà l'encarregat de decidir la direcció estratègica a seguir en cada cas.

Aquest model treballa amb unes eines de suport molt actives, com llistes de correus, fòrums, rastrejadors d'errors, etc.


# Política de contribucions

Existeixen dues maneres de contribuir amb el projecte:

* Mitjançant la **notificació d'errors o *bugs*** que es puguin trobar en el producte o servei.

* A través d'**aportacions i modificacions de codi** per a la seva millora.

## Notificació d'errors o *bugs*

Els informes de notificació d’errors són molt útils per als desenvolupadors de qualsevol projecte. Aquest tipus d’aportació és senzilla de realitzar i presenta una gran agilitat. 

En cas que es detecti qualsevol problema, es pot contactar amb els desenvolupadors i fer-los-hi arribar una notificació que contingui una descripció del mateix, els passos per reproduir-lo i tota aquella informació que pugui ser útil per a la seva resolució. Cal presentar la notificació del problema detectat mitjançant YouTrack, l’eina pròpia de JetBrains que, entre altres coses, s’utilitza per fer el seguiment dels errors.

Abans de notificar un problema, és recomanable revisar els que ja conté la plataforma per veure si n’hi ha algun que coincideix i, d’aquesta manera, evitar duplicitats. Donat el cas, es pot votar la notificació d’error per fer saber als desenvolupadors que també ens hem trobat amb el mateix problema.


## Aportacions i modificacions de codi

En cas que es vulgui millorar el codi ja, sigui fent aportacions o modificacions del mateix, pot fer-se mitjançant la utilització de “patches”.

Un fitxer *.patch* és un fitxer de text pla que conté el codi font d’un “parche”, juntament amb les metadades per controlar-lo. A més, existeixen regles estrictes perquè aquest pugui ser integrat de manera exitosa.

Per presentar la millora del codi, es pot crear una nova “issue” i adjuntar-li el “patch” corresponent o bé adjuntar-lo en una “issue” que ja hagi estat creada per una altra persona. Abans de lliurar el “patch”, s’ha de garantir que segueixi les directrius de codificació de la companyia.

Alternativament, es pot fer un "fork" del repositori “intellij-community” (que conté el directori “python” on es pot trobar el codi font de PyCharm Community Edition), realitzar els canvis corresponents i presentar una "pull request". Un desenvolupador del projecte la revisarà i si compleix els criteris de qualitat i s'adapta de manera correcta a la resta del codi, es notificarà l'acceptació del "patch".

Els desenvolupadors amb un llarg historial d'enviament de “patches” d'alta qualitat poden obtenir drets per realitzar “commits” i millorar el codi de manera directa.
Per obtenir informació sobre com crear i aplicar els “patches”, podeu visitar [aquest enllaç]( https://www.jetbrains.com/help/idea/using-patches.html).