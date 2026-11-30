# Налаштування Ansible для Termiverma

[English — основна інструкція](ANSIBLE_SETUP.md) · Українська

Для Termiverma **0.6.7** на macOS і Linux. Оновлено **26 листопада 2026 року**.

Factory запускає локальний файл `ansible-playbook` на комп’ютері, де працює Termiverma.
Потрібні Pro-ліцензія з функцією **Factory** та доступ із цього комп’ютера до
дозволених лабораторних пристроїв.

[macOS](#macos) · [Linux](#linux) · [Перевірка](#verify) ·
[Налаштування Factory](#termiverma) · [Перший плейбук](#playbook) ·
[SSH до Linux-серверів](#builtin-ssh) · [Типові помилки](#troubleshooting)

<a id="compatibility"></a>
## Вибір середовища

| Компонент | Вимога Termiverma 0.6.7 |
| --- | --- |
| Python на комп’ютері з Termiverma | 3.11–3.13 |
| Ядро Ansible | `ansible-core` 2.18.x або 2.19.x |
| Мережеві пристрої | `ansible.netcommon.network_cli` з `ansible-pylibssh` 1.4.x |
| Cisco IOS | Колекції `ansible.netcommon` і `cisco.ios`, мережева ОС `cisco.ios.ios` |
| Linux-сервери | `ansible.builtin.ssh`. Для збереженого пароля зі сховища потрібне ядро 2.19.x |

Якщо сумісне середовище вже є, перевірте його та вкажіть абсолютний шлях до
виконуваного файла в налаштуваннях. Рецепт для Cisco IOS створює окреме віртуальне
середовище з `ansible==11.5.0` і `ansible-pylibssh==1.4.0`. Пакет спільноти
містить колекції Cisco та встановлює ядро з гілки **2.18.x**.
Версії пакета Ansible і його ядра відрізняються.

Це діапазони сумісності Termiverma. За графіком Ansible підтримку ядра 2.18
завершено, а кінець підтримки 2.19 припадає на листопад 2026 року. Використовуйте
це середовище для Factory і перевіряйте статус підтримки перед використанням
для інших завдань. [Матриця підтримки Ansible](https://docs.ansible.com/projects/ansible/latest/reference_appendices/release_and_maintenance.html#ansible-core-support-matrix).

<a id="macos"></a>
## Установлення на macOS

Після встановлення [Homebrew](https://brew.sh/) виконайте:

```bash
brew install python@3.13 libssh
xcode-select -p
```

Якщо `xcode-select -p` повідомляє, що Command Line Tools відсутні, виконайте
`xcode-select --install` і завершіть системне встановлення. Для Apple Silicon
немає готового ARM64 wheel pylibssh 1.4.0, тому pip збирає модуль за допомогою
C-компілятора й заголовків **libssh**. [Файли pylibssh 1.4.0](https://pypi.org/project/ansible-pylibssh/1.4.0/#files).

У тому самому терміналі виконайте:

```bash
TV_ANSIBLE_ENV="$HOME/.local/share/termiverma/ansible-factory"
TV_ANSIBLE_PYTHON="$(brew --prefix python@3.13)/bin/python3.13"
TV_LIBSSH_PREFIX="$(brew --prefix libssh)"

"$TV_ANSIBLE_PYTHON" -m venv "$TV_ANSIBLE_ENV"
ls "$TV_LIBSSH_PREFIX/include/libssh/libssh.h"

CFLAGS="-I${TV_LIBSSH_PREFIX}/include ${CFLAGS:-}" \
LDFLAGS="-L${TV_LIBSSH_PREFIX}/lib ${LDFLAGS:-}" \
"$TV_ANSIBLE_ENV/bin/python" -m pip install \
  "ansible==11.5.0" "ansible-pylibssh==1.4.0"
```

Команда `ls` має показати файл заголовка. Прапорці компілятора задають шлях
до libssh з Homebrew. Якщо в цьому каталозі вже є середовище, яке потрібно
зберегти окремо, виберіть інший каталог.

<a id="linux"></a>
## Установлення на Linux

Виберіть команди для свого дистрибутива.

**Ubuntu 24.04:**

```bash
sudo apt update
sudo apt install python3.12 python3.12-venv python3.12-dev build-essential libssh-dev
TV_ANSIBLE_PYTHON="$(command -v python3.12)"
```

**Debian 13:**

```bash
sudo apt update
sudo apt install python3 python3-venv python3-dev build-essential libssh-dev
TV_ANSIBLE_PYTHON="$(command -v python3)"
```

На Ubuntu 22.04 скористайтеся окремо встановленим Python 3.11–3.13 із відповідними
venv і заголовками. Задайте його абсолютний шлях у `TV_ANSIBLE_PYTHON`.
Системний Python залиште на місці. Для інших дистрибутивів виберіть відповідні
пакети Python, компілятора й заголовків libssh.

Далі виконайте:

```bash
"$TV_ANSIBLE_PYTHON" -c 'import sys; assert (3, 11) <= sys.version_info[:2] <= (3, 13), sys.version; print(sys.version)'
TV_ANSIBLE_ENV="$HOME/.local/share/termiverma/ansible-factory"
"$TV_ANSIBLE_PYTHON" -m venv "$TV_ANSIBLE_ENV"
"$TV_ANSIBLE_ENV/bin/python" -m pip install \
  "ansible==11.5.0" "ansible-pylibssh==1.4.0"
```

<a id="verify"></a>
## Перевірка встановлення

Скористайтеся файлами з того самого середовища, яке виберете в Termiverma:

```bash
TV_ANSIBLE_ENV="$HOME/.local/share/termiverma/ansible-factory"
"$TV_ANSIBLE_ENV/bin/ansible-playbook" --version
"$TV_ANSIBLE_ENV/bin/python" -c 'from importlib.metadata import version; from pylibsshext import session; print(version("ansible-pylibssh")); print("libssh import OK")'
"$TV_ANSIBLE_ENV/bin/ansible-galaxy" collection list ansible.netcommon
"$TV_ANSIBLE_ENV/bin/ansible-galaxy" collection list cisco.ios
"$TV_ANSIBLE_ENV/bin/python" -m pip check
printf '%s\n' "$TV_ANSIBLE_ENV/bin/ansible-playbook"
```

Для рецепта Cisco очікується ядро **2.18.x**, pylibssh **1.4.0**, успішний імпорт
libssh, обидві колекції та успішний `pip check`. Остання команда виведе абсолютний
шлях для налаштувань. Для наявного середовища знайдіть його командою
`command -v ansible-playbook` і використовуйте Python, указаний у виводі версії.

Factory задає власну конфігурацію Ansible й очищає успадковані змінні `ANSIBLE_*`.
Колекції мають бути доступні за звичайними шляхами пошуку вибраного Ansible.
`collection list` може показувати кілька копій у каталогах користувача.
[Установлення колекцій](https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_installing.html).

<a id="termiverma"></a>
## Налаштування Factory

1. Відкрийте **Налаштування → Factory**. Уставте абсолютний шлях у поле **Шлях до
   ansible-playbook** або скористайтеся вибором виконуваного файла. Приклад
   розгорнутого шляху — `/home/demo/.local/share/termiverma/ansible-factory/bin/ansible-playbook`.
2. Натисніть **Перевірити Ansible**. Збережений шлях має пріоритет над
   автоматичним пошуком. Результат **Доступно** означає, що файл виводить
   версію. Колекції, libssh і підключення перевіряються окремо.
3. У розділі **Відповідність платформ** додайте рядок із наведеними нижче
   значеннями. Назва платформи має точно збігатися зі значенням у пристрої.
   Натисніть **Зберегти налаштування виконання**.
4. Призначте пристрою обліковий запис у списку хостів і розблокуйте Vault,
   якщо потрібен збережений пароль. Спочатку підключіться у звичайній вкладці
   SSH та звірте ключ пристрою з довіреним відбитком. Factory використовує
   сховище довіри до SSH-ключів Termiverma.

| Налаштування | Приклад Cisco IOS |
| --- | --- |
| Платформа інвентарю | `cisco_ios` |
| Плагін підключення | `ansible.netcommon.network_cli` |
| Мережева ОС Ansible | `cisco.ios.ios` |
| Групи інвентарю | Залиште порожнім для цього прикладу |

![Налаштування пристрою Termiverma 0.6.7 із платформою cisco_ios та вигаданим логіном](assets/screenshots/02-device-platform-uk.jpg)

У розділі **Пристрої** відкрийте відомості про пристрій і знайдіть **Платформа**.
Укажіть це значення в полі **Платформа інвентарю** в Factory.

Factory додає `termiverma.factory.network_cli` під час запуску. У налаштуваннях
укажіть офіційну назву плагіна. Network CLI підтримує збережений пароль або
один доступний незашифрований файл приватного ключа. SSH-ідентичності з Vault,
Network CLI лише через агент, інтерактивні парольні фрази та MFA,
`enable`/`become` і Ansible через бастіон виходять за межі підтримуваних
режимів поточного виконавця Ansible.

<a id="playbook"></a>
## Перший плейбук

Збережіть як `ios-readonly.yml`:

```yaml
---
- name: Check Cisco IOS version
  hosts: termiverma_selected
  gather_facts: false
  tasks:
    - name: Read the device version
      cisco.ios.ios_command:
        commands:
          - show version
```

Щоб перевірити синтаксис без підключення, виконайте в каталозі плейбука:

```bash
TV_ANSIBLE_ENV="$HOME/.local/share/termiverma/ansible-factory"
TV_SYNTAX_INVENTORY="$(mktemp)"
printf '[termiverma_selected]\nsyntax_only ansible_connection=local\n' > "$TV_SYNTAX_INVENTORY"
"$TV_ANSIBLE_ENV/bin/ansible-playbook" --syntax-check \
  --inventory "$TV_SYNTAX_INVENTORY" ios-readonly.yml
```

Тимчасовий інвентар містить один умовний хост для перевірки синтаксису.
Для запуску Factory створить групу `termiverma_selected` з вибраних пристроїв.

У **Factory → Ansible** додайте локальний плейбук, виберіть один дозволений
лабораторний пристрій і натисніть **Виконати**. Перевірте плейбук і цілі,
потім натисніть **Додати до черги**. Адреси, імена користувачів, облікові дані й
відповідність платформ надходять з інвентарю. Зберігайте їх поза плейбуком.
Локальні плейбуки виконуються з правами вашого облікового запису ОС і можуть
запускати делеговані чи локальні завдання. Перевіряйте код і список цілей.

<a id="builtin-ssh"></a>
## SSH до Linux-серверів

У відповідності платформи виберіть `ansible.builtin.ssh`. Поле мережевої ОС
залиште порожнім. Використовуйте дозволений файл ключа або агент у сумісному
середовищі. Для збереженого пароля Vault створіть окреме середовище core 2.19:

```bash
TV_SSH_ENV="$HOME/.local/share/termiverma/ansible-ssh"
"$TV_ANSIBLE_PYTHON" -m venv "$TV_SSH_ENV"
"$TV_SSH_ENV/bin/python" -m pip install 'ansible-core>=2.19,<2.20'
"$TV_SSH_ENV/bin/ansible-playbook" --version
printf '%s\n' "$TV_SSH_ENV/bin/ansible-playbook"
```

Спочатку задайте `TV_ANSIBLE_PYTHON` як у розділі для своєї ОС. Виберіть
надрукований виконуваний файл у налаштуваннях Factory. Це середовище містить
вбудовані модулі. Установіть додаткові колекції, потрібні плейбуку.
[Документація плагіна SSH](https://docs.ansible.com/projects/ansible-core/2.19/collections/ansible/builtin/ssh_connection.html).

<a id="troubleshooting"></a>
## Типові помилки

| Ознака | Що перевірити |
| --- | --- |
| `libssh/libssh.h file not found` | Заголовки libssh. На macOS використайте шлях Homebrew і прапорці компілятора вище. |
| Непідтримувана версія core або pylibssh | Перевірте збережений виконуваний файл і його Python. Factory приймає ядро 2.18/2.19, адаптер Network CLI потребує pylibssh 1.4.x. |
| Відсутня колекція або невідомий модуль | Виконайте `ansible-galaxy collection list` у вибраному середовищі й перевірте дублікати версій. |
| Немає підтримуваних цілей | Перевірте точну відповідність платформи, прямий SSH, обліковий запис і перевірений ключ хоста. |
| `hosts` is required | Додайте `hosts: termiverma_selected` до кожного play для вибраних пристроїв. |
| Відсутній вивід або підсумкова статистика | Виберіть показ усіх пристроїв та всіх станів, щоб побачити вивід контролера й першу помилку. |
| Невідомий або змінений SSH-ключ | Звірте очікуваний відбиток через довірений канал і перевірте ключ у звичайній вкладці SSH. |

Якщо Ansible працює в системному терміналі Linux, а у вкладці **Local**
Termiverma виникає `No module named 'encodings'`, порівняйте звичайну перевірку
версії з цією діагностикою:

```bash
env -u LD_LIBRARY_PATH -u LD_PRELOAD -u PYTHONHOME -u PYTHONPATH \
  "$HOME/.local/share/termiverma/ansible-factory/bin/ansible-playbook" --version
```

Якщо налаштований інший шлях, підставте свій виконуваний файл. Команда впливає
лише на процес діагностики. Збірки Linux AppImage від 0.6.5 застосовують
таку ізоляцію до дочірніх процесів Ansible у Factory.
