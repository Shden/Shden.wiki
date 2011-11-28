Зайти телнетом на роутер: 
```
c:/> telnet 192.168.1.1 
Login: admin
Password: admin
```
дальше в консоли (можно через copy/paste)

Создаём недостающий каталог 

``mkdir /tmp/local/sbin``

Запускаем редактор и используем "копипаст"

``vi``

Веделяем весь фрагмент (желательно заблаговременно перенести в блокнот)
В редакторе vi переходим в режим редактирования, нажав "i" и всталяем скрипт, начиная с верхнего левого угла

```
#!/bin/sh
PINGADRESS=192.168.0.33
sleep 60
while true; do 
if ping -c 1 $PINGADRESS > /dev/null 2>&1 ; then
sleep 60
else
reboot
fi
done
exit 0
```
(Актуальная версия лежит в https://github.com/Shden/Shden/blob/master/ping-reboot)

Жмём "Esc" и сохраняем в файл командой

``:w /tmp/local/sbin/ping-reboot``

Выходим из редактора

``:q``

Просматриваем результат

``cat /tmp/local/sbin/ping-reboot``

Что бы наш файл мог выполниться системой при загрузке, меняем ему атрибуты:

``chmod +x /tmp/local/sbin/ping-reboot``

Не забываем сохраняться

``flashfs save && flashfs commit``

``reboot``

***

Аналогично со вторым скриптом

vi
```
 #!/bin/sh
 /usr/local/sbin/ping-reboot &
```

``:w /tmp/local/sbin/post-boot``

``:q``

``cat /tmp/local/sbin/post-boot``

Делаем скрипт post-boot исполняемым

``chmod +x /tmp/local/sbin/post-boot``

сохраняем последние изменения

``flashfs save && flashfs commit && flashfs enable``

Всё готово! Перегружается и пробуем!

``reboot``
