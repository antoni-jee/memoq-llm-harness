# Отчет по первичному развертыванию memoQ LLM Harness в двух кластерах Kubernetes: Mac (ARM64) и VPS (AMD64)

## Цель и исходное состояние

Развернуть один релиз Harness через FluxCD на двух независимых кластерах Kubernetes: локально на Mac через `kubeadm` с `control-plane01` и `worker01`, а также на VPS через одноузловой K3s. Это демонстрация переносимости релиза и GitOps-конфигурации, не HA и не production.

- [x] Четыре контейнерных образа собраны; офлайн-CI прошел.
- [x] Ручной Docker smoke на Mac прошел с PostgreSQL 17 и `stub`. Это не проверка Kubernetes.
- [x] Релизные образы опубликованы в `neelytal/memoq-llm-harness` после push Git-тега.
- [x] Зафиксированы фактический тег, SHA, ссылка на release run и четыре digest индексов.
- [x] Подтверждены обе платформы для каждого индекса: `linux/arm64` и `linux/amd64`.

### Digest мультиплатформенных индексов релиза `v0.1.0`

Для каждого компонента в Docker Hub подтверждены два платформенных манифеста: `linux/amd64` и `linux/arm64`. В обоих кластерах используем одни и те же ссылки на индексы; контейнерный рантайм выбирает манифест под архитектуру узла.

