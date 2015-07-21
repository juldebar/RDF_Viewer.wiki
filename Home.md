Client Web data.ecoscope.org

# Installation

Les codes sont disponibles sur le dépôt SVN:
https://svn.mpl.ird.fr/umreme-ecoscope/dataEcoscope/dataEcoscope/ 

et sur github
https://github.com/juldebar/RDF_Viewer 


http://openclassrooms.com/courses/un-site-web-dynamique-avec-jquery/jquery-l-histoire-d-un-framework


Préconisations lors de l’installation


# Navigation en trois étapes

Une fois le war déployé, l'application aura la forme décrite ci-dessous.

## Step 1: select one of the a category of resources described in the portal

![step 1](http://mdst-macroes.ird.fr/documentation/RDFization_Foaf_Biblio/step1.png)

## Step 2:  select an instance of a resource category


![step 2](http://mdst-macroes.ird.fr/documentation/RDFization_Foaf_Biblio/step2.png)


## Step 3: consult the metadata of an instance of a resource category

![step 3](http://mdst-macroes.ird.fr/documentation/RDFization_Foaf_Biblio/step3.png)

# Organisation du projet

## Structuration des codes:

Le répertoire ”Category” contient les fichiers suivants:
* Niveau 1: **homeCategory.jsp** qui liste toutes les catégories de ressources (les tuiles de la page d’accueil: bases de données, images, personnes…). Quand on rajoute une catégorie on doit faire le lien dans ce fichier avec les fichiers listés ci-dessous pour que le clic soit effectif (passer au niveau 2). Ce fichier utilise la fonction **loadCategory(typeRessource, endpointLocation)** du fichier “**function.js**” qui switche (avec un **case**) sur le type de ressource à afficher pour compléter la requête SPARQL qui synthétise l’info sur les instances de cette catégorie au niveau 2
* Niveau 2: à ce stade on va trouver autant de fichiers que de catégories de ressources. Chaque fichier contient la liste des instances (liste d’URIs) relatives à cette catégorie de resssources. Chaque fichier utilise la même fonction loadIndividualData(typeRessource, URI, endpointLocation) qui switche sur le type de ressource pour compléter la requête SPARQL qui correspond au type de resssource. Exemples de fichiers
1. **bddCategory**: 
2. **pictureCategory**:
3. indicatorCategory:
4. **publicationCategory**:
5. **atlasCategory**:
* Le répertoire IndividualData (Niveau 3): l’URI de chaque instance listée dans le fichier du niveau 2 sert à adapter un template de requête SPARQL qui va permettre de charger tout ou partie des triplets relatifs à cet URI (vue individu détaillée):
bddIndividualData.jsp:
pictureIndividualData.jsp
indicatorIndividualData.jsp
publicationIndividualData.jsp
atlasIndividualData.jsp….



