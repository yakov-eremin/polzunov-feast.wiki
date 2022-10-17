Установка docker на систему windows10 
1) для начала нужно убедиться что наша система поддерживает wsl2, для этого переходим на сайт https://learn.microsoft.com/ru-ru/windows/wsl/install-manual
и в командной строке(от имени администратора) следуем по шагам,вводим следующие команды, а именно:
  1.1 dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
  1.2 Для обновления до WSL 2 требуется Windows 10...
          Для систем x64: версия 1903 или более поздняя со сборкой 18362 или более поздней версии.
          Для систем ARM64: версия 2004 или более поздняя со сборкой 19041 или более поздней версии.
  1.3 dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
  1.4 Перезагружаем компьютер
  1.5 Переходи по ссылке https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi и скачиваем пакет обновлений ядра Линукс для wsl2
      Затем просто запускаем его и нажимаем нажимает кнопку finish
  1.6 вводим в командную строку wsl --set-default-version 2
  1.7 Переходим на сайт https://hub.docker.com/ и устанавливаем docker desktop for windows
  1.8 Перезагружаем компьютер
  1.9 Докер установлен
  1.10 Чтобы проверить установлен ли docker и docker-compose правильно нужно в командной строке ввести соответственно docker --version
и docker-compose --version. Если все хорошо - будет вывод установленной версии
2) Создаем файл *.yml, в нем пишем:

services:
  db:
    image: postgres:версия_постргресса
    environment:
     POSTGRES_DB: "имя_базыданных"
     POSTGRES_USER: "имя_юзера"
     POSTGRES_PASSWORD: "пароль"
    ports:
      - "5432:5432"
    volumes: 
      - ./Любой_удобный/путь_к_папке_со_скриптами:/docker-entrypoint-initdb.d

В директории с файлом *.yml создаем директорию Любой_удобный/путь_к_папке_со_скриптами/docker-entrypoint-initdb.d
Открываем папку docker-entrypoint-initdb.d. и создаем там файл *.sql. Вписываем туда базу данных. 
В командной строке пишем: docker compose -f *.yml up db что запустит файл .yml и все содержащиеся в нем скрипты. 
 
Дальше пойдет процесс создания контейнера и бд.
В результате в docker desktop вы должны увидеть что в контейнерах у вас появился контейнер с бд внутри

