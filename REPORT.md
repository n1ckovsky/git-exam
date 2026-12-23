# Отчёт по экзаменационной практике Git и GitHub

- ФИО: [Ночукпа Намзырай Аясович]
- Группа: [ПИ-265]
- Билет №: [5]
- Репозиторий: [https://github.com/n1ckovsky/git-exam.git]

## Как я выполнил задание

Я создал репозиторий и клонировал его [проверив локальную копию через VS Code — убедился, что файлы `README.md` и `config.txt` присутствуют.].

В ветке `feature/logging` я [я изменил `config.txt`, установив `port=8080` и `logging=on`.].
В ветке `feature/port` я [я установил `port=9000` и добавил в `README.md` строку «Сервис запускается на порту 9000».].
Я сначала объединил [`feature/logging`], затем [`feature/port`].

## Разрешение конфликта

Конфликт возник в файле [config.txt], потому что [обе ветки меняли одни и те же строки: `feature/logging` установила `logging=on`, а `feature/port` — `port=9000`].
Я сохранил [`port=9000` из ветки `feature/port` и `logging=on` из ветки `feature/logging`, так как это соответствует финальным требованиям задания].

![Конфликт в config.txt](images/conflict.png)

На скриншоте видно [ в одной ветке `port=9000`, `logging=off`, в другой — `port=8080`, `logging=on`].

## Проверка результата

В ветке `main` я проверил [`config.txt`: `port=9000`, `logging=on`, `README.md`]. Задача закрылась после [слияния второго pull request, так как в описании было указано `Closes #3`].

![Итоговый файл в main](images/final-config.png)

На скриншоте видно [```text
port=9000
logging=on].

![Закрытое Issue](images/issue-closed.png)

На скриншоте видно [Issue №1 с меткой Closed и сообщением «Closes #1».].

## Ссылки

- Pull request по логированию: [https://github.com/n1ckovsky/git-exam/pull/2]
- Pull request по порту: [https://github.com/n1ckovsky/git-exam/pull/4]
- Issue: [https://github.com/n1ckovsky/git-exam/issues/1]