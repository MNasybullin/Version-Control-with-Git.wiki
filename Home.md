## Welcome to the Version-Control-with-Git wiki!


**git init** - Инициализация пустого локального репозитория.

**git status** - Просмотр статус файла.

**git add** - Добавить контент.

**git commit** - Зафиксировать контент.

**git log** - Просмотреть историю коммитов. (git log --oneline) (git log --oneline --graph) (git log --oneline --graph --all)

**git push** - Отправить зафиксированные файлы на удаленный репозиторий.

***

**git show** - Показать содержимое последнего зафиксированного контента.

**git tag** - Посмотреть теги.

**git tag -a -m "сообщение" v0.1** - добавить тег (v0.1).

**git tag -d v0.1** - Удалить тег, где v0.1 название тега.

***

**git branch** - Просмотреть ветки.

**git branch featureX** - Создать ветку под название featureX

**git checkout featureX** - Перейти на ветку featureX

**git checkout -b featureX** - Создать и перейти на ветку featureX 

**git checkout HEAD~** - Посмотреть первый коммит в ветке

**git branch -D featureX** - Удалить ветку featureX

Если хотите вернуть удаленную ветку с коммитами : **git checkout -b featureX d0033d4** - где d0033d4 это SHA-1 коммита. Посмотреть его можно командой **git reflog***


***

**Быстрое слияние :**

У нас есть две ветки master и feature2. В master последний коммит "add feature 1". В feature2 последний коммит "add feature 2".
Чтобы сделать быстрое слияние, необходимо перейти в ветку master (**git checkout master**). и выполнить следующую команду : **git merge feature2**. И так у нас произошло быстрое слияние, после этого можно удалить ветку feature2 (**git branch -D feature2**)

**Слияние с коммитом :**

У нас есть две ветки master и feature3.  В master последний коммит "add feature 1". В feature3 последний коммит "add feature 3".
Чтобы сделать слияние с коммитом, необходимо перейти в ветку master (**git checkout master**). и выполнить следующую команду : **git merge --no-ff feature3**. (Параметр --no-ff создаст фиксацию слияния) И так у нас произошло слияние с коммитом.