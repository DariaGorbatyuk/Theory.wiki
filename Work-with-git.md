# Работа с гитом
## Настройки гит
1. git config –global user.name “DariaGorbatyuk”
1. git config –global user.email “dasha.gorbayuk.97@mail.ru”
1. cat ~/.gitconfig
## Стандартные команды для гит
1. git init - инициализировать пустой репозиторий
1. git status 
1. git add filename
1. git commit -m "Commit"
1. git diff
1. git log
1. git show хэш - посмотреть коммит
1. git commit --amend -m "Новое сообщение"
1. git rm filename - удалить лишний файл из коммита
1. git rm --cached filename - удаляем из коммита, но не из папки.
### Откатить изменения
1. git checkout HEAD filename - откатить изменения файла
1. git git reset HEAD filename - откатить изменения из staging are
1. git reset commit_SHA(7цифр) - откатиться к коммиту и сбросить все верхние коммиты
1. git diff -staged - посмотреть закоммичиные изменения
### Команды для веток
1. git checkout хэш - файлы приняли состояние того коммита, но остальные коммиты не пропали.
1. git branch - посмотреть какие ветки есть и в какой я.
1. git branch newName
1. git checkout branchName
1. git merge nameBranch
1. git branch -d name_branch (-D если ветка не была смержина)
1. git checkout -b newName <хэш> - создали новую ветку и сразу перешли в нее.
1. git rebase branchName - это как merge для маленьких лок слияний(красиво переписывает ист коммитов)