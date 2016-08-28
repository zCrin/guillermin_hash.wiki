Ce wiki a pour objectif de détailler la fonction PHP de cryptage et de décryptage guillermin_hash() et guillermin_dehash().
##Installer l'API PHP
1 Téléchargez le fichier zip de la fonction sur Github  
2 Extraire les fichiers guillermin-hash.api.php, emoji.css et emoji.png  
3 Inclure les fichiers guillermin-hash.api.php, et emoji.css sur votre page web  
### Précautions d'emploi
!!! Attention : le fichier emoji.png doit se trouver dans le même dossier que emoji.css  
## Crypter une chaîne de caractère avec guillermin_hash()
Après avoir inclus le fichier PHP de la fonction appelez la fonction comme suit 

    string guillermin_hash(string $string)

>$string = chaîne de caractère à crypter  

## Décrypter une chaîne de caractère avec guillermin_dehash()
Après avoir crypter une chaîne avec guillermin_hash, utilisez cette fonction pour décrypter la chaine.  
!!! Important : ne mofifiez JAMAIS la chaine cryptée. N'enlevez aucun caractère même les espaces et n'en rajoutez aucun.  

    string guillermin_dehash(string $string[,boolean $new_line])

>$string = chaîne NON MODIFIÉE à décrypter  
$new_line = retour à la ligne sous forme <br />(false), \n(true)  
