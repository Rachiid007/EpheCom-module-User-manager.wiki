_**is_not_exist_pseudo()**_ : cette fonction vérifie si le pseudo existe dans la base données dans le but d’avoir des utilisateur unique.

si on fournit à cette fonction :
> une chaine vide, celle-ci lève une exception PseudoNotValid.
> un pseudo déjà existant, celle-ci lève une exception PseudoNotValid.
> un pseudo non existant, celle-ci retourne True.


_**test_is_age_min_13_yeas()**_: cette fonction test si l’Age fournis respect bien la norme, c’est-à-dire minimum 13 ans.

si on fournit à cette fonction :
> une chaine vide, celle-ci lève une exception AgeNotValid.
> une date strictement inférieur à 13, celle-ci lève une exception AgeNotValid.
> une date strictement supérieur ou égale à 13, celle-ci  retourne True.


_**test_register_verify()**_ : cette fonction test si les données entrée par l’utilisateur sont correct afin de les insérer dans la BDD.
* si le ou les paramètres fournis sont une chaine vide, celle-ci lève une exception PseudoNotValid.
* si le nom d’utilisateur fournis est déjà existant, celle-ci lève une exception PseudoNotValid.
* si l’email fournis est déjà existant, celle-ci lève une exception EmailNotValid.
* Si le MDP ne respecte pas la norme, celle-ci lève une exception PseudoNotValid.
* Si les 2 MDP ne sont pas identiques, celle-ci lève une exception PasswordsNotSame.
* Enfin, si tous les champs respect les normes est que tous sont correct, celle-ci retourne True.

![Tableau avec les différents cas.](https://github.com/Rachiid94/Projet_Dev2/blob/main/images/test-unit_Rachid.png)