Релиз `v0.1.0` · исходный коммит `95ea3e5fc8b4c39daaf1c0c4b025d61f1aecdb21`([ссылка на запуск](https://github.com/antoni-jee/memoq-llm-harness/actions/runs/47030381567)).

| Тег | Digest индекса OCI |
|---|---|
| `ui-v0.1.0` | `sha256:210263e7a8ca21bf9ac4a3ad3220f04507e9dbf906fe60ddebe77e45ca55943b` |
| `document-v0.1.0` | `sha256:f7d26a53b969cad61e33865d257adc71421617b5a7a293e709edd6d9908f3fa1` |
| `processing-v0.1.0` | `sha256:d32fc9cb61cf9c5bb5e458ec47ca74db3b6cc07f6c20237440a82b4897c3bf2b` |
| `workspace-v0.1.0` | `sha256:92c41d79e167425614a1fbce2fdd454f3b9e0c404b3ce428d29a8c49e8bd5d6a` |

#### Digest платформенных манифестов (для сверки)

| Тег | Digest amd64 | Digest arm64 | 
|---|---|---| 
| `ui-v0.1.0` | `sha256:d8c75b3e50fc8194ccae8613fb0d4726e2a815c7b2beb183f2062d5d3f75d9a5` | `sha256:bb68cc39de34c35e01077b01d7b286279d0e0a7551300d307dd2bec51c3fb9a7` | 
| `document-v0.1.0` | `sha256:b56dfeb29c597f79459bb4d61affdc2ef855d5562949a35dc92141ba2622d2fe` | `sha256:05eab74709ea816129d15466c952cc15b63ef4be2875f01a381009a2693254e4` | 
| `processing-v0.1.0` | `sha256:5463bd09ff2aaa10f99c07c306603106bde741e4f727e64ca47937a03126684e` | `sha256:8573dacb489bcc118824b5abc2355d2ab10b615ad01f869a9fe5a6b9075b3d26` | 
| `workspace-v0.1.0` | `sha256:eb2cdaea591a1ee1deb099895f097417cd31aa442b3c548fc6b066195b289362` | `sha256:71b793d0b78a0c781cebae3c775ba39485478d7f6ecd6790d63642425bc7d490` | 

## На Mac

- Рабочая станция – Macbook Pro M2 Max (ARM-архитектура).

- Подтягиваем четыре образа релиза v0.1.0 из Docker Hub в Docker Desktop на Mac. Это проверка, что образы в принципе скачиваются. При деплое образы будет скачивать `containerd` на узлах по `digest`-ссылкам вместо тега.
```zsh
for component in ui document processing workspace; do
  image="neelytal/memoq-llm-harness:${component}-v0.1.0"
  printf '\n=== %s ===\n' "$image"
  docker pull "$image" || break
done
```

### Подготовка узлов

#### Поднимаем ВМ

- Из рабочей папки проекта поднимаем сначала первые две ВМ из `Vagrantfile` командой `vagrant up control-plane01 --provider=parallels && vagrant up worker01 --provider=parallels`.

- Установку необходимых зависимостей и утилит на узлы, а также настройку networking организуем с помощью **Ansible**.

- После запуска обеих VM из корня проекта генерируем локальный SSH-конфиг для **Ansible**. Вручную его не пишем: `vagrant ssh-config` выводит параметры подключения к запущенной VM, а `--host` задает имя секции `Host`. Эти имена должны совпадать с SSH-именами, которые использует инвентарь **Ansible** ниже:
```zsh
{
  vagrant ssh-config --host control-plane01 control-plane01 &&
  vagrant ssh-config --host worker01 worker01
} > .vagrant/harness-ssh.conf
```

#### Provisioning через Ansible

- В папке `deploy/ansible/inventory/` создаем файл инвентаря для Ansible `mac-arm64.ini`. Прописываем роль в `deploy/ansible/roles/kubernetes_node/tasks/main.yml`, в которой отключаем swap и включаем IPv4 forwarding.

- Применяем плейбук `prepare-nodes.yml`:
```zsh
ansible-playbook \
  -i deploy/ansible/inventory/mac-arm64.ini \
  --ssh-common-args '-F .vagrant/harness-ssh.conf' \
  deploy/ansible/prepare-nodes.yml
```

- Проверяем установленную и доступную версии пакета `containerd`, запустив проверку `apt-cache` на нодах через Ansible:
```zsh
ansible mac_arm64 \
  -i deploy/ansible/inventory/mac-arm64.ini \
  --ssh-common-args '-F .vagrant/harness-ssh.conf' \
  -m ansible.builtin.command -a 'apt-cache policy containerd containerd.io'
```

- Добавляем в Ansible-роль `kubernetes_node` установку `containerd` через `apt`, создание `/etc/containerd` и настройку `SystemdCgroup = true`. Также создаем хэндлер `deploy/ansible/roles/kubernetes_node/handlers/main.yml` для перезапуска сервиса `containerd` при изменениях его конфигурации.

- Затем повторно применяем плейбук командой `ansible-playbook` выше. Проверяем, что требуемые компоненты `containerd` появились:
```zsh
ansible mac_arm64 \
  -i deploy/ansible/inventory/mac-arm64.ini \
  --ssh-common-args '-F .vagrant/harness-ssh.conf' \
  -b -m ansible.builtin.command -a 'ctr plugins ls'
```

- Для работы Kubernetes вывод для обеих ВМ должен содержать следующие строки:

| TYPE | ID | STATUS | Роль компонента |
|---|---|---|---|
| io.containerd.grpc.v1 | cri | ok | Предоставляет CRI API | 
| io.containerd.cri.v1 | runtime | ok | Отвечает за поды и контейнеры | 
|  io.containerd.cri.v1 | images | ok | Отвечает за образы | 

- Добавляем в плейбук установку утилиты `crictl` для проверки контейнерного рантайма `containerd`, затем применяем плейбук командой `ansible-playbook` выше.
- Затем на нодах мы можем проверить, что `containerd` отвечает через CRI (тот же интерфейс, через который к нему будет обращаться `kubelet`). Делается это командой `crictl info`, которую также можно выполнить через Ansible.
```zsh
ansible mac_arm64 \
  -i deploy/ansible/inventory/mac-arm64.ini \
  --ssh-common-args '-F .vagrant/harness-ssh.conf' \
  -b -m ansible.builtin.command -a '/usr/local/bin/crictl info'
```

- Результат на обеих VM: `RuntimeReady=true`, `NetworkReady=false` (CNI еще не настроен).

#### Установка Kubernetes

- На обеих VM проверены ядро `5.15.0-92-generic` и IPv4-маршруты. Для Kubernetes используем приватную сеть `192.168.50.0/24` через `eth1`: `192.168.50.10` — control plane, `192.168.50.11` — worker.

- Добавляем в роль `kubernetes_node` задания для подключения репозитория Kubernetes и прогоняем плейбук `prepare-nodes.yml` той же командой. Затем проверяем доступные версии `kubeadm`, `kubelet` и `kubectl`:
```zsh
ansible mac_arm64 \
  -i deploy/ansible/inventory/mac-arm64.ini \
  --ssh-common-args '-F .vagrant/harness-ssh.conf' \
  -m ansible.builtin.command \
  -a 'apt-cache policy kubeadm kubelet kubectl'
```

- Добавляем в роль задачу на установку пакетов Kubernetes через APT и прогоняем плейбук еще раз. Затем выполняем через `ansible.builtin.command` команду `dpkg-query -W kubeadm kubelet kubectl`, чтобы посмотреть установленные версии пакетов. Результат соответствует ожиданиям:
<img src="./deployment_case_study_images/01.png" alt="01" width="800" style="display: block; margin: 0 auto;"/>

#### Первичная конфигурация kubeadm – ручной прогон

- Зайдем в мастер-ноду `vagrant ssh control-plane01` и создадим первый манифест `nano ~/kubeadm-init.yaml` следующего содержания (пока с одной нодой):
```yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: "192.168.50.10"
  bindPort: 6443
nodeRegistration:
  name: control-plane01
  criSocket: unix:///run/containerd/containerd.sock
  kubeletExtraArgs:
    - name: node-ip
      value: "192.168.50.10"
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: v1.36.8
networking:
  podSubnet: "10.244.0.0/16"
  serviceSubnet: "10.96.0.0/12"
```

- Создаем кластер из манифеста инициализации `sudo kubeadm init --config "$HOME/kubeadm-init.yaml"`. Результат:
<img src="./deployment_case_study_images/02.png" alt="02" width="1200" style="display: block; margin: 0 auto;"/>

- Выполним предложенные в выводе команды, чтобы скопировать файл конфигурации в стандартный путь и обращаться к `kubectl` без флага `--kubeconfig`:
```zsh
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

- Далее проверим состояние кластера: статус нодов и подов, а также ответ на простой запрос на эндпоинт `/readyz`:
<img src="./deployment_case_study_images/03.png" alt="03" width="1200" style="display: block; margin: 0 auto;"/>

- Узел `control-plane01` пока в статусе `NotReady`, а поды `CoreDNS` – в статусе `Pending`. Перейдем к настройке сети кластера Kubernetes через CNI-плагин **Calico**. Подробная инструкция по установке есть на [сайте проекта](https://docs.tigera.io/calico/latest/getting-started/kubernetes/self-managed-onprem/onpremises). Для **Calico** последних версий рекомендуется предварительно задать CRD из манифеста `v3_projectcalico_org.yaml` и затем установить **Tigera Operator** (он помогает автоматизировать создание Kubernetes-ресурсов, необходимых для **Calico**). Для этого воспользуемся командами `kubectl create`:
```zsh
CALICO_MANIFESTS='https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests'

kubectl create -f "$CALICO_MANIFESTS/v3_projectcalico_org.yaml"
kubectl create -f "$CALICO_MANIFESTS/tigera-operator.yaml"
kubectl wait --for=condition=Established \
  crd/installations.operator.tigera.io --timeout=120s 
```

- В пользовательской папке создадим манифест `nano calico-installation.yaml` (для установки **Calico**) следующего содержания:
```yaml
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    bgp: Disabled
    nodeAddressAutodetectionV4:
      interface: "^eth1$"
    ipPools:
      - cidr: "10.244.0.0/16"
        encapsulation: VXLAN
        natOutgoing: Enabled
        nodeSelector: "all()"
```

- Здесь **Calico** выделяет для виртуальной локальной сети подов диапазон `10.244.0.0/16` (он же указан в конфигурации `kubeadm`). При этом для межузловой связи **Calico** выбирает IPv4-адрес каждой VM на интерфейсе `eth1` из приватной сети `192.168.50.0/24` (внутренняя сеть `vagrant`). Трафик между подами на разных узлах передаётся через VXLAN: исходный пакет упаковывается во внешний пакет с адресами VM, а IP-адреса подов внутри не меняются. Отдельно `natOutgoing: Enabled` подменяет исходный IP пода адресом узла, когда трафик направлен за пределы всех пулов **Calico**.

- Применяем его `kubectl apply -f calico-installation.yaml` и через пару минут проверяем статус подов и нод кластера. Узел `control-plane01` перешел в статус `Ready`
<img src="./deployment_case_study_images/04.png" alt="04" width="1200" style="display: block; margin: 0 auto;"/>

#### Присоединение worker01

- Следующий шаг – присоединить к кластеру `worker01` и убедиться, что он перешел в статус `Ready`. Сначала выпустим на `control-plane01` токен `kubeadm` с ограничением времени жизни командой `sudo kubeadm token create --ttl 30m --print-join-command` и скопируем весь вывод с командой `kubeadm join` в буфер обмена.

- Выйдем на хост `exit`, подключимся к `worker01` командой `vagrant ssh worker01` и выполним скопированную команду с `sudo`. `worker01` подключен к кластеру. Проверим на `control-plane01` командой `kubectl get nodes`:
<img src="./deployment_case_study_images/05.png" alt="05" width="500" style="display: block; margin: 0 auto;"/>

#### Автоматизация инициализации кластера и присоединения воркеров через Ansible

- После ручного прогона конфигурацию `kubeadm` и **Calico** было решено вынести в шаблоны Ansible в папке `deploy/ansible/templates/`. Приватные IP-адреса узлов из `Vagrantfile` указываем в `deploy/ansible/inventory/mac-arm64.ini`, а общие параметры кластера (версия Kubernetes, CIDR для подов и сервисов, версия Calico, интерфейс для autodetection) — в `deploy/ansible/inventory/group_vars/mac_arm64.yml` (новый файл с переменными группы `mac_arm64`). В конфигурации `kubeadm` и в пуле **Calico** используется один и тот же CIDR для подов. Также был написан отдельный плейбук `deploy/ansible/bootstrap-kubeadm.yml` для инициализации кластера `kubeadm`.

- Пересоздадим чистые ВМ, сгенерируем SSH-конфиг и запустим два плейбука:
```zsh
vagrant destroy -f
vagrant up control-plane01 --provider=parallels
vagrant up worker01 --provider=parallels
{
  vagrant ssh-config --host control-plane01 control-plane01 &&
  vagrant ssh-config --host worker01 worker01
} > .vagrant/harness-ssh.conf
for playbook in prepare-nodes bootstrap-kubeadm; do
  ansible-playbook \
    -i deploy/ansible/inventory/mac-arm64.ini \
    --ssh-common-args '-F .vagrant/harness-ssh.conf' \
    "deploy/ansible/${playbook}.yml" || break
done
```
- Результат плейбука `prepare-nodes.yml` – без ошибок:
<img src="./deployment_case_study_images/06.png" alt="06" width="1200" style="display: block; margin: 0 auto;"/>

- Результат плейбука `bootstrap-kubeadm.yml` – без ошибок:
<img src="./deployment_case_study_images/07.png" alt="07" width="1200" style="display: block; margin: 0 auto;"/>

- Выполним проверки на мастер-ноде `vagrant ssh control-plane01` нод, подов и `tigerastatus`:
<img src="./deployment_case_study_images/08.png" alt="08" width="1200" style="display: block; margin: 0 auto;"/>

- Также запустим временные поды `dns-test` (с командой `nslookup kubernetes.default.svc.cluster.local`, чтобы проверить, отвечает ли DNS кластера) и `api-test` (с командой `curl -sk https://kubernetes.default.svc/version`, чтобы проверить, отвечает ли API-сервер Kubernetes):
<img src="./deployment_case_study_images/09.png" alt="09" width="1200" style="display: block; margin: 0 auto;"/>

#### Настриваем локальный StorageClass и PVC, добавляем проверку кластера

- В `deploy/ansible/inventory/group_vars/mac_arm64.yml` добавляем переменные для хранилища:
```yml
local_path_provisioner_version: "v0.0.39"
local_path_make_default: true
```

- Добавляем третий плейбук `deploy/ansible/cluster-addons.yml`, создающий StorageClass `local-path` с помощью провиженера `local-path-provisioner` для динамического создания PVC под файловое хранилище и БД, а также указывающий его как StorageClass по умолчанию.

- Добавляем четвертый плейбук `deploy/ansible/verify-cluster.yml`, который проверяет наш кластер, хранилище и ролевую модель RBAC внутри тестового пространства имен, которое создается в начале проверки и удаляется после нее. Запускаем оба плейбука командой в терминале:
```zsh
for playbook in cluster-addons verify-cluster; do
  ansible-playbook \
    -i deploy/ansible/inventory/mac-arm64.ini \
    --ssh-common-args '-F .vagrant/harness-ssh.conf' \
    "deploy/ansible/${playbook}.yml" || break
done
```

- Прогон прошел успешно – тестовый PVC перешел в статус `Bound`, под записал и прочитал файл, сервисный аккаунт может читать поды, но не удалять их.

#### Повторный запуск (тест идемпотентности)

- Теперь попробуем повторно запустить первые два плейбука на уже настроенном кластере. 
```zsh
for playbook in prepare-nodes bootstrap-kubeadm; do
  ansible-playbook \
    -i deploy/ansible/inventory/mac-arm64.ini \
    --ssh-common-args '-F .vagrant/harness-ssh.conf' \
    "deploy/ansible/${playbook}.yml" || break
done
```

- Повторный прогон выявил несколько проблем. Во-первых, при повторном применении манифестов **Calico** возникал конфликт полей с оператором: **Tigera Operator** управляет частью полей CRD и admission-политик. Единая задача была заменена тремя: **Ansible** читает версию из аннотации `harness-calico-manifests-version` в пространстве имен `tigera-operator`, применяет манифесты только если аннотации нет либо версия в `group_vars/mac_arm64.yml` изменилась, и затем записывает версию. Во-вторых, объект Installation считался изменённым при каждом запуске: оператор дописывает в него значения по умолчанию. Теперь плейбук сначала выполняет `kubectl diff --server-side` и применяет объект только если код возврата равен `1`. В-третьих, при первом повторном прогоне `prepare-nodes.yml` задача загрузки ключа репозитория Kubernetes показала `changed`; после правки задачи повторный запуск дал `changed=0`. **Ansible** фиксирует версию в аннотации, не опрашивая кластер: после ручного обновления **Calico** в обход **Ansible** плейбук ничего не изменит.

- Повторный запуск этой пары плейбуков дал ожидаемый результат без ошибок и изменений: после замены `calico_version` на `v3.33.0` плейбук дал два изменения, повторный запуск — ноль; возврат на `v3.33.1` повторил этот результат.

- Повторный запуск `cluster-addons.yml` и `verify-cluster.yml` завершился без изменений и ошибок (как ожидалось).

#### Продолжение следует

## На VPS

- VPS арендован с ОС Ubuntu 22.04.5.

- Организуем безпарольный SSH-доступ по ключу: на рабочем компьютере создадим SSH-ключ `ssh-keygen -t ed25519 -f ~/.ssh/contabo_memoq_harness_vps`, добавим ключ на сервер в `~/.ssh/authorized_keys` командой `ssh-copy-id -i ~/.ssh/contabo_memoq_harness_vps root@<IP-адрес_сервера>` (попросит пароль сервера) и добавим ключ в локальный SSH-агент на рабочем компьютере `ssh-add ~/.ssh/contabo_memoq_harness_vps`. Проверим, что агент видит ключ, командой `ssh-add -L`.

- Добавим сервер в локальный SSH-конфиг `nano ~/.ssh/config`, чтобы ходить на сервер по заданному имени через `memoq-harness-vps`. В конец файла добавим такую запись:
```
Host memoq-harness-vps
  Hostname <IP-адрес_сервера>
  User root
  Port 22
  IdentityFile ~/.ssh/contabo_memoq_harness_vps
  IdentitiesOnly yes
```

- Доступ организован. Зайдем на сервер `ssh memoq-harness-vps` и проверим его конфигурацию и текущее состояние скриптом:
```bash
printf '\n--- OS / architecture ---\n'
uname -m
dpkg --print-architecture
lsb_release -ds

printf '\n--- Resources ---\n'
nproc
free -h
df -h /
swapon --show

printf '\n--- Runtime ---\n'
dpkg -l | grep -E 'containerd|docker|kube' || true
systemctl is-active docker containerd
ss -lntup

printf '\n--- Reboot required ---\n'
test ! -e /var/run/reboot-required || cat /var/run/reboot-required
```

- Вывод:
<img src="./deployment_case_study_images/10.png" alt="10" width="1200" style="display: block; margin: 0 auto;"/>

- В выводе указано, что серверу требуется перезагрузка, поэтому выполняем `reboot`.