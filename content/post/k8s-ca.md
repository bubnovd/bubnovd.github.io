---
title: "Аутентификация в Kubernetes в деталях. Часть 3: Ротация CA"
date: "2026-12-15T04:02:52Z"
author: bubnovd
authorTwitter: bubnovdnet
image: "/img/k8s-ca/logo.jpg"
description: "Замена скомпрометированного kubeconfig"
tags:
- k8s
- authentication
- ca
- certificate
keywords:
- k8s
- kubernetes
- authentication
- certificate
- ca
- rotation
showFullContent: false
readingTime: true
hideComments: false
---

_Обложка: ZeroNights 12.11.2019_

Утек админский кубконфиг. Что делать?
TL;DR: уволиться, создать новый кластер, сменить CA и все сертификаты в кластере

В [первой части](/post/k8s-auth) мы рассмотрели разные способы аутентификации в kube apiserver: JWT и сертификаты
Во [второй части](/post/k8s-impersonate) увидели гибкость системы RBAC
В этой части будем бороться с утекшим конфигом

> В ПОСТЕ ОПИСАНЫ НЕ ВСЕ НЕОБХОДИМЫЕ ШАГИ ПО СМЕНЕ СА, А ЛИШЬ НЕКОТОРЫЕ ВАЖНЫЕ ДЕТАЛИ, КОТОРЫХ НЕТ В ДОКУМЕНТАЦИИ!!! Этот пост писался в 2024, когда LLM ещё не были настолько умны и все шишки были набиты самостоятельно. Я нашел пост в черновиках и публикую в конце 2026, чтобы остались какие-то записки хотя бы для себя. Будет счастьем, если читатель найдет тут какие-то детали, которые ему помогут. Ansbile playbook нигде не публиковался, потому что написан в авральном режиме без соблюдения best practices и требует ручных действий. В конце 2026 любая LLM напишет вам то, что требуется именно для вашей ситуации. А если нет - приходите в личку или оставьте коммент под этим постом - я помогу. 

Утекший конфиг - ситуация нечастая, но и, будем честны, нередкая:
- Ноутбук админа могут украсть, а диск незашифрован
- Из-за мисконфига CI/CD конфиг или токен может утечь в логи, а оттуда к злоумышленнику
- Файл может быть закоммичен в гит репозиторий

Да, да - все мы такие умные и никто таких очевидных багов не допустит. Креды утекают только у тех, кто не читает [bubnovd.net](bubnovd.net) - для них и этот пост =)

