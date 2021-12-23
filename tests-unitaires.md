# test_is_valid_email:
Cette fonction permet de tester si un email est dans les normes définies par la méthode.
- Le premier test prend un int et la méthode montre que la méthode renvoie une erreur (EmailNotValid).
- Le second test prend un argument sans @ ni . et la méthode renvoie une erreur (EmailNotValid).
- Le 3 eme test prend un argument sans élément entre le @ et le . et la méthode renvoie une erreur (EmailNotValid).
- Le 4 eme test prend en argument avec 1 seul caractère après le . et la méthode renvoie une erreur (EmailNotValid).
- Le 5 eme test prend en argument un email avec un seul caractère entre le @ et le . et la méthode renvoie true.
- Le 6 eme test prend en argument un email classique et la méthode renvoie true.

# test_is_valid_password:
Cette fonction permet de tester si un mot de passe est dans les normes définies par la méthode.
- Le premier test prend en argument un mot de passe de moins de 7 caractères et la méthode renvoie une erreur (PasswordNotValid).
- Le second test prend en argument un mot de passe de plus de 25 caractères et la méthode renvoie une erreur (PasswordNotValid).
- Le 3 eme test prend en argument un mot de passe comprenant des caractères spéciaux permis  et de chiffres et la méthode renvoie true.
- Le 4 eme test prend en argument un mot de passe composé uniquement de lettre entre 7 et 25 et la méthode renvoie true.

# test_update_verify:
Cette fonction permet de tester si les paramètres entrés à insérer dans la bdd pour l'update d'un profil respectent bien tous les normes individuelles réclamées par les autres méthodes de vérifications appelées.
Les tests essaient chaque paramètre en comptant que tout les autres soient des string vides.
- Le premier test prend en argument un nouveau pseudo de moins de 4 caractères et la méthode renvoie une erreur (PseudoNotValid).
- Le second test prend en argument un nouveau pseudo déja utilisé et la méthode renvoie une erreur (PseudoNotValid).
- Le 3 eme test prend en argument un nouvel email de type int et la méthode renvoie une erreur (EmailNotValid).
- Le 4 eme test prend en argument un nouvel email déja utilisé et la méthode renvoie une erreur (EmailNotValid).
- Le 5 eme test prend en argument un nouveau nom de moins de 4 caractères et la méthode renvoie une erreur (NameNotValid).
- Le 6 eme test prend en argument un nouveau nom de type int et la méthode renvoie une erreur (NameNotValid).
- Le 7 eme test prend en argument un nouveau nom de moins de 4 caractères et la méthode renvoie une erreur (NameNotValid).
- Le 8 eme test prend en argument un nouveau nom de type int et la méthode renvoie une erreur (NameNotValid).
- Le 9 eme test prend en argument un mot de passe de moins de 7 caractères et la méthode renvoie une erreur (PasswordNotValid).
- Le 10 eme test prend en argument un mot de passe normal et une confirmation de mot de passe différente et la méthode renvoie une erreur (PasswordNotValid).
- Le 11 eme test prend en argument une question de sécurité de type int et la méthode renvoie une erreur (SecurityQuestionNotCorrect).
- Le 12 eme test prend en argument une question de sécurité de moins de 5 caractères et la méthode renvoie une erreur (SecurityQuestionNotCorrect).
- Le 13 eme test prend en argument une réponse de sécurité de type int et la méthode renvoie une erreur (SecurityAnswerNotCorrect).
- Le 14 eme test prend en argument une réponse de sécurité de moins de 5 caractères et la méthode renvoie une erreur (SecurityAnswerNotCorrect).
- Le 15 eme test prend en argument un mot de passe incorrect la méthode renvoie un string "current Password not correct !".
- Le 16 eme test prend en argument uniquement des string vide et la méthode renvoie true.
- Le 17 eme test prend en argument tout les updates possibles respectant toutes les normes et la méthode renvoie true.











