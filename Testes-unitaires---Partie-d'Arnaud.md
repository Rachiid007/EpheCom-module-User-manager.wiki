# Explication des fonctions de testes

**_test_is_valid_pseudo()_** : cette fonction teste la validité du pseudo, c'est-à-dire que le pseudo respecte la norme définie dans le projet.

* si on fourni à cette fonction un entier, celle-ci lève une exception PseudoNotValid
* si on fourni à cette fonction une liste, celle-ci lève une exception PseudoNotValid
* si on fourni à cette fonction un dictionnaire, celle-ci lève une exception PseudoNotValid
* si on fourni à cette fonction une chaine de caractères ayant plus de 4 caractères, celle-ci renvoie True
* si on fourni à cette fonction une chaine de caractères ayant moins de 4 caractères, celle-ci lève une exception PseudoNotValid
* si on fourni à cette fonction une chaine de caractères vide, celle-ci lève une exception PseudoNotValid


**_test_is_valid_security_question()_** : cette fonction teste la validité de la question de sécurité, c'est-à-dire que la question respecte la norme définie dans le projet.

* si on fourni à cette fonction un entier, celle-ci lève une exception SecurityQuestionNotCorrect
* si on fourni à cette fonction une liste, celle-ci lève une exception SecurityQuestionNotCorrect
* si on fourni à cette fonction un dictionnaire, celle-ci lève une exception SecurityQuestionNotCorrect
* si on fourni à cette fonction une chaine de caractères compris entre 5 et 50 caractères, celle-ci renvoie True
* si on fourni à cette fonction une chaine de caractères ayant plus de 50 caractères, celle-ci lève une exception SecurityQuestionNotCorrect
* si on fourni à cette fonction une chaine de caractères ayant moins de 5 caractères, celle-ci lève une exception SecurityQuestionNotCorrect
* si on fourni à cette fonction une chaine vide, celle-ci lève une exception SecurityQuestionNotCorrect

**_test_is_valid_security_answer()_** : cette fonction teste la validité de la réponse de sécurité, c'est-à-dire que la réponse respecte la norme définie dans le projet.
* si on fourni à cette fonction un entier, celle-ci lève une exception SecurityAnswerNotCorrect
* si on fourni à cette fonction une liste, celle-ci lève une exception SecurityAnswerNotCorrect
* si on fourni à cette fonction un dictionnaire, celle-ci lève une exception SecurityAnswerNotCorrect
* si on fourni à cette fonction une chaine de caractères compris entre 5 et 50 caractères, celle-ci renvoie True
**_test_password_encryption()_** : cette fonction vérifie que le cryptage du mot de passe s'effectue correctement.

* si on fournit une chaine de caractère à la fonction, celle-ci renvoit True ou False si le cryptage a bien été fait.

# Schéma des testes

![](https://github.com/Rachiid94/Projet_Dev2/blob/main/images/Test_unit_arnaud.PNG)