---
title: "Аутентификация в Kubernetes в деталях. Часть 3: JWT, сертификаты"
date: "2024-04-25T04:02:52Z"
author: bubnovd
authorTwitter: bubnovdnet
image: "/img/k8s-auth/logo.jpg"
description: "Обзор Kuberenetes RBAC и методов аутентификации: сертификаты, JWT"
tags:
- k8s
- authentication
keywords:
- k8s
- kubernetes
- authentication
- certificate
- JWT
- RBAC
- openssl
showFullContent: false
readingTime: true
hideComments: false
---

https://kubernetes.io/docs/tasks/tls/manual-rotation-of-ca-certificates/
https://kubernetes.io/docs/setup/best-practices/certificates/
https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/#kubeconfig-additional-users

- нельзя отозвать серт
- взаимодействие компонентов
- в каком порядке менять серты
- плэйбук
- лучше позаботиться заранее
- oidc, bastillion

Crl
Sub ca
Заседание dnscrypt про сертификаты


- https://www.youtube.com/watch?v=H1ndetiaN0g
- 

Утек админский кубконфиг. Что делать?
TL;DR: уволиться, создать новый кластер, сменить CA и все сертификаты в кластере

В [первой части](/post/k8s-auth) мы рассмотрели разные способы аутентификации в kube apiserver: JWT и сертификаты
Во [второй части](/post/k8s-impersonate) увидели гибкость системы RBAC
В этой части будем бороться с утекшим конфигом


Утекший конфиг - ситуация нечастая, но и, будем честны, нередкая:
- Ноутбук админа могут украсть, а диск незашифрован
- Из-за мисконфига CI/CD конфиг или токен может утечь в логи, а оттуда к злоумышленнику
- Файл может быть закоммичен в гит репозиторий

Да, да - все мы такие умные и никто таких очевидных багов не допустит. Креды утекают только у тех, кто не читает bubnovd.net - для них и этот пост =)

Итак, у вас утек конфиг. Девелоперский, админский - неважно. [В Kubernetes нет CRL](https://github.com/kubernetes/kubernetes/issues/18982), значит этот конфиг будет действителен вплоть до окончания срока действия сертификата. В этот момент приходят мысли как надо было реализовать доступ к кластеру, наладить ACL и разграничитт доступы. Но, дерьмо уже случилось (ПОМЕНЯТЬ ТУТ) и нужно фиксить проблему сейчас.

Поскольку сертификат (конфиг) утек, то надо полагать, что секьюрити процессов в компании нет и бессысленно рассуждать тут как найти злоумышленника через аудит логи или особенности поведения. С этого момента кластер по умолчанию стоит считать скомпрометированным. А раз так, то единственным правильным решением будет поднять новый кластер. Всё! Остальные решения неправильные.

Спасибо что прочитали, увидимся в следующей части.


Конечно, я бы не стал писать целую статью про утечку конфига и как с эим жить, если б мы жили в идеальном мире. В мире IaC и GitOps всё ещё живут примитивные снежинки. Живут и прекрасно эволюционируют и умирать не собираются. И для такой снежинки проще принять факт ~~копрометания~~ компрометации и научиться жить с этими рисками в мире полном депрессии, страха постоянного наблюдения и утешких секретов. В таком мире один из возможных этапов эволюции (или деградации) - смена CA.

Раз сертифкат утек, а отозвать его нельзя, то нужно выпустить новый СA. Раз выпущен новый СА - нужно заново выпустить все сертификаты. Для этого нужно понять какие это "все", в каком порядке их выпускать и в каком порядке применять, чтобы минимизировать время простоя.



Все знают, что "kubernetes - это всего пять бинарей". Все они общаются между собой и аутентифицируются такими же сертификатами, как и пользователи, о которых мы подробно говорили в [первой части](ССЫЛКА_ТУТ)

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
- [Юзеры](https://bubnovd.net/post/k8s-auth/)


## Доверие controlplane двум CA

1. Генерируем новый CA:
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

На этом этапе API Server и scheduler уже должны перечитать сертификат и доверять обоим CA.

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

Теперь компоненты control-plane доверяют обоим CA, а controller-manager создает ресурсы с новым сертом. Старые ресурсы продолжат общаться по старым сертам, а новые - по новым. Теперь надо отдать бандл кубелету: копируем его на все ноды и рестартим кублет. После этого шага хорошо бы оставить кластер на денек и подождать пока короткоживущие ресурсы не пересоздадутся, чтобы контролируемо проверить весь процесс без спешки.

## Подписываем все новым CA

Теперь надо перевыпустить все сертификаты от нового CA. При этом оставить доверию старому, который ещё может где-то использоваться. ВАЖНО проверить какой Client Name используется в сертификатах, иногда он может отличаться от хостнейма и при генерации получится не тот серт, который ожидался и API Server его не примет.

! Тут надо поменять параметры для CA всех контролплйен компонентов на ca.new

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

Чтобы найти всё, что встроило старый CA, прогоните запрос. Он печатает только имена, значения не выводятся. Я проверил его на тестовых данных:

OLDB64=$(base64 < old-ca.crt | tr -d '\n'); NEEDLE=${OLDB64:100:60}; BODY=$(sed -n 3p old-ca.crt)
kubectl get secrets,cm -A -o json | jq -r --arg b64 "$NEEDLE" --arg pem "$BODY" '.items[] | . as $o
  | (($o.data // {}) | to_entries[]
     | (if $o.kind=="Secret" then (try (.value|@base64d) catch "") else .value end)
     | select(contains($b64) or contains($pem))) as $hit
  | "\($o.kind) \($o.metadata.namespace)/\($o.metadata.name)"' | sort -u

   kube-root-ca.crt в выдаче ожидаем, остальное — ваши потребители.