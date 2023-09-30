## Welcome to the Version-Control-with-Git wiki!

! Параметры с маленьком буквы (-d, -a и тд) обычное действие. Если написать их с большой буквы, то говорим сделать это действие принудительно.

**git init** - Инициализация пустого локального репозитория.

**git status** - Просмотр статус файла.

**git diff** - Просмотр различий локальных изменений то последней версией.

**git add** - Добавить контент.

**git reset** - Отменяет выполнение команды `git add` 

**git commit** - Зафиксировать контент.

**git commit -a** - Здесь -a это (git add *)

**git log** - Просмотреть историю коммитов. (git log --oneline) (git log --oneline --graph) (git log --oneline --graph --all)


***


**git push** - Отправить зафиксированные файлы на удаленный репозиторий.

**git fetch** - Получить последние коммиты из удаленного репозитория.

**git pull** - Получить последние коммиты из удаленного репозитория и выполнить быстрое слияние (git merge).

***

**git show** - Показать содержимое последнего зафиксированного контента.

**git tag** - Посмотреть теги.

**git tag -a -m "сообщение" v0.1** - добавить тег (v0.1).

**git tag -d v0.1** - Удалить тег, где v0.1 название тега.

***

**git checkout <имя файла>** - отменить изменения в определенном файле до индексации

**git reset --hard HEAD** - отменить изменения во всех файлах до индексации

***

**git branch** - Просмотреть ветки.

**git branch featureX** - Создать ветку под название featureX

**git checkout featureX** - Перейти на ветку featureX

**git checkout -b featureX** - Создать и перейти на ветку featureX 

**git checkout HEAD~** - Посмотреть первый коммит в ветке

**git branch -d featureX** - Удалить ветку featureX. Если -D то принудительно.

Если хотите вернуть удаленную ветку с коммитами : **git checkout -b featureX d0033d4** - где d0033d4 это SHA-1 коммита. Посмотреть его можно командой **git reflog***


***

**Быстрое слияние :**

У нас есть две ветки master и feature2. В master последний коммит "add feature 1". В feature2 последний коммит "add feature 2".
Чтобы сделать быстрое слияние, необходимо перейти в ветку master (**git checkout master**). и выполнить следующую команду : **git merge feature2**. И так у нас произошло быстрое слияние, после этого можно удалить ветку feature2 (**git branch -D feature2**)

**Слияние с коммитом :**

У нас есть две ветки master и feature3.  В master последний коммит "add feature 1". В feature3 последний коммит "add feature 3".
Чтобы сделать слияние с коммитом, необходимо перейти в ветку master (**git checkout master**). и выполнить следующую команду : **git merge --no-ff feature3**. (Параметр --no-ff создаст фиксацию слияния) И так у нас произошло слияние с коммитом.

**Разрешение конфликтов слияния :**

У нас есть две ветки master и feature2. В master первый коммит "add feature 1" с содержанием в файле fileA.txt ("feature 1"). В feature2 ветке коммит "add feature 2" с содержанием в файле fileA.txt ("feature 1 feature 2"). Создаем в ветке master еще 1 коммит "add feature 3" с содержанием в файле fileA.txt ("feature 1 feature 3"). Тем самым мы создали ветки содержащие конфликт слияния. В master и feature2 ветках изменили один и тот же кусок fileA.txt разными способами.

Теперь объединим ветви, разрешив конфликт слияния : Убедитесь, что вы находитесь в ветке master (**git checkout master**). Выполните **git merge feature2** , вы увидите, что есть конфликт слияния. (выполните git status чтобы посмотреть). Вместо того, чтобы исправлять конфликт прямо сейчас, прервите процесс слияния, выполнив **git merge --abort**.
 На этот раз разрешим конфликт слияния. Повторите попытку слияния. Отредактируйте fileA.txt, чтобы разрешить конфликт слияния. Удалите маркеры конфликта и убедитесь, что файл содержит три строки текста: «feature 1», «feature 2» и «feature 3». Далее выполните **git add fileA.txt** и **git commit**. Удалите ветвь feature2. Используйте команду **git log --oneline --graph** чтобы посмотреть результат слияния.

***

**Перебазирование ветки :**

**Из этого:**
![](https://github.com/MNasybullin/Version-Control-with-Git/blob/master/screenshots/git_rebase1.png)

**получить это :**
![](https://github.com/MNasybullin/Version-Control-with-Git/blob/master/screenshots/git_rebase2.png)



У нас есть две ветки master и feature1. В master первый коммит "add fileA.txt" с содержанием в файле fileA.txt (""). В feature1 ветке коммит "add feature 1 wip" с содержанием в файле fileA.txt ("feature 1 wip"). Создаем в ветке master еще 1 коммит "add fileB.txt" с содержанием в файле fileB.txt (""). Просмотрите свой график фиксации и обратите внимание, что он больше не является линейным. Перейдите в ветку feature1 и выполните **git rebase master**. Просмотрите график фиксации. Теперь он должен быть линейным.



**Перебазирование ветки и решения конфликта слияния :**

Выполняем перебазирование ветки, у нас выходит сообщение о конфликте. Исправьте конфликт в файле и закоммитите файл. Далее выполняем команду **git rebase --continue**.  


***

**Изменение предыдущего коммита**

Пример: Создали файл fileA.txt с текстом "mistake". Сделали **git add fileA.txt** **git commit -m "add fileA.txt with mistake". Далее очистили содержимое файла fileA.txt "". Чтобы изменить предыдущий коммит на надо : **git add fileA.txt** **git commit --amend -m  "add fileA.txt"**. Теперь предыдущий коммит изменен.


***

**Выполнение squash merge**

**git checkout -b feature2** создаем файл fileA.txt "feature 2 wip" **git add fileA.txt ||| git commit -m "add feature 2 wip"** Далее изменяем содержимое файла на "feature 2" **git add fileA.txt ||| git commit -m "add feature 2"**  Выполняем сквош слияние **git checkout master**   **git merge --squash feature2**   **git commit** Откроется редактор , в нем указываем сообщение фиксации "add feature 2" сохраняем файл. Squash merge выполнен. можно удалить feature2 ветку.