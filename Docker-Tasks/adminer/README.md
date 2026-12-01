# adminer

Вначале, я удалил все другие контейнеры и очистил 221мб:

![prune](./prune.png)

`docker search adminer`:

![search](./search.png)

Скачал контейнер:

![run](./run.png)

Я открыл контейнер через порт 8084:

![adminer](./adminer.png)

Статус образа:

![status](./status.png)

`docker inspect adminer`:

![inspect](./inspect.png)

Скачал второй образ и назвал его `my-adminer`:

![my-adminer](./my-adminer.png)

Вошел в контейнер:

![exec](./exec2.png)

Скачал и выполнил `fastfetch`:

![fastfetch](./fastfetch.png)