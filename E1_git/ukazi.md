# Ukazi uporabljeni na vajah

`gh auth login -h github.com` - login na github z tokenom.

`git pull` - naredi novi lokalni repo, in shrani podatke z repozitorija.

`mkdir E*` - novi folderji z naslednjo strukturo:

| Mapa              | Vaja                                   |
|-------------------|----------------------------------------|
| `E1_git/`         | Nadzor različic z Gitom in GitHubom    |
| `E2_plink/`       | SNP-ji in PLINK                        |
| `E3_raznolikost/` | Genetska raznolikost in diferenciacija |
| `E4_struktura/`   | Populacijska struktura                 |
| `E5_inbriding/`   | Sorodnost, inbriding in ROH            |

`git add .` - ni priporocano uporabljati '.', ampak za tako enostaven repo je vredu

`git commit -m "..."` - novi commit z besedilom

`git push -u origin master` - naredi push na master vejo

`cd E*` in `touch .gitkeep` v vsakem folderju

`git checkout -b E1_test` - nova veja E1_test

`git switch master` - spremeni trenutno vejo na master

`git merge E1_test` - merge master in E1_test, seveda se ne bo nic pokazalo kot log, ker ni bilo spremembe na master veji. Fast-Forward merge.
