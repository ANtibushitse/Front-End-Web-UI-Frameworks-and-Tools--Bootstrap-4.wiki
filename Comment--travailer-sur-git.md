# créer une branche locale

`git checkout -b [nom de la nouvelle branche]`

ça prend la branche courante (``master``) et la créer dans une branche locale.

# pousser cette branche locale sur Github

Après avoir travailler et fait des commits, il  faut  créer cette branche en remote (Github)

`git push -u origin [nom de la nouvelle branche]`

# Faire le pull request

sur GitHub,==> menu Pull request ==>  créer pull request (s'assurer que c'est bien [nom de la nouvelle branche] qu'on veux mettre dans master)

s'il y a une issue dans project, lier cet issue au pull request

si satisfait du pull request, menu pull request  fermer pull request en question  avec Squash commit