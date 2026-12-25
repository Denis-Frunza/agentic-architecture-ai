# Изоляция работы агента, Ansible и Terraform

Два агента уже могут запускать тесты на одном компьютере со своими базами
и портами. Чтобы агент мог экспериментировать с файлами без записи в
рабочее дерево, ему нужна отдельная копия исходников.

| Задача | Подход | Статус |
| --- | --- | --- |
| Свои PostgreSQL, Redis и API на каждый worktree | [Make и Compose](../README.md#тестовое-окружение-на-время-задачи) | Работает в проекте |
| Черновые правки без записи в worktree | [Копия в контейнере и передача diff](#правки-внутри-контейнера) | Пример для пробы |
| Одинаковые команды на ноутбуке и на тестовой машине | [Ansible](#ansible-как-сценарий-запуска) | Пример playbook |
| Отдельная ОС и Docker для каждой задачи | [Terraform и KVM](#terraform-и-отдельная-виртуальная-машина) | Вариант архитектуры |

Сегодня из корня каждого worktree достаточно запустить `make sync`, затем
`make env-test`. [Проект Compose](https://docs.docker.com/compose/how-tos/project-name/)
зависит от полного пути к дереву. `make env-status` показывает порты на
`127.0.0.1`, а `.env.test` остаётся в этом дереве. Повторный запуск сохраняет
данные. Перед удалением дерева выполните `make env-down`.
`make verify` каждый раз использует одноразовые сервисы.

Эти команды запускают в Docker **сервисы**. Если агент запущен на хосте,
его редактор и команды по-прежнему работают с файлами хоста. Варианты
ниже можно использовать независимо друг от друга.

## Правки внутри контейнера

Доверенный процесс на хосте выбирает файлы задачи и передаёт их копию
из конкретного коммита. Агент пишет в файловую систему контейнера.
Снаружи остаются клиент модели, ключи, каталог `.git`, личный `.env`,
SSH-агент и [сокет Docker](https://docs.docker.com/engine/security/).
Проверяйте состав входных файлов даже для отслеживаемых Git путей.
В режиме без сети клиент модели остаётся на хосте и передаёт команды
изолированному процессу. Такой запуск потребует интеграции с клиентом агента.

```text
Хост, feat/<task>                         Контейнер без доступа к worktree
    выбранные файлы из HEAD ────────────→ копия → правки → локальные тесты
    временный файл .patch  ←──────────── diff
    проверка → git apply → Changes → ревью → коммит → push → MR
```

[Монтирование с правом записи](https://docs.docker.com/engine/storage/bind-mounts/)
удобно для просмотра в реальном времени. Оно сразу меняет соответствующие
файлы хоста. Для изолированного черновика не монтируйте worktree на запись.

### Проба без изменения рабочей копии

Запустите в Bash из чистого worktree. Пример заменяет действия агента одной
правкой README. В контейнер через stdin попадает только версия файла из Git.
На хост через stdout возвращается патч. Загрузка образа может потребовать
сеть, сам контейнер работает [без неё](https://docs.docker.com/engine/network/drivers/none/).

```bash
set -o pipefail
demo_patch=$(mktemp)
git archive HEAD -- README.md |
  docker run --rm --init -i --network none --read-only --cap-drop ALL \
    --security-opt no-new-privileges --pids-limit 64 --cpus 1 --memory 256m \
    --user "$(id -u):$(id -g)" --tmpfs /task:rw,nosuid,nodev,size=16m,mode=1777 \
    -w /task ghcr.io/astral-sh/uv:0.12.3-python3.13-trixie sh -eu -c '
      tar -xf -
      cp README.md before
      printf "\nПример правки внутри контейнера.\n" >> README.md
      diff -u --label a/README.md --label b/README.md before README.md || test "$?" -eq 1
    ' > "$demo_patch"
printf 'Патч сохранён в %s\n' "$demo_patch"
git apply --stat "$demo_patch"
git apply --check "$demo_patch"
git status --short -- README.md
```

Ожидайте две добавленные строки в статистике и пустой вывод `git status`.
Патч можно открыть через `code "$demo_patch"`. Пример не запускает модель и
не переносит пробную строку в проект. Для настоящей задачи подготовьте
[образ с зависимостями](agent-sandbox.md), выделите место под исходники и
тесты. В режиме без сети запускайте модульные тесты. Полный `make verify`
выполняет доверенный процесс с Docker. Сохраните diff до удаления контейнера.
Включите новые файлы и удаления, исключите секреты, кэш и результаты сборки.

### Как вернуть результат

**Вариант для ревью в VS Code.** Сохраните исходный SHA и патч задачи.
Сначала можно посмотреть файл `.patch` вне репозитория. Проверьте пути,
изменения тестов, разрешения файлов, символьные ссылки и команды сборки.
[`git apply --check`](https://git-scm.com/docs/git-apply) проверяет применимость
патча. Его содержимое всё равно требует ревью.

Для **реального патча** задайте `task` (имя задачи без `feat/`), `base`
(полный SHA на момент передачи файлов агенту) и `patch` (путь к проверенному
патчу). Используйте чистый worktree задачи. В этом сценарии перенесите в него
черновики `grill-me.md` и `plan.md` после импорта, если их нет в патче.

```bash
test "$(git branch --show-current)" = "feat/$task" &&
  test "$(git rev-parse HEAD)" = "$base" &&
  test -z "$(git status --porcelain -uall)" &&
  git apply --check "$patch" &&
  git apply "$patch" &&
  git status --short -uall
```

Если ветка или исходный коммит отличаются либо в worktree есть свои правки,
импорт остановится. Сохраните их и проверьте патч в отдельном чистом дереве.
После применения существующие файлы видны в **Changes**,
новые остаются неотслеживаемыми. Индекс пуст. Проверьте diff и запустите
`make verify` на доверенном хосте. Коммит требует явного одобрения, отправка
в GitLab — отдельного разрешения. После слияния MR изменения попадут в
`main` в GitLab. В чистом основном каталоге обновите локальный `main`
командой `git pull --ff-only origin main`.

**Вариант с отправкой из контейнера.** Git отправляет только коммиты.
Можно сначала одобрить патч, затем передать его отдельному доверенному
процессу публикации. Ему нужны клон с `.worktrees/<task>`, ветка `feat/<task>`,
хуки проекта, доступ к Docker для `pre-push` и право записи в GitLab.
Перед отправкой сверяют коммит с одобренным патчем. Этот вариант позволяет
посмотреть результат в GitLab без локального `git apply` на ноутбуке.
Не выдавайте эти права автономному редактору. Для нашего процесса с ревью
до коммита проще первый вариант.

## Ansible как сценарий запуска

Для одинакового запуска на ноутбуке и тестовой машине один
[playbook](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_delegation.html#local-playbooks)
вызывает цель из [Makefile](../Makefile). Например, `env-test` уже запускает
[скрипт на Bash](../scripts/test_services.sh), который применяет миграции,
ждёт готовности API и запускает тесты. Повторять эти шаги в YAML не нужно.

Выполните `mkdir -p "$HOME/ab-lab"` и сохраните пример в
`$HOME/ab-lab/services.yml` вне репозитория. Работайте из
корня выбранного worktree. Команду выполняет доверенный оператор с доступом
к Docker. Перед запуском проверьте содержимое Makefile и скриптов.

```yaml
- name: Тестовое окружение задачи
  hosts: "{{ runner | default('localhost') }}"
  gather_facts: false
  vars:
    goal: env-status
    worktree: "{{ lookup('ansible.builtin.env', 'PWD') }}"
  tasks:
    - name: Проверить команду
      ansible.builtin.assert:
        that:
          - goal in ['sync', 'env-up', 'env-status', 'env-test', 'env-down', 'env-reset', 'verify']

    - name: Дождаться SSH на виртуальной машине
      ansible.builtin.wait_for_connection:
        timeout: 120
      when: inventory_hostname != 'localhost'

    - name: Выполнить команду проекта
      ansible.builtin.command:
        chdir: "{{ worktree }}"
        argv: [env, -u, VIRTUAL_ENV, make, "{{ goal }}"]
      register: result
      changed_when: goal != 'env-status'

    - name: Показать результат
      ansible.builtin.debug:
        var: result.stdout_lines
```

[Модуль command](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/command_module.html)
получает отдельные аргументы. `env -u VIRTUAL_ENV` убирает из дочернего процесса
путь к активной среде другого worktree. Каждый вызов `env-test` запускает тесты заново.
Для установки пакетов и создания каталогов предпочтительны модули Ansible,
которые [проверяют текущее состояние](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html#desired-state-and-idempotency).

```bash
play="$HOME/ab-lab/services.yml"
local_play=(uv tool run --python 3.13 --from ansible-core ansible-playbook -i localhost, -c local "$play")
"${local_play[@]}" --syntax-check
"${local_play[@]}" -e goal=sync
"${local_play[@]}" -e goal=env-test
"${local_play[@]}" -e goal=env-status
```

При падении тестов Ansible завершится с ошибкой. Сервисы останутся доступны
для отладки. После работы выполните `"${local_play[@]}" -e goal=env-down`.
Чтобы прогнать полный набор проверок на одноразовых сервисах, выберите `goal=verify`.

Если подготовка машин станет сложнее, шаги можно вынести в
[роли](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html).
Например, при разделении подготовки, проверки и удаления окружения каталог
мог бы выглядеть так. Роли из соседнего с `playbooks` каталога укажите
в `roles_path`.

```text
infra/
├── ansible/
│   ├── playbooks/   setup.yml, verify.yml, teardown.yml
│   └── roles/       validate_dependencies, prepare_environment, run_tests
└── terraform/
    └── local/       main.tf, variables.tf, outputs.tf
```

Если перенести шаги из Bash в Ansible, будущий playbook можно собрать
из следующих ролей. Это схема для обсуждения, сами роли пока не реализованы.

```text
validate_dependencies → prepare_environment → start_services
                      → run_migrations → healthcheck → run_tests
```

Для управления Compose из роли `start_services` подойдёт
[community.docker.docker_compose_v2](https://docs.ansible.com/projects/ansible/latest/collections/community/docker/docker_compose_v2_module.html).
Модуль требует отдельной коллекции. Сохраните уникальное `project_name` для
каждой задачи и один способ запуска и удаления сервисов.

## Terraform и отдельная виртуальная машина

Возьмём две задачи, `alpha` и `beta`. Terraform создаёт для каждой задачи свою
машину KVM и копию загрузочного диска. Ansible подключается по SSH и запускает
команды внутри гостевой ОС. У каждой машины свой Docker, поэтому две копии
API могут слушать одинаковый порт на разных машинах.

```text
Доверенный хост
├── Terraform → VM alpha → Ansible → Docker → PostgreSQL, Redis, API
└── Terraform → VM beta  → Ansible → Docker → PostgreSQL, Redis, API
```

[Terraform умеет создавать контейнеры напрямую](https://developer.hashicorp.com/terraform/tutorials/docker-get-started/docker-build).
Здесь ресурсами внутри ВМ управляет Compose. Если создать второе описание
тех же ресурсов в Terraform, обе системы будут пытаться управлять их жизненным циклом.

### Что подготовить

- Linux x86-64 с KVM, libvirt и доступом к `qemu:///system`. Нужны активные
  файловый пул `default` и сеть `default` с DHCP. Для примера предполагается
  один интерфейс с одним IPv4-адресом. Общая сеть допускает связь между ВМ.
  Для разделения трафика настройте [правила сети](https://libvirt.org/formatnetwork.html).
- Проверенный загрузочный образ qcow2 с DHCP, Python, SSH и пользователем
  `runner` с вашим публичным ключом. Настройте генерацию уникальных ключей
  SSH-сервера при первом запуске. Для обычного облачного образа потребуется
  отдельно настроить cloud-init.
- На гостевой машине нужны Docker Compose, Make, Bash, `flock`, `sha256sum`,
  uv и Python 3.13. Установите их в образ или отдельным playbook подготовки.
  В примере `runner` — доверенный оператор, у которого есть доступ к Docker внутри ВМ.

### Пример конфигурации KVM

Сохраните блок в `$HOME/ab-lab/main.tf`. Он использует
[провайдер libvirt 0.9.9](https://github.com/dmacvicar/terraform-provider-libvirt/releases/tag/v0.9.9).
Проверка `terraform validate` сверяет HCL со схемой провайдера. Загрузку образа,
DHCP и SSH проверяют отдельно на машине с KVM.
Значения 2 vCPU и 4 ГиБ памяти даны для примера. Определяйте число параллельных
задач с учётом объёма памяти, места на диске и нагрузки при сборке.

```hcl
terraform {
  backend "local" {}
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "0.9.9"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}

variable "task_id" { type = string }
variable "image_path" { type = string }

resource "libvirt_volume" "root" {
  name   = "ab-${var.task_id}.qcow2"
  pool   = "default"
  target = { format = { type = "qcow2" } }
  create = { content = { url = var.image_path } }
}

resource "libvirt_domain" "agent" {
  name        = "ab-${var.task_id}"
  type        = "kvm"
  vcpu        = 2
  memory      = 4096
  memory_unit = "MiB"
  running     = true
  os          = { type = "hvm", type_arch = "x86_64", boot_devices = [{ dev = "hd" }] }
  devices = {
    disks = [{
      driver = { name = "qemu", type = "qcow2" }
      source = { file = { file = libvirt_volume.root.path } }
      target = { dev = "vda", bus = "virtio" }
    }]
    interfaces = [{
      source      = { network = { network = "default" } }
      model       = { type = "virtio" }
      wait_for_ip = { source = "lease", timeout = 120 }
    }]
  }
}

data "libvirt_domain_interface_addresses" "agent" {
  domain = libvirt_domain.agent.uuid
  source = "lease"
}

output "vm_ip" {
  value = data.libvirt_domain_interface_addresses.agent.interfaces[0].addrs[0].addr
}
```

### Создание и удаление одной машины

Запускайте команды на доверенном хосте из корня worktree. Замените
`TF_VAR_image_path` на абсолютный путь к подготовленному образу. Отдельная папка
для каждого пути хранит конфигурацию, плагины и [локальное состояние](https://developer.hashicorp.com/terraform/language/backend/local).
Файл состояния связывает описание с созданной машиной. Храните его до удаления
ресурсов. Состояние и [сохранённые планы](https://developer.hashicorp.com/terraform/cli/commands/plan)
могут содержать секреты, поэтому держите их вне репозитория.

```bash
umask 077
export TF_VAR_task_id="$(pwd -P | sha256sum | cut -c1-20)"
export TF_VAR_image_path="/var/lib/libvirt/images/ab-base.qcow2"
lab="$HOME/ab-lab/$TF_VAR_task_id"
mkdir -p "$lab"
cp "$HOME/ab-lab/main.tf" "$lab/main.tf"
terraform -chdir="$lab" init
terraform -chdir="$lab" validate
terraform -chdir="$lab" plan
```

Проверьте имя машины, диск и план. Для новой задачи ожидаются только её ресурсы.
Команда `apply` запросит подтверждение перед созданием машины.

```bash
terraform -chdir="$lab" apply
ip="$(terraform -chdir="$lab" output -raw vm_ip)"
```

Сверьте ключ SSH-сервера через доверенный канал. Передайте проверенную копию
проекта в `/srv/task` гостевой машины без секретов, `.git` и локальной `.venv`.
Путь должен быть доступен пользователю `runner`. Наличие IP ещё не гарантирует
готовность SSH, поэтому playbook использует
[wait_for_connection](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/wait_for_connection_module.html).

```bash
remote_play=(uv tool run --python 3.13 --from ansible-core ansible-playbook
  -i "$ip," -u runner "$HOME/ab-lab/services.yml" -e "runner=$ip" -e worktree=/srv/task)
"${remote_play[@]}" -e goal=sync
"${remote_play[@]}" -e goal=env-test
"${remote_play[@]}" -e goal=env-status
```

Адреса `127.0.0.1` из вывода относятся к гостевой машине. Для ручной отладки
используйте SSH-туннель до порта API этой ВМ. Сохраните нужные правки и логи
до удаления диска. В той же оболочке проверьте, что `$lab` относится к вашей задаче.

```bash
"${remote_play[@]}" -e goal=env-down
terraform -chdir="$lab" plan -destroy
terraform -chdir="$lab" destroy
```

Подтверждайте удаление только для своей машины и диска. Если запуск прервался,
используйте тот же каталог и `terraform -chdir="$lab" state list`, чтобы проверить,
какие ресурсы успели появиться. Завершите очистку до удаления worktree.
