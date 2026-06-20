# generic-repo-template

## Как начать работу

1. Установить утилиту **Copier**:
```shell
uv tool install copier
```
2. Запустить **Copier**, указав адрес шаблона и целевой каталог:
```shell
copier copy <generic-repo-template> <target-dir>
```

## Как обновить шаблон, если изменился его родительский шаблон
1. Обнаружить изменения в родителе
```shell
copier update --pretend
```
2. Применить изменения
```bash
copier update
```

**Copier** использует файл `.copier-answers.yml` для отслеживания версии шаблона 
и выполняет специальную процедуру синхронизации.