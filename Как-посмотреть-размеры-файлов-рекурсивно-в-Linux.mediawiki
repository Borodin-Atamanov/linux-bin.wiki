Утилита du показывает размер директорий, фактически занимаемых на устройстве, если надо считать только реальный размер данных в файлах, то лучше использовать find.

== find ==
Посчитать точные размеры всех файлов рекурсивно, записать в csv файл. Формат записи такой: "Относительный путь и Имя файла <табуляция> размер файла в байтах <символ перевода на новую строку>":
*find . -type f -printf "%p\t%s\n" | tee 555-`basename \`pwd\``-files-`date "+%F-%H-%M-%S"`.csv

Тоже, только ещё и отсортировать по именам файлов (и сохранить неотсортированную версию в /tmp/filesize-before-sort.txt) - это очень полезно при сравнении backup в Яндекс-диск с локальной версией данных
*find . -type f -printf "%p\t%s\n" | tee /tmp/filesize-before-sort.txt | sort > 555-`basename \`pwd\``-files-`date "+%F-%H-%M-%S"`.csv

Тоже, только ещё выводит в консоль (через stderr, он же /dev/fd/2) и сохраняет во временный файл, имеющий текущую папку и дату в названии
*find . -type f -printf "%p\t%s\n" |  tee /dev/fd/2 | tee /tmp/filesize-before-sort-`basename \`pwd\``-files-`date "+%F-%H-%M-%S"`.txt | sort > 555-`basename \`pwd\``-files-`date "+%F-%H-%M-%S"`.csv

Тоже для запуска из корневой директории под root'ом
*sudo su
*find / -mount -type f -printf "%p\t%s\n" |  tee /dev/fd/2 | tee /tmp/filesize-before-sort-root-files-`date "+%F-%H-%M-%S"`.txt | sort > 555-root-files-`date "+%F-%H-%M-%S"`.csv
Выполнять в папке, где нужен файл со списков root-файлов. The local psuedo-fstype is available in the version of find that comes with OS X, but is not in GNU find (fstypes recognized by GNU find). If you're using GNU find (as is used on most linux systems), you'll instead want to use -mount: find / -mount -name .vimrc

== В каждой непустой директории создать файл index_of_file_sizes.csv, записать в него имя и размер каждого файла ==
*<nowiki>time find . -maxdepth 1111 -type d  -not -empty -print0 | tee /dev/fd/2 | sort -z | xargs -0n 1 bash -c 'cd "$0"; echo -n "."; find . -maxdepth 1 -type f ! -name ".index_of_file_sizes.csv" -printf "%f\t%s\n\0" | sort -z > .index_of_file_sizes.csv; ';</nowiki>
Если заменить /dev/null на /dev/fd/2, то будет показывать все имена найденных директорий

Удалить только пустые файлы такого типа
*time find . -name ".index_of_file_sizes.csv" -empty -type f -exec rm -v '{}' \;

Удалить все такие созданные файлы 
*<nowiki>time find . -name ".index_of_file_sizes.csv" -type f -exec rm -v '{}' \;</nowiki>

== ls ==
Сохранить имена файлов рекурсивно
*ls --escape --color=never --recursive --recursive -S -1 | tee index.files

== du ==
Записать размеры директорий рекурсивно в файл, названный по имени текущей папки и текущей дате. Выдаёт размеры файлов с точностью до размера, занимаемого на диске (размер данных в файлах меньше)! 
 du --total --apparent-size --block-size=1 --dereference >../000-`basename \`pwd\``-dirs-`date "+%F-%H-%M-%S"`.du

Тоже для файлов (показываются не только размеры папок, но и каждого файла):
 du --all --total --apparent-size --block-size=1 --dereference >../000-`basename \`pwd\``-files-`date "+%F-%H-%M-%S"`.du

Сразу обе команды одной строкой:
*du --all --total --apparent-size --block-size=1 --dereference >../000-`basename \`pwd\``-files-`date "+%F-%H-%M-%S"`.du; du --total --apparent-size --block-size=1 --dereference >../000-`basename \`pwd\``-dirs-`date "+%F-%H-%M-%S"`.du
или
*du --all --total --apparent-size --block-size=1 --dereference | tee ../000-`basename \`pwd\``-files-`date "+%F-%H-%M-%S"`.du; du --total --apparent-size --block-size=1 --dereference | tee ../000-`basename \`pwd\``-dirs-`date "+%F-%H-%M-%S"`.du;

Меняем местами имя папки и размер, сортируем по именам директорий (имя директории вначале, потом - размер), не выводим общий итог
 du --apparent-size --block-size=1 --dereference | (awk -F'\t' ' { t = $1; $1 = $2; $2 = t; print; } ' OFS=$'\t') | sort > 777-`basename \`pwd\``-dirs-`date "+%F-%H-%M-%S"`.csv

То же только и для файлов тоже
 du --all --apparent-size --block-size=1 --dereference | (awk -F'\t' ' { t = $1; $1 = $2; $2 = t; print; } ' OFS=$'\t') | sort > 777-`basename \`pwd\``-files-`date "+%F-%H-%M-%S"`.csv

Вместе одной командой:
 du --apparent-size --block-size=1 --dereference | (awk -F'\t' ' { t = $1; $1 = $2; $2 = t; print; } ' OFS=$'\t') | sort > 777-`basename \`pwd\``-dirs-`date "+%F-%H-%M-%S"`.csv; du --all --apparent-size --block-size=1 --dereference | (awk -F'\t' ' { t = $1; $1 = $2; $2 = t; print; } ' OFS=$'\t') | sort > 777-`basename \`pwd\``-files-`date "+%F-%H-%M-%S"`.csv

Тоже, только записывает файл с размерами файлов и папок на уровень выше (для случая, если файловая система в режиме только-для-чтения), дополнительно записывает в процессе файлы с промежуточными результатами (до сортировки), которые удобно прочитать командой tail -f
 du --apparent-size --block-size=1 --dereference | (awk -F'\t' ' { t = $1; $1 = $2; $2 = t; print; } ' OFS=$'\t') | tee ../original-dirs.txt | sort > ../777-`basename \`pwd\``-dirs-`date "+%F-%H-%M-%S"`.csv; du --all --apparent-size --block-size=1 --dereference | (awk -F'\t' ' { t = $1; $1 = $2; $2 = t; print; } ' OFS=$'\t') | tee ../original-files.txt | sort > ../777-`basename \`pwd\``-files-`date "+%F-%H-%M-%S"`.csv

Чтобы узнать, что изменилось в файлах, созданных такой командой надо
 kompare файл1 файл2
или
 diff файл1 файл2

А если надо освободить свободное место надо использовать ncdu

== См. также ==
[[Скрипт рекурсивного сканирования размеров директорий]]

[[Категория:Как]]
[[Категория:Linux]]
[[Категория:du]]
[[Категория:bash]]
[[Категория:awk]]
[[Категория:sort]]
[[Категория:Консоль]]
[[Категория:Файлы]]
[[Категория:kompare]]
[[Категория:diff]]
[[Категория:Размер]]
[[Категория:Папки]]
[[Категория:Рекурсия]]
