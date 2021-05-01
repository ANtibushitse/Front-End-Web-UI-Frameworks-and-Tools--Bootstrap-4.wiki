#  Afin de  mieux faire la gestion du projet  il est préférable de : 

1. se placer sur (`git checkout`) `master` et faire un `pull` afin de récuperer les derniers changement de origin/master (remote) vers master (local)
2. créer une branche local pour le travail prévu:

`git checkout -b [nom de la nouvelle branche]`

3. ajouter cette branche en remote (a ne faire qu'une seul fois, apres ca, c'est juste des pushs)

`git push -u origin [nom de la nouvelle branche]`

4. faire des commits réguliers sur la branche  locale et remote 

* en locale:
`git commit -m [message]`

* en remote:
`git push`  

5. une fois terminé le travail, faire un pull request sur gitHub
    * sur Github: 
    1. Pull request  en s'assurant être sur la bonne branches
    2. si satisfait fermer pull request  avec squash and  commit

# faire des commits réguliers sur la branche  locale et remote 

* en locale:

`git commit`
* en remote:

`git checkout -b [nom de la nouvelle branche]`

# changer de branche locale

`git chechout`[nom de la branche pour changer de branche 

 # Créer une branche local à chaques etapes terminer 

`git checkout -b [nom de la nouvelle branche]`

Après avoir travailler et fait des commits, il  faut  créer cette branche en remote (Github)

# Faire le pull request

git checkout master



git checkout master

# Si jamais le Network est désordonné

1. `git reset --hard`
  
2. `git pull`

3. `git checkout [nom de la branche]`

4. S'assurer que tu n'a pas de changement en cours, si oui, tu les commits!!

5. `git merge master

6. Resoudre tout les conflits dans  vsc et ensuite 

7. `git push`
