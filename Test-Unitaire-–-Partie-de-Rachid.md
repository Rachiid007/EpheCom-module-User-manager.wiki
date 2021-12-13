**_test_is_exist_user_name()_** : cette fonction test si un utilisateur existe déjà dans la base données dans le but d’avoir des utilisateur unique.
* si ont fourni à la cette fonction une chaine vide, celle-ci retourne False.
* si ont fourni à la cette fonction un nom d’utilisateur non existant, celle-ci retourne False.
* si ont fourni à la cette fonction un nom d’utilisateur déjà existant, celle-ci retourne True.


_**test_is_age_min_13_yeas()**_: cette fonction test si l’Age fournis respect bien la norme, c’est-à-dire minimum 13 ans.
* si le paramètre fournis est une chaine vide, celle-ci retourne False.
* si le paramètre fournis est un entier strictement inférieur à 13, celle-ci retourne False.
* si le paramètre fournis est un entier supérieur ou égale à 13, celle-ci retourne True.


_**test_register_verify()**_ : cette fonction test si les données entrée par l’utilisateur sont correct afin de les insérer dans la BDD.
* si le ou les paramètres fournis sont une chaine vide, celle-ci retourne (False, 'Un ou plusieurs champ ne sont pas complété !').
* si le nom d’utilisateur fournis est déjà existant, celle-ci retourne (False, "Le nom d'utilisateur existe déjà !")
* si l’email fournis est déjà existant, celle-ci retourne (False, "L'adresse email existe déjà !")
* Si le MDP ne respecte pas la norme, celle-ci retourne (False, 'Le MDP ne respecte pas la norme !')
* Si les 2 MDP ne sont pas identiques, celle-ci retourne (False, 'Les 2 MDP ne correspondent pas !')
* Enfin, si tous les champs respect les normes est que tous sont correct, celle-ci retourne (True, "L'utilisateur a été créée").

![Tableau avec les différents cas.](https://github.com/Rachiid94/Projet_Dev2/blob/main/images/test_unitaire_tableau_rachid.png)