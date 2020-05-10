# GitHub
## Как выложить код на git hub и задать SSH ключи
1. git remote add origin /ссылка/
1. git remote –v  -  список удаленных репозиториев
1. mkdir ~/.ssh 
1. cd ~/.ssh
1. ssh-keygen –t rsa –b 4096 –C "dasha.gorbatyuk.97@mail.ru"   - создать ключи
1. задать имя
1. задать пароль
1. добавить публичный ключ на гитхаб
1. vim ~/.ssh/config - заходим в файл конфигураций
1. Добавляем туда 
* Host github.com
* (Tab)IdentityFile ~/.ssh/nameKey
1. ssh –T git@github.com   - проверить добавления ключей    
1. git push –u origin  - отправили наш проект в удаленный репозиторий.
## Как настроить работу на двух компьютерах
1. На втором компьютере клонируем полностью репозиторий
* git clone "ссылка"
1. git remove -v  - показать список удаленных репозиториев
* _сделали какие-то изменения_
1. git push origin master//git push nameRemove nameBranch 

***
1. Хотим получить со второго компьютера изменения
* git pull origin master
1. А если есть новые ветки?
* git fetch origin (pull = fetch+merge)
* но скопированные ветки-удаленные надо их смержить с локальными
* git checkout –b comments origin/comments // git checkout –b nameLocalBranch origin/Куда должна указывать
* либо просто создать новую ветку и находясь в ней сделать merge
***
1. Теперь можно просто использовать 
* git push origin master
* git pull origin master
***
1. Не нравится длинная команда - свяжи ветки(находясь в ветке commens)
* git branch --set-upstream-to=origin/comments
1. Посмотреть связь локальных и удаленных
* git branch -vv
1. Теперь можно использовать
*  git push/ git pull
## Предложить свой код в чужой проект
1. Нажать форк
1. Склонировать свой проект
1. Делаешь push первый раз?(находясь в той ветке-share-icons)
* git push -u origin share-icons// push -u origin theSameBranch
1. Нажать pullrequest
1. Заполнить поля, отправить

***

1. Изменения в оригинале не синхронизируются. Хочешь получить изменения из оигинала?
1. git remote add alice "ссылка"
1. git checkout master
1. git pull alice master - добавить изменения в локальную ветку мастер
1. Поздравляю вы получили изменения

***

Пытаешься добавить изменения а тут конфликт??
1. находясь в своей конфликтующей ветке 
* git pull alice master
1. git status
1. исправляй конфликт как обычно
1. git add
1. git commit
1. git push