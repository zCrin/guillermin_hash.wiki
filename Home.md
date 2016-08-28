# Welcome to the guillermin_hash wiki
Ce wiki a pour objectif de détailler la fonction Javascript (jQuery) de cryptage et de décryptage guillermin_hash() et guillermin_dehash().
##Installer l'API Js(jQuery)
1 Téléchargez le fichier zip de la fonction sur Github  
2 Extraire les fichiers guillermin-hash.api.js, emoji.css et emoji.png  
3 Inclure les fichiers guillermin-hash.api.js, et emoji.css sur votre page web  
### Précautions d'emploi
!!! Attention : le fichier emoji.png doit se trouver dans le même dossier que emoji.css  
!!! Attention : pensez à inclure jQuery dans votre page web  
Note: la version Js(jQuery) de l'API est instable, préférez la version PHP également dans le fichier zip ou vérifiez les résultats obtenus.  
## Crypter une chaîne de caractère avec guillermin_hash()
Après avoir inclus le fichier js(jQuery) de la fonction appelez la fonction comme suit 

    guillermin_hash(string $string, function(result){
        //your code here
     });
>$string = chaîne de caractère à crypter  
result = résultat du cryptage

## Décrypter une chaîne de caractère avec guillermin_dehash()
Après avoir crypter une chaîne avec guillermin_hash, utilisez cette fonction pour décrypter la chaine.  
!!! Important : ne mofifiez JAMAIS la chaine cryptée. N'enlevez aucun caractère même les espaces et n'en rajoutez aucun.  

    guillermin_dehash(string $string[,boolean $new_line], function(result){
        //your code here
    });
>$string = chaîne NON MODIFIÉE à décrypter  
$new_line = retour à la ligne sous forme <br /> (false), \n(true)  
result = résultat du décryptage

Voilà vous pouvez utiliser la fonction