Итак, у вас утек конфиг. Девелоперский, админский - неважно. [В Kubernetes нет CRL](https://github.com/kubernetes/kubernetes/issues/18982), значит этот конфиг будет действителен вплоть до окончания срока действия сертификата. В этот момент приходят мысли как надо было реализовать доступ к кластеру, наладить ACL и разграничить доступы. Но, это уже случилось и нужно фиксить проблему сейчас.

Поскольку сертификат (конфиг) утек, то надо полагать, что секьюрити процессов в компании нет и бессысленно рассуждать тут как найти злоумышленника через аудит логи или особенности поведения. С этого момента кластер по умолчанию стоит считать скомпрометированным. А раз так, то единственным правильным решением будет поднять новый кластер. Всё! Остальные решения неправильные.

_Спасибо что прочитали, увидимся в следующей части._




## Что делать?
Конечно, я бы не стал писать целую статью про утечку конфига и как с этим жить, если б мы жили в идеальном мире. В мире IaC и GitOps всё ещё живут примитивные снежинки. Живут и прекрасно эволюционируют и умирать не собираются. И для такой снежинки проще принять факт ~~копрометания~~ компрометации и научиться жить с этими рисками в мире полном депрессии, страха постоянного наблюдения и утешких секретов. В таком мире один из возможных этапов эволюции (или деградации) - смена CA.

Раз сертифкат утек, а отозвать его нельзя, то нужно выпустить новый СA. Раз выпущен новый СА - нужно заново выпустить все сертификаты. Для этого нужно понять какие это "все", в каком порядке их выпускать и в каком порядке применять, чтобы минимизировать время простоя.

Все знают, что "kubernetes - это всего пять бинарей". Все они общаются между собой и аутентифицируются такими же сертификатами, как и пользователи, о которых мы подробно говорили в [первой части](/post/k8s-auth)

![The components of a Kubernetes cluster](https://raw.githubusercontent.com/kubernetes/website/13dd6a817432249795b84e6f68bd8c4a7151c01d/static/images/docs/components-of-kubernetes.svg)

Все компоненты кластера общаются с `kube-apiserver`:
- etcd
- controller manager
- kubelet
- scheduler

Логика здесь простая:
1. Генерируем новый CA
2. Генерируем сертификаты для каждого экземпляра `kubelet`, `scheduler`, `controller-manager`, `apiserver`
    2.1. Генерируем сертификаты для каждого экземпляра `etcd`, `kube-proxy`
3. Заставляем кластер доверять обоим СА - старому и новому
4. По очереди меняем сертификаты во всех компонентах и перезапускаем их. Так как класстер доверяет обоим СА - старые и новые версии компонентов буду работать вместе
5. Удаляем старый СА
6. ...
7. PROFIT!!!


![schema.png](/img/k8s-ca/schema.png)

Логика простая, а реализация сложная. Сложности добавляет то, что ванильных кластеров практически не существует - всегда есть какой-то CNI, мониторинг, Admission Controllers и они тоже должны быть настроены определенным образом и в определенное время. Единой инструкции тут нет и для каждого кластера стоит вырабатывать свой процесс. В этом посте в качестве подопытного будет Kubernetes v1.23.7 с Calico, задеплоеный kubeadm'ом.

В официальной доке хорошо написано:
- [о сертификатах](https://kubernetes.io/docs/setup/best-practices/certificates/)
- [работе с сертификатами kubeadm'ом](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/)
- [смене СА](https://kubernetes.io/docs/tasks/tls/manual-rotation-of-ca-certificates/)

Попробуем разобраться как генерировать сертификаты, в каком порядке их менять и почему именно так.

В ванильном кубе есть несколько цепочек сертификатов:
1. Kubernetes CA `/etc/kubernetes/pki/ca.crt` - НАШ!
2. etcd CA `/etc/kubernetes/pki/etcd/ca.crt` - серты для обмена данными etcd кластера. Не относятся к аутентификации kubernetes
3. Front-proxy CA `/etc/kubernetes/pki/front-proxy-ca.crt` - серты для аутентификации в API сервере сторонних компонентов

Нам нужен только первый. Именно он отвечает за аутентификацию между собой компонентов Kubernetes. Конечно, при компрометации кластера, другие сертификаты тоже подлежат замене, но это не тема данного поста.
Kubernetes CA выпускает сертификаты для взаимодействия ресурсов контролплейна между собой. Это:
- API Server
- Controller Manager
- Scheduler
- Kubelet
- etcd. Взаимодействие с API Server. Ноды etcd межуд собой общаются сертами, выданными etcd CA, как написано выше
- Юзеры


## Доверие controlplane двум CA

Генерируем новый CA:
```
- name: 0.3 Preparing. Create private key
  community.crypto.openssl_privatekey:
    path: "{{ playbook_dir }}/ca.key"
    size: 2048
  delegate_to: localhost
  run_once: true

- name: 0.4 Preparing. Create certificate signing request (CSR) for CA certificate
  community.crypto.openssl_csr_pipe:
    privatekey_path: "{{ playbook_dir }}/ca.key"
    common_name: kubernetes
    use_common_name_for_san: false  # since we do not specify SANs, don't use CN as a SAN
    basic_constraints:
      - 'CA:TRUE'
    basic_constraints_critical: true
    key_usage:
      - keyCertSign
    key_usage_critical: true
  register: ca_csr
  delegate_to: localhost
  run_once: true

- name: 0.5 Preparing. Create self-signed CA certificate from CSR
  community.crypto.x509_certificate:
    path: "{{ playbook_dir }}/ca.crt"
    csr_content: "{{ ca_csr.csr }}"
    privatekey_path: "{{ playbook_dir }}/ca.key"
    provider: selfsigned
  delegate_to: localhost
  run_once: true
```


Копируем `ca.crt` и `ca.key` на control-plane ноды. Из старого и нового CA собираем бандл - один файл с двумя сертами. Первым должен быть новый CA! Теперь на ноде 2 CA: бандл из двух - старого и нового `ca.crt`, и отдельно новый `ca.crt.new`:
```
- name: 1.1.1 Copy new cert to master nodes
  ansible.builtin.copy:
    src: "{{ playbook_dir }}/ca.crt"
    dest: "/etc/kubernetes/pki/ca.crt.new"
  when: inventory_hostname in groups["masters"]

- name: 1.1.2 Copy new key to master nodes
  ansible.builtin.copy:
    src: "{{ playbook_dir }}/ca.key"
    dest: "/etc/kubernetes/pki/ca.key"
  when: inventory_hostname in groups["masters"]

- name: 1.2.1 Create CA bundle
  ansible.builtin.blockinfile:
    block: "{{ newca['content'] | b64decode }}"
    path: /etc/kubernetes/pki/ca.crt
    insertbefore: "-----BEGIN CERTIFICATE-----"
    marker: ""
    backup: no
  # No need to validate due to workers dooesn't have ca.crt.new
  # validate: openssl verify -CAfile /etc/kubernetes/pki/ca.crt.new %s
```

На этом этапе API Server уже должен перечитать сертификат и доверять обоим CA.

Отдельный сертификат `ca.crt.new` нужен для обхода ограничений controller manager'a - [он не умеет читать бандлы](https://kubernetes.io/docs/tasks/tls/manual-rotation-of-ca-certificates/), поэтому ему надо отдать новый сертификат отдельным файлом:
```
- name: 2 kube-controller-manager uses new CA
  throttle: 1
  ansible.builtin.replace:
    path: /etc/kubernetes/manifests/kube-controller-manager.yaml
    regexp: '^(\s*){{ item }}'
    replace: '\1{{ item }}.new'
  loop:
    - '- --client-ca-file=/etc/kubernetes/pki/ca.crt'
    - '- --cluster-signing-cert-file=/etc/kubernetes/pki/ca.crt'
  when: inventory_hostname in groups["masters"]
```

## Пересоздаем ресурсы с доверием к обоим CA
Теперь компоненты control-plane доверяют обоим CA, а controller-manager создает ресурсы с новым сертом. Старые ресурсы продолжат общаться по старым сертам, а новые - по новым. Теперь надо отдать бандл кубелету: копируем его на все ноды, добавляем в кубконфиг кублета и рестартим кублет. После этого шага хорошо бы оставить кластер на денек и подождать пока короткоживущие ресурсы не пересоздадутся, чтобы контролируемо проверить весь процесс без спешки.

А то, что не перезапустилось растартить вручную. Вообще, далеко не всем подам в кластере нужен сертификат и доступ к API. Но иногда он нужен в не самых очевидных местах, поэтому проверьте дважды всю свою нагрузку. 

- Внимательно проверьте CNI. Например, Calico ходит в API со своим кубконфигом из `/etc/cni/net.d/calico-kubeconfig`
- Вообще, все, что относится к сети и безопасности требует детальных проверок - очень легко обрубить сук, на котором сидишь, сломав одновременно kyverno и CNI, например
- Admission контроллеры
- Некоторые не самые очевидные вещи: напрмер, Zalando оператор, используемый для управления PostgreSQL кластерами хранит состояние в etcd
- Проверьте все StatefullSet'ы

## Подписываем все новым CA

Теперь надо перевыпустить все сертификаты от нового CA. При этом оставить доверию старому, который ещё может где-то использоваться.  
ВАЖНО проверить какой Client Name используется в сертификатах, иногда он может отличаться от хостнейма и при генерации получится не тот серт, который ожидался и API Server его не примет.

```
- name: 7.2 Generate users configs
  ansible.builtin.shell: "kubeadm certs renew {{ item }}"
  loop:
    - admin.conf
    - scheduler.conf
    - controller-manager.conf
    - apiserver
    - apiserver-kubelet-client
  when: inventory_hostname in groups["masters"]

- name: 7.3.1 Generate kubelet config for master nodes
  ansible.builtin.shell: "kubeadm kubeconfig user --client-name system:node:$(hostname -s) --config /etc/kubernetes/kubeadm-config.yaml --org system:nodes > /etc/kubernetes/kubelet.conf"
  when: inventory_hostname in groups["masters"]

# Проверить client-name старых сертов!
- name: 7.3.2 Generate kubelet config for worker nodes
  ansible.builtin.shell: "kubeadm kubeconfig user --client-name system:node:{{ item }} --config /etc/kubernetes/kubeadm-config.yaml --org system:nodes > /etc/kubernetes/{{ item }}.conf"
  run_once: true
  loop: "{{ groups['workers'] }}"
```


## Убираем старый CA из бандла и всех конфигов
И рестартим кублеты

## Ещё варианты

### Cross Signing CA
Описанный процесс выглядит так:
- Распространение CA1 + CA2 (Обновление конфигурации клиентов)
- Rolling restart (Загрузка обоих CA в память приложений)
- Смена сертификатов (API server, kubelet и другие компоненты)
- Распространение CA2 (Удаление старого CA)
- Rolling restart (Окончательное удаление старого доверия)

Два рестарта

Парни из IBM [предлагают замену сертов через взаимное переподписывание](https://www.youtube.com/watch?v=H1ndetiaN0g). Это позволяет перезапускать нагрузку лишь один раз, что может быть критично в HA инсталляциях:
- Cross-sign CA2 старым CA1 (Создание переходной цепочки доверия)
- Смена сертификатов API server (Старые клиенты продолжают работать)
- Распространение CA2 (После перевода соответствующих TLS endpoints)
- Rolling restart (Клиенты постепенно переходят на CA2)
- Удаление cross-signed сертификата (Окончательное завершение миграции)

![cross-signing.png](/img/k8s-ca/cross-sign.png)
Теперь после смены сертификата в API Server, старым клиентам не нужен перезапуск - они доверяют новому серту, как подписанному старым. Это уменьшает blast radius инцидента, который может быть вызван сменой CA.

### Не допускать утечки админских сертов
- Не использовать админский кубконфиг
- Авторизовываться по токенам или личным сертификатам
- Настроить аутентификацию по OIDC. APIServer позволяет использовать несколько OIDC провайдеров. Самые популярные для on-prem: Dex, Keycloak
- Использовать [Teleport](https://github.com/gravitational/teleport) для управления подключениями
