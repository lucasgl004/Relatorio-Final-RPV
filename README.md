# Relatorio-Final-RPV

## Bloco 1 — Acesso, CLI e console

PS C:\Users\RPV8\Desktop\laboratorio-final1> oc new-project lucas.ladeira-dev
The ProjectRequest "lucas.ladeira-dev" is invalid: metadata.name: Invalid value: "lucas.ladeira-dev": must not contain dots
PS C:\Users\RPV8\Desktop\laboratorio-final1> oc new-project lucasladeira-dev 
Now using project "lucasladeira-dev" on server "https://api.riopomba.aopatricio.com:6443".

You can add applications to this project with the 'new-app' command. For example, try:

    oc new-app rails-postgresql-example

to build a new example application in Ruby. Or use kubectl to deploy a simple Kubernetes application:

    kubectl create deployment hello-node --image=registry.k8s.io/e2e-test-images/agnhost:2.43 -- /agnhost serve-hostname

PS C:\Users\RPV8\Desktop\laboratorio-final1> oc project
Using project "lucasladeira-dev" on server "https://api.riopomba.aopatricio.com:6443".

# Tarefa 1.2 - Descobrir API

1- apiVersion: project.openshift.io/v1
2- 
   - edge: o roteador faz a terminação TLS e usa HTTP para falar com o backend (é o padrão);
   - passthrough: o tráfego segue direto para o destino, sem terminação TLS no roteador;
   - reencrypt: o roteador faz a terminação TLS e usa HTTPS para falar com o backend.

3- O campo `type` de um Service define como ele é exposto. Os valores aceitos são
   ClusterIP, NodePort, LoadBalancer e ExternalName. O valor padrão é ClusterIP, que
   deixa o Service acessível apenas dentro do cluster, por meio de um IP interno.


# Tarefa 1.3 - Console

1- ![alt text](image.png)

2- ![alt text](image-1.png)
    Help -> Comand Line Tools

3- Home -> API -> Deployment

## Bloco 2 - Arquitetura do Cluster e Operators

# Tarefa 2.1 - Nós
PS C:\Users\RPV8\Desktop\laboratorio-final1> oc get nodes
NAME               STATUS   ROLES                         AGE   VERSION
cluster-riopomba   Ready    control-plane,master,worker   20d   v1.35.9

# Tarefa 2.2 - Saude dos Clusters Operators
![alt text](image-2.png)

"Nenhum degradado"

# Tarefa 2.3 — Pools de máquinas e Operators instalados
![alt text](image-3.png)

# Questão 2.4

# Qual é a diferença entre um Node e uma Machine? Responda em até três frases no relatório.
Node representa uma máquina de trabalho lógica dentro do cluster Kubernetes que hospeda e executa os pods. Já uma Machine é um recurso customizado da Machine API do OpenShift que define e gerencia o ciclo de vida da infraestrutura subjacente (como uma instância EC2 na AWS ou uma VM no vSphere) onde esse Node será provisionado.

## Bloco 3 — Cargas de trabalho e diagnóstico

# Tarefa 3.1 — Pod avulso
![alt text](image-4.png)

# Tarefa 3.2 — Deployment e autorrecuperação
![alt text](image-5.png)

# Tarefa 3.3 — Diagnóstico de imagem

Deployment criado:
![alt text](image-6.png)

"unable to pull image or OCI artifact: pull image err: initializing source docker://registry.access.redhat.com/ubi9/nginx-126:versao-antiga: reading manifest versao-antiga in registry.access.redhat.com/ubi9/nginx-126: manifest unknown; artifact err: image reference: get manifest from ref: create image source: reading manifest versao-antiga in registry.access.redhat.com/ubi9/nginx-126: manifest unknown"

Deployment apagado:
![alt text](image-7.png)

# Tarefa 3.4 — Diagnóstico de reinício
![alt text](image-8.png)
oc describe pod instavel
>> 
Name:             instavel
Namespace:        lucasladeira-dev
Priority:         0
Service Account:  default
Node:             cluster-riopomba/172.20.36.90
Start Time:       Wed, 25 Nov 2026 18:21:21 -0300
Labels:           run=instavel
Annotations:      k8s.ovn.org/pod-networks:
                    {"default":{"ip_addresses":["10.128.0.79/23"],"mac_address":"0a:58:0a:80:00:4f","gateway_ips":["10.128.0.1"],"routes":[{"dest":"10.128.0.0...
                  k8s.v1.cni.cncf.io/network-status:
                    [{
                        "name": "ovn-kubernetes",
                        "interface": "eth0",
                        "ips": [
                            "10.128.0.79"
                        ],
                        "mac": "0a:58:0a:80:00:4f",
                        "default": true,
                        "dns": {}
                    }]
                  openshift.io/scc: restricted-v2
                  seccomp.security.alpha.kubernetes.io/pod: runtime/default
                  security.openshift.io/validated-scc-subject-type: user
Status:           Running
SeccompProfile:   RuntimeDefault
IP:               10.128.0.79
IPs:
  IP:  10.128.0.79
Containers:
  instavel:
    Container ID:  cri-o://5f4c9b865ecb4518537184a560dc5d4bb2e97527372f6ce5ce3c00aa64d8359b
    Image:         registry.access.redhat.com/ubi9/ubi-minimal
    Image ID:      registry.access.redhat.com/ubi9/ubi-minimal@sha256:08d4c70f1baf6537a0728656cf7942d561e74a35916509d205b6519861266352
    Port:          <none>
    Host Port:     <none>
    Args:
      /bin/sh
      -c
      echo iniciando && exit 4
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    4
      Started:      Wed, 25 Nov 2026 18:24:34 -0300
      Finished:     Wed, 25 Nov 2026 18:24:34 -0300
    Ready:          False
    Restart Count:  5
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-v6hrw (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       False 
  ContainersReady             False 
  PodScheduled                True 
Volumes:
  kube-api-access-v6hrw:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
    ConfigMapName:           openshift-service-ca.crt
    Optional:                false
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason          Age                    From               Message
  ----     ------          ----                   ----               -------
  Normal   Scheduled       5m33s                  default-scheduler  Successfully assigned lucasladeira-dev/instavel to cluster-riopomba
  Normal   AddedInterface  5m33s                  multus             Add eth0 [10.128.0.79/23] from ovn-kubernetes
  Normal   Pulled          5m31s                  kubelet            spec.containers{instavel}: Successfully pulled image "registry.access.redhat.com/ubi9/ubi-minimal" in 1.63s (1.63s including waiting). Image size: 108681661 bytes.
  Normal   Pulled          5m28s                  kubelet            spec.containers{instavel}: Successfully pulled image "registry.access.redhat.com/ubi9/ubi-minimal" in 1.617s (1.617s including waiting). Image size: 108681661 bytes.
  Normal   Pulled          5m13s                  kubelet            spec.containers{instavel}: Successfully pulled image "registry.access.redhat.com/ubi9/ubi-minimal" in 1.892s (1.892s including waiting). Image size: 108681661 bytes.
  Normal   Pulled          4m48s                  kubelet            spec.containers{instavel}: Successfully pulled image "registry.access.redhat.com/ubi9/ubi-minimal" in 1.512s (1.512s including waiting). Image size: 108681661 bytes.
  Normal   Pulled          3m47s                  kubelet            spec.containers{instavel}: Successfully pulled image "registry.access.redhat.com/ubi9/ubi-minimal" in 1.611s (1.611s including waiting). Image size: 108681661 bytes.
  Normal   Pulling         2m23s (x6 over 5m33s)  kubelet            spec.containers{instavel}: Pulling image "registry.access.redhat.com/ubi9/ubi-minimal"
  Normal   Created         2m21s (x6 over 5m31s)  kubelet            spec.containers{instavel}: Container created
  Normal   Started         2m21s (x6 over 5m31s)  kubelet            spec.containers{instavel}: Container started
  Normal   Pulled          2m21s                  kubelet            spec.containers{instavel}: Successfully pulled image "registry.access.redhat.com/ubi9/ubi-minimal" in 1.756s (1.756s including waiting). Image size: 108681661 bytes.
  Warning  BackOff         62s (x7 over 5m28s)    kubelet            spec.containers{instavel}: Back-off restarting failed container instavel in pod instavel_lucasladeira-dev(5bfd3bb3-013c-488c-a267-fe01d21d49a3)    

# Tarefa 3.5 — Acesso local
![alt text](image-9.png)
![alt text](image-10.png)

## Questões (Bloco 3)

# 1. Por que um pod avulso não se recupera sozinho, e um pod de Deployment se recupera?
 Um pod avulso não possui um controlador monitorando seu ciclo de vida, portanto, se ele for excluído ou o nó em que roda falhar, ele não é recriado; já um pod de Deployment é gerenciado por um ReplicaSet, que compara continuamente o estado atual com o estado desejado e cria automaticamente um novo pod substituto sempre que ocorre uma falha ou exclusão.

# 2. Qual é a diferença entre ImagePullBackOff e CrashLoopBackOff, e qual informação você olha primeiro em cada caso?
 O erro ImagePullBackOff acontece antes de o contêiner iniciar, indicando falha ao baixar a imagem do registry, caso em que se olha primeiro a seção de Events no oc describe pod para ver o motivo da recusa ou erro de endereço; já o CrashLoopBackOff ocorre depois que a imagem foi baixada e o contêiner iniciou, mas a aplicação interna encerra repetidamente com erro, caso em que se olha primeiro os logs do contêiner (oc logs) e o Exit Code em Last State.

## Bloco 4 — Segurança e isolamento

# Tarefa 4.1 — Permissões
![alt text](image-11.png)

# Tarefa 4.2 — Identidade da aplicação
![alt text](image-12.png)

# Tarefa 4.3 — UID e SCC
1- 1001940000/10000

2- restricted-v2

3- 1001940000    

# Tarefa 4.4 — Segredo
![alt text](image-13.png)
![alt text](image-14.png)

## Questões (Bloco 4)

# 1. Qual é a diferença entre um usuário e uma ServiceAccount?
Um usuário representa uma pessoa. Ele é autenticado de fora do cluster (login com token ou provedor de identidade) e existe no cluster inteiro. Uma ServiceAccount representa uma aplicação ou processo. Ela é um objeto que vive dentro de um projeto, é criada com oc create sa e é usada pelos pods, que recebem o token dela automaticamente. Em resumo: o usuário é a identidade de quem opera o cluster, e a ServiceAccount é a identidade da carga de trabalho que roda nele. As permissões de ambos vêm de RoleBindings.

# 2. O que o papel view permite? O que o papel edit acrescenta?
O papel view permite apenas leitura dos objetos do projeto (pods, deployments, services, configmaps e similares), sem alterar nada e sem ler Secrets. O papel edit acrescenta a escrita: criar, alterar e apagar a maioria dos recursos do projeto, como deployments e pods, e também ler e escrever Secrets. Mesmo assim, o edit não gerencia permissões (RoleBindings e Roles), que continuam sendo exclusivas do admin.

# 3. Em que situação o uso de anyuid pode ser justificado, e como você limitaria o impacto?
O uso de anyuid pode ser justificado quando uma imagem de terceiros, que você não consegue alterar, exige rodar com um UID fixo (por exemplo, como root, ou um UID específico gravado na imagem), e as alternativas, como trocar por uma imagem preparada para OpenShift, não são viáveis. Para limitar o impacto:

Conceder a SCC só à ServiceAccount daquela aplicação, nunca ao projeto inteiro nem à default.
Usar um namespace dedicado, isolado de outras cargas de trabalho.
Manter as demais restrições: capabilities mínimas, readOnlyRootFilesystem quando possível e NetworkPolicies.
Registrar a exceção, revisar periodicamente e removê-la quando houver uma imagem compatível.

## Bloco 5 — Imagens e builds

# Tarefa 5.1 — BuildConfig com estratégia Docker
![alt text](image-15.png)

# Tarefa 5.2 — Gatilhos
![alt text](image-16.png)

"Build trigger cause:    Manually triggered"

# Tarefa 5.3 — Tag e digest
sha256:bd2321b8273dab0369a076178aac641f64b42c7c0213d9a4e1247f0b3ce7eef6

O digest é mais reprodutível que uma tag porque a tag é um ponteiro mutável que pode ser movido para outra imagem (como aconteceu com agenda:v1 entre os builds agenda-1 e agenda-2), enquanto o digest é o hash SHA-256 do conteúdo da imagem, imutável: referenciá-lo garante que sempre será obtida exatamente a mesma imagem.

## Questão 5.4

# Quando você escolheria S2I em vez da estratégia Docker? Use a sua experiência com a agenda como base. Responda em até três frases.

Eu escolheria S2I quando o time só tem o código-fonte e quer que a plataforma monte a imagem a partir de uma imagem builder mantida e atualizada, sem ter que escrever e manter um Dockerfile. Na agenda, o Dockerfile fazia só um COPY index.html sobre a nginx-126, que já é uma imagem S2I: o S2I teria dado o mesmo resultado com menos código e com o CMD correto já embutido, sem o problema que tivemos com a vitrine (container que encerrava ao iniciar). Já a estratégia Docker eu reservaria para quando preciso de controle total sobre o conteúdo da imagem, como pacotes específicos, múltiplos estágios ou uma imagem base que não seja um builder.

## Bloco 6 — Services, Routes, armazenamento e templates

# Tarefa 6.1 — Route HTTP
![alt text](image-17.png)

# Tarefa 6.2 — Route com TLS
edge Redirect

TLS Termination:        edge
Insecure Policy:        Redirect

# Tarefa 6.3 — Armazenamento persistente
![alt text](image-18.png)
"mountPath":"/opt/app-root/src/arquivos" - "name":"arquivos"

# Tarefa 6.4 — Template

Comando: `oc process --parameters -n openshift postgresql-persistent`

```
NAME                    DESCRIPTION                                                                  GENERATOR           VALUE
MEMORY_LIMIT            Maximum amount of memory the container can use.                                                  512Mi
NAMESPACE               The OpenShift Namespace where the ImageStream resides.                                           openshift
DATABASE_SERVICE_NAME   The name of the OpenShift Service exposed for the database.                                      postgresql
POSTGRESQL_USER         Username for PostgreSQL user that will be used for accessing the database.   expression          user[A-Z0-9]{3}
POSTGRESQL_PASSWORD     Password for the PostgreSQL connection user.                                 expression          [a-zA-Z0-9]{16}
POSTGRESQL_DATABASE     Name of the PostgreSQL database accessed.                                                        sampledb
VOLUME_CAPACITY         Volume space available for data, e.g. 512Mi, 2Gi.                                                1Gi
POSTGRESQL_VERSION      Version of PostgreSQL image to be used (10-el7, 10-el8, or latest).                              10-el8
```

- Parâmetro de tamanho do volume: `VOLUME_CAPACITY`
- Valor padrão: `1Gi`

## Questões (Bloco 6)

# 1. Qual é a diferença entre um Service e uma Route?
Um Service dá um endereço estável (IP e DNS internos) e balanceia o tráfego entre os pods selecionados por label. Ele atende principalmente a comunicação dentro do cluster. Uma Route é um recurso do OpenShift que expõe um Service para fora do cluster por um hostname, com HTTP ou HTTPS (terminação `edge`, `passthrough` ou `reencrypt`, redirecionamento etc.), e quem a atende é o roteador. No laboratório, o Service `vitrine` recebia o tráfego na porta 8080, e as Routes `vitrine` e `vitrine-tls` colocavam esse Service no ar com um hostname público.

# 2. Qual é a relação entre PV, PVC e StorageClass?
O PV (PersistentVolume) é o armazenamento em si, um recurso do cluster. O PVC (PersistentVolumeClaim) é o pedido de armazenamento feito por um projeto, com tamanho e modo de acesso, e o pod usa o PVC, não o PV direto. A StorageClass define como o armazenamento é provisionado: quando um PVC pede um volume, ela cria o PV automaticamente (provisionamento dinâmico) e o liga ao PVC, que passa a `Bound`. No laboratório, o `arquivos-agenda-pvc` de 2Gi pediu o volume e a StorageClass padrão do cluster providenciou o PV.

# 3. O que é um template, e quando ele é útil?
Um template é um conjunto de objetos (Deployment, Service, Route, PVC e outros) descrito como um modelo com parâmetros, que o OpenShift instancia criando todos os objetos de uma vez com `oc process` e `oc new-app`. Ele é útil para repetir a mesma aplicação em ambientes ou projetos diferentes, variando só os parâmetros (por exemplo, `VOLUME_CAPACITY` e `MEMORY_LIMIT` do `postgresql-persistent`), e para gerar valores como senhas aleatórias sem precisar editar YAML. Assim a implantação fica padronizada e reproduzível.

## Bloco 7 — Observabilidade e diagnóstico

# Tarefa 7.1 — Consumo de recursos
Comandos: `oc adm top pods -n lucasladeira-dev --sort-by=memory` e `oc adm top nodes --sort-by=cpu`

NAME                          CPU(cores)   MEMORY(bytes)   
vitrine-5f7cf74d47-t5thq      0m           10Mi            
vitrine-5f7cf74d47-qb2pf      0m           10Mi            
agenda-web-569865d77f-58jc2   1m           9Mi             
vitrine-5f7cf74d47-l424h      0m           9Mi    

NAME               CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)   
cluster-riopomba   4998m        66%      31983Mi         33%      


# Tarefa 7.2 — Eventos de aviso
Comando: `oc get events -n lucasladeira-dev --field-selector type=Warning`

- Número de eventos `Warning`: 1
- Evento: `BackOff` no `pod/instavel`
- Mensagem: `Back-off restarting failed container instavel in pod instavel_lucasladeira-dev(5bfd3bb3-013c-488c-a267-fe01d21d49a3)`

# Tarefa 7.3 — Métrica no console
Consulta: `kube_deployment_status_replicas_available`

Primeira leitura: a série estava em 1, porque o Deployment `vitrine` tinha sido reduzido a uma réplica na Tarefa 6.3 e a restauração para três ainda não tinha sido feita. Depois do `oc scale deployment/vitrine --replicas=3`, o `oc get deployment vitrine` passou a mostrar `3/3`.

Valor da série do `vitrine` depois de restaurar: 3.
oc get deployment vitrine
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
vitrine   3/3     3            3           10d


# Tarefa 7.4 — Logs do nó e inspeção
Nó: `cluster-riopomba`

Comando: `oc adm node-logs cluster-riopomba -u kubelet --tail=20 | Select-Object -Last 3`

```
Nov 26 22:29:07.035095 cluster-riopomba kubenswrapper[13968]: I1126 22:29:07.035048   13968 kubelet.go:2639] "SyncLoop (PLEG): event for pod" pod="larissacardoso-dev/vitrine-5c4dfbfc48-2cjhw" event={"ID":"15df0659-dc9b-4a2e-b0ee-ae97a50750a5","Type":"ContainerDied","Data":"858538a61607dd8516d4a609c1398e6500facd468fc5fba3031d8b0f5bf45244"}
Nov 26 22:29:07.035551 cluster-riopomba kubenswrapper[13968]: I1126 22:29:07.035451   13968 scope.go:122] "RemoveContainer" containerID="858538a61607dd8516d4a609c1398e6500facd468fc5fba3031d8b0f5bf45244"
Nov 26 22:29:09.800691 cluster-riopomba kubenswrapper[13968]: E1126 22:29:09.800601   13968 pod_workers.go:1324] "Error syncing pod, skipping" err="failed to \"StartContainer\" for \"container\" with ImagePullBackOff: ..." pod="andre-araujo-dev/vintrine-antiga-77dd468549-wk7lg" podUID="9d8f9315-9e28-4490-b0e5-5c86ef1b773b"
```

As linhas são do serviço `kubelet` (processo `kubenswrapper`, arquivos `kubelet.go`, `scope.go` e `pod_workers.go`).

Coleta de inspeção: `oc adm inspect namespace/lucasladeira-dev --dest-dir=inspecao-lucasladeira-dev`

- Pasta gerada: `inspecao-lucasladeira-dev`
- Conteúdo: `namespaces\lucasladeira-dev\` com `apps`, `build.openshift.io`, `core`, `pods`, `route.openshift.io`, `image.openshift.io` e outros.
- Observação: a coleta terminou com três erros de permissão (`Forbidden`) em `egressfirewalls`, `egressqoses` e `servicemonitors`. Esses tipos não pertencem ao usuário, e o restante foi gravado normalmente.

## Questões (Bloco 7)

# 1. Quando você usaria `oc adm top` e quando usaria o console de métricas?
Eu usaria o `oc adm top` para uma olhada rápida e pontual no consumo atual de CPU e memória de pods e nós, direto no terminal, por exemplo para achar o pod mais pesado, como na Tarefa 7.1. Ele mostra só o valor do momento. O console de métricas (Observe → Metrics) eu usaria quando preciso de histórico, de tendência no tempo, de consultas filtradas ou combinadas (como `kube_deployment_status_replicas_available`) e de gráficos. Na Tarefa 7.3, o gráfico mostrou a linha em 1 e depois subindo para 3, o que o `oc adm top` não mostraria.

# 2. Para que serve o `must-gather`, e quem costuma receber o resultado?
O `must-gather` coleta de uma só vez um conjunto grande de informações de diagnóstico do cluster (recursos, logs, estado dos operadores e configurações) e as grava numa pasta local, para analisar um problema ou abrir um chamado de suporte sem precisar repetir a coleta. Quem costuma receber o resultado é a equipe de suporte do fornecedor da plataforma (no caso do OpenShift, o suporte da Red Hat) ou a equipe de plataforma e SRE que investiga o incidente. O `oc adm inspect` da Tarefa 7.4 é uma versão mais focada: coleta só os recursos de um namespace ou de um recurso específico.

# 3. Qual é a diferença entre um evento `Normal` e um evento `Warning`?
Um evento `Normal` registra o funcionamento esperado do cluster, como `Scheduled`, `Pulled`, `Created` e `Started`, e serve de linha do tempo. Um evento `Warning` indica algo que deu errado ou que merece atenção, como `BackOff`, `Failed`, `FailedScheduling` ou `FailedMount`. Na Tarefa 7.2, o `Warning` do pod `instavel` (`Back-off restarting failed container`) foi o sinal do `CrashLoopBackOff`. Por isso, na investigação, o ponto de partida costuma ser filtrar por `Warning`.

## Bloco 8 — CI com OpenShift Pipelines

# Tarefa 8.1 — Ambiente de CI

- Operator: `openshift-pipelines-operator-rh.v1.24.3` — `Succeeded`
- Pods do namespace `openshift-pipelines`: 18 pods, todos `1/1 Running`
- ServiceAccount `pipeline` no projeto `lucasladeira-dev`:

```
NAME       AGE
pipeline   47h
```

A ServiceAccount já existia, então não foi preciso criá-la.

# Tarefa 8.2 — Projeto de produção e credencial do registry

1. Projeto criado:
```
NAME                DISPLAY NAME               STATUS
lucasladeira-prod   Agenda lucasladeira prod   Active
```

2. Secret `registry-agenda` (tipo `kubernetes.io/dockerconfigjson`) criado no projeto `lucasladeira-dev`, apontando para `image-registry.openshift-image-registry.svc:5000`.

3. Seção de secrets da ServiceAccount `pipeline`, vinculada para pull e mount:
```yaml
imagePullSecrets:
- name: pipeline-dockercfg-cvfmp
- name: registry-agenda
secrets:
- name: pipeline-dockercfg-cvfmp
- name: registry-agenda
```

# Tarefa 8.3 — Recursos do pipeline

Arquivos: `fonte-agenda-pvc.yaml` e `agenda-pipeline.yaml`

`fonte-agenda-pvc.yaml`
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: fonte-agenda-pvc
  namespace: lucasladeira-dev
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

`agenda-pipeline.yaml`
```yaml
apiVersion: tekton.dev/v1
kind: Pipeline
metadata:
  name: agenda-pipeline
  namespace: lucasladeira-dev
spec:
  params:
    - name: git-url
      type: string
    - name: image
      type: string
  workspaces:
    - name: source
  results:
    - name: image-digest
      type: string
      value: $(tasks.build.results.IMAGE_DIGEST)
  tasks:
    - name: clone
      taskRef:
        resolver: cluster
        params:
          - name: kind
            value: task
          - name: name
            value: git-clone
          - name: namespace
            value: openshift-pipelines
      params:
        - name: URL
          value: $(params.git-url)
      workspaces:
        - name: output
          workspace: source
    - name: build
      runAfter:
        - clone
      taskRef:
        resolver: cluster
        params:
          - name: kind
            value: task
          - name: name
            value: buildah
          - name: namespace
            value: openshift-pipelines
      params:
        - name: IMAGE
          value: $(params.image)
      workspaces:
        - name: source
          workspace: source
```

Aplicação:
```
persistentvolumeclaim/fonte-agenda-pvc created
pipeline.tekton.dev/agenda-pipeline created
```

Saída do `tkn pipeline describe agenda-pipeline -n lucasladeira-dev`:
```
Name:        agenda-pipeline
Namespace:   lucasladeira-dev

Params

 NAME      TYPE     DESCRIPTION   DEFAULT VALUE
 git-url   string                 ---
 image     string                 ---

Results

 NAME           DESCRIPTION
 image-digest   

Workspaces

 NAME     DESCRIPTION   OPTIONAL
 source                 false

Tasks

 NAME    TASKREF   RUNAFTER   TIMEOUT   PARAMS
 clone                        ---       url: string
 build             clone      ---       IMAGE: string
```

Observação: o parâmetro da task `git-clone` do cluster se chama `URL` (maiúsculas), e o enunciado escreve `url`. A primeira execução falhou na validação por causa disso, e o `agenda-pipeline.yaml` acima já está com o nome corrigido.

# Tarefa 8.4 — Execução

- Execução (PipelineRun): `agenda-pipeline-run-vl8fr`
- Status final: `Succeeded`

Comando:
```
tkn pipeline start agenda-pipeline --param git-url=https://github.com/lucasgl004/lab3-openshift-app.git --param image=image-registry.openshift-image-registry.svc:5000/lucasladeira-dev/agenda:v1 --workspace name=source,claimName=fonte-agenda-pvc --serviceaccount pipeline --showlog -n lucasladeira-dev
```

Saída do `oc get pipelinerun -n lucasladeira-dev`:
```
NAME                        SUCCEEDED   REASON                     STARTTIME   COMPLETIONTIME
agenda-pipeline-run-4g9md   False       PipelineValidationFailed   6m          6m
agenda-pipeline-run-vl8fr   True        Succeeded                  104s        33s
```

A primeira execução (`agenda-pipeline-run-4g9md`) falhou na validação, porque a task `git-clone` declara o parâmetro como `URL` e o pipeline passava `url`. Corrigi o nome, reapliquei o pipeline e executei de novo.

# Tarefa 8.5 — Digest

```
sha256:e51f1e5d2b1e6f24505fb49ddb7a06096b45373481d6dc3d9393c105186bed01
```

Digest do resultado `image-digest` da execução `agenda-pipeline-run-vl8fr`, lido de `status.results` do PipelineRun:
```
oc get pipelinerun agenda-pipeline-run-vl8fr -n lucasladeira-dev -o jsonpath="{.status.results[?(@.name=='image-digest')].value}"
```

Comparação com a tag `v1`: o digest atual de `agenda:v1` é o mesmo, porque o pipeline publicou nessa tag. O digest da Tarefa 5.3 (`sha256:bd2321b8...`) era anterior a esta execução.

# Tarefa 8.6 — Console

No console, em Pipelines → PipelineRuns → `agenda-pipeline-run-vl8fr`, abri a aba Logs, onde as tasks `clone` e `build` aparecem listadas à esquerda e o log de cada uma é exibido ao selecioná-la; o `image-digest` mostrado na execução é o mesmo registrado na Tarefa 8.5.


# Questão 8.7 (discussão)

1. Em ambos os casos, o `git push` faz o provedor Git (GitHub, por exemplo) enviar um evento HTTP, o webhook, para um endereço exposto por uma Route do cluster.
2. **Com Triggers**, quem recebe é o EventListener: os interceptors validam a assinatura do webhook e filtram o evento (tipo de evento, branch), o TriggerBinding extrai os campos do payload (URL do repositório, revisão, commit) e o TriggerTemplate usa esses valores como parâmetros para criar o PipelineRun.
3. **Com Pipelines as Code**, quem recebe é o controller do PaC: ele valida o evento, localiza o recurso `Repository` correspondente ao repositório e lê a pasta `.tekton/` do próprio commit, onde ficam as definições de pipeline.
4. O controller escolhe as definições cujas anotações ou regras (como `on-event` e `on-target-branch`) combinam com o evento e cria o PipelineRun no namespace do `Repository`.
5. A diferença é que, nos Triggers, o fluxo é montado com recursos do cluster (EventListener, TriggerBinding, TriggerTemplate), enquanto no PaC a definição do pipeline vive no repositório e o status volta para o Git como check do commit ou do pull request.

## Questões (Bloco 8)

# 1. Qual é a diferença entre uma Task e um Pipeline? E entre TaskRun e PipelineRun?
Uma Task é uma unidade de trabalho reutilizável, composta por steps (comandos em containers), como a `git-clone` e a `buildah`. Um Pipeline é a definição que encadeia várias Tasks, com parâmetros, workspaces e ordem de execução (`runAfter`), como o `agenda-pipeline`. Task e Pipeline são só definições, e não rodam sozinhas. O TaskRun e o PipelineRun são as execuções: um TaskRun executa uma Task (vira um pod), e um PipelineRun executa um Pipeline com valores concretos, criando um TaskRun para cada task. No laboratório, o `agenda-pipeline-run-vl8fr` criou os TaskRuns `...-clone` e `...-build`.

# 2. Como o resultado de uma task é usado por outra?
A task grava o valor num resultado declarado por ela (como o `IMAGE_DIGEST` da `buildah`), e outra task, ou o próprio pipeline, lê esse valor pela expressão `$(tasks.NOME.results.RESULTADO)`. No laboratório, o resultado `image-digest` do pipeline recebeu `$(tasks.build.results.IMAGE_DIGEST)`. Quando uma task usa o resultado de outra, o Tekton passa a executá-la depois da que o produz, mesmo sem `runAfter`.

# 3. Por que as credenciais do registry ficam na ServiceAccount, e não nos steps?
Porque a ServiceAccount concentra a identidade e as permissões da execução num único lugar, e as tasks, que são reutilizáveis e compartilhadas, não precisam saber de nenhuma senha. Se a credencial ficasse nos steps, ela estaria no YAML do pipeline e nos logs, copiada em cada task, e a troca de uma senha exigiria editar vários arquivos. Com o Secret `registry-agenda` vinculado à ServiceAccount `pipeline`, o Tekton injeta a credencial automaticamente nos pods da execução, e ela é gerenciada e trocada só ali.

# 4. Por que o CI não deve fazer deploy direto em produção?
Porque o CI roda a cada mudança no código, e um deploy direto em produção tiraria a etapa de aprovação, validação em outro ambiente e rastreabilidade do que está no ar. Além disso, dar ao CI credenciais de escrita em produção amplia o estrago se o pipeline for comprometido. O desenho mais seguro é o CI construir e publicar a imagem, e o deploy ser feito por outro mecanismo controlado, como o GitOps com o Argo CD, a partir de um repositório de configuração revisado e com permissões separadas por ambiente. Isso também facilita voltar atrás (rollback), porque o estado desejado fica registrado no Git.

## Bloco 9 — GitOps com Argo CD

# Tarefa 9.1 — Verificação do GitOps

- Operator OpenShift GitOps: `openshift-gitops-operator.v1.22.4` — `Succeeded`
- Endereço do servidor do Argo CD: `openshift-gitops-server-openshift-gitops.apps.riopomba.aopatricio.com`
- Versão do servidor (`/api/version`): `v3.5.7+6d73296`
- Versão do cliente (`argocd version --client`): `v3.5.7+6d73296`
- Login pelo SSO: o `argocd login` deu timeout de gRPC e a parte do cliente foi dispensada

# Tarefa 9.2 — Namespaces para o Argo CD

Comandos:
```
oc label namespace lucasladeira-dev argocd.argoproj.io/managed-by=openshift-gitops
oc label namespace lucasladeira-prod argocd.argoproj.io/managed-by=openshift-gitops
oc get namespace lucasladeira-dev lucasladeira-prod --show-labels
```

namespace/lucasladeira-dev not labeled
namespace/lucasladeira-prod not labeled
PS C:\Users\lucas\OneDrive\Desktop\Seguindo o trabalho> oc get namespace lucasladeira-dev lucasladeira-prod --show-labels
NAME                STATUS   AGE     LABELS
lucasladeira-dev    Active   4d23h   argocd.argoproj.io/managed-by=openshift-gitops,kubernetes.io/metadata.name=lucasladeira-dev,openshift-pipelines.tekton.dev/namespace-reconcile-version=1.24.3,openshift-pipelines.tekton.dev/namespace-trusted-configmaps-version=1.24.3,pod-security.kubernetes.io/audit-version=latest,pod-security.kubernetes.io/audit=baseline,pod-security.kubernetes.io/warn-version=latest,pod-security.kubernetes.io/warn=baseline
lucasladeira-prod   Active   2d23h   argocd.argoproj.io/managed-by=openshift-gitops,kubernetes.io/metadata.name=lucasladeira-prod,openshift-pipelines.tekton.dev/namespace-reconcile-version=1.24.3,openshift-pipelines.tekton.dev/namespace-trusted-configmaps-version=1.24.3,pod-security.kubernetes.io/audit-version=latest,pod-security.kubernetes.io/audit=baseline,pod-security.kubernetes.io/warn-version=latest,pod-security.kubernetes.io/warn=baseline
PS C:\Users\lucas\OneDrive\Desktop\Seguindo o trabalho> 

# Tarefa 9.3 — Configuração do ambiente de desenvolvimento

Repositório (fork): https://github.com/lucasgl004/lab3-openshift-config.git

Nos dois arquivos, overlays/dev/kustomization.yaml e overlays/prod/kustomization.yaml, ajustei a entrada de `images` que já existia

# yaml
images:
  - name: agenda-app
    newName: image-registry.openshift-image-registry.svc:5000/lucasladeira-dev/agenda
    newTag: v1


Validação local com o Kustomize:

```
oc kustomize overlays/dev
oc kustomize overlays/prod
oc kustomize overlays/dev | Select-String "image:"
oc kustomize overlays/prod | Select-String "image:"
```

Os dois overlays renderizam sem erro (Service, Deployment e Route `agenda-web`; 1 réplica no dev e 3 no prod). A imagem nos dois manifestos:

```
- image: image-registry.openshift-image-registry.svc:5000/lucasladeira-dev/agenda:v1
```

Commit e push (`main`):

```
[main 5c519fd] Usar imagem agenda:v1 nos overlays dev e prod
 2 files changed, 4 insertions(+), 2 deletions(-)
```

Hash do commit: 5c519fd17493fa669292e155d1f695aa035ba681

# Tarefa 9.4 — Application de desenvolvimento

Estado da Application (`oc get application agenda-dev -n openshift-gitops`):

```
NAME         SYNC STATUS   HEALTH STATUS
agenda-dev   Synced        Progressing
```

Recursos `agenda-web` criados no projeto `lucasladeira-dev`: Deployment, Service, Route e Pod (ver saída do `oc get deployment,svc,route,pods -l app=agenda-web`).

obs: o pod ficou `Pending` com o evento `FailedScheduling`: `0/1 nodes are available: 1 Too many pods`. O nó único do cluster atingiu o limite de pods, então a Application não chegou a `Healthy`

Ela passou a `Synced` e `Healthy` depois que o limite de pods do nó foi aumentado.

# Tarefa 9.5 — Drift
O número voltou a 1 porque a Application agenda-dev tem sincronização automática com selfHeal ligado: o Argo CD detectou que o estado do cluster divergiu do definido no Git (drift) e reverteu a alteração manual, já que o Git é a fonte da verdade.

oc scale deployment/agenda-web --replicas=4 -n lucasladeira-dev
1deployment.apps/agenda-web scaled

18:37:42  replicas=4  sync=OutOfSync
18:37:44  replicas=4  sync=OutOfSync
18:37:47  replicas=1  sync=Synced
18:37:49  replicas=1  sync=Synced
18:37:52  replicas=1  sync=Synced
18:37:55  replicas=1  sync=Synced
18:37:57  replicas=1  sync=Synced

# Tarefa 9.6 — Nova versão

Passo 1: no fork `lucasgl004/lab3-openshift-app`, alterei o `index.html` para mostrar versão 2 (só o texto `versão 1` virou `versão 2`, com a tabela mantida). Commit e push no `main`:

# 7812072..bb3291d  main -> main

Hash do commit: bb3291dfef15721835dd200193fb34d01fe124d1

Passo 2: execução do pipeline `agenda-pipeline-run-rsshg` com a imagem `agenda:v2`. A execução não saiu da fila: o pod da task `clone` ficou `Pending`.

# Warning  FailedScheduling  default-scheduler  0/1 nodes are available: 1 Too many pods. no new claims to deallocate, preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod

Causa: o nó único do cluster (`cluster-riopomba`) tem limite de 250 pods e estava com 250 pods ativos, de vários projetos da turma. O mesmo limite deixou o pod `agenda-web` da Application `agenda-dev` em `Pending` (Tarefa 9.4). Instrutor avisado.

Passo 2: a primeira execução (`agenda-pipeline-run-266f6`) falhou no push por token antigo no Secret `registry-agenda` (`invalid username/password`). Recriei o Secret com o token atual e executei de novo: `agenda-pipeline-run-bbs7r`, `Succeeded`.

Digest da versão 2 (resultado `image-digest` da execução):
```
sha256:cce0c18141de81aa986d1bc3fba99b565d91a8070500e5f74476892ed4611113
```
É o mesmo digest da ImageStream (`oc get istag agenda:v2`).

Passo 3: no fork `lucasgl004/lab3-openshift-config`, o overlay `dev` passou a usar `newTag: v2` (commit `83db20a`, "Dev usa agenda:v2", enviado ao `main`). O overlay `prod` ficou em `v1`.

hash completo: 83db20a60c0dade257b9190da66b96671f937175

Passo 4: a Application `agenda-dev-lucasladeira` ficou `Synced` e `Healthy`. Como a Application foi recriada depois de o Git já estar em `v2`, não houve Deployment antigo para comparar. O que o Git declara e o que o cluster tem coincidem:

```
oc kustomize overlays/dev | Select-String "image:"
      - image: image-registry.openshift-image-registry.svc:5000/lucasladeira-dev/agenda:v2

oc get deployment agenda-web -n lucasladeira-dev -o jsonpath="{.spec.template.spec.containers[0].image}"
image-registry.openshift-image-registry.svc:5000/lucasladeira-dev/agenda:v2
```

Imagem final do Deployment: `image-registry.openshift-image-registry.svc:5000/lucasladeira-dev/agenda:v2`

Passo 5: a Route de desenvolvimento devolveu a página com o texto **versão 2**:
```
<p>Versão da aplicação: <strong>versão 2</strong></p>
```
(o console do Windows exibe os acentos com codificação errada, o arquivo está correto)

Critério de aceite: o Deployment usa a versão 2 e a página mostra versão 2.

Observação (Tarefas 9.4 a 9.6): o nome `agenda-dev` fica no namespace compartilhado `openshift-gitops`, e outro aluno usava o mesmo nome. A Application `agenda-dev` passou a apontar para o repositório de outra pessoa (`aka-nk/lab3-openshift-config`, namespace `joao-maximiano-dev`), o que apagou o meu `agenda-web`, apesar do status `Synced/Healthy`. Passei a usar a Application `agenda-dev-lucasladeira`, com o meu repositório e o meu namespace.

PS C:\Users\lucas\OneDrive\Desktop\Seguindo o trabalho\lab3-openshift-config> oc get pipelinerun agenda-pipeline-run-bbs7r -n lucasladeira-dev
>> oc get pipelinerun agenda-pipeline-run-bbs7r -n lucasladeira-dev -o jsonpath="{.status.results[?(@.name=='image-digest')].value}"
NAME                        SUCCEEDED   REASON      STARTTIME   COMPLETIONTIME
agenda-pipeline-run-bbs7r   True        Succeeded   5m8s        3m51s
sha256:cce0c18141de81aa986d1bc3fba99b565d91a8070500e5f74476892ed4611113


## Tarefa 9.7 — Promoção para produção por pull request

1. Application de produção `agenda-prod-lucasladeira`, criada a partir da de dev, com `path: overlays/prod` e destino `lucasladeira-prod`. Antes disso, concedi o pull de imagens entre os namespaces:
```
oc policy add-role-to-group system:image-puller system:serviceaccounts:lucasladeira-prod -n lucasladeira-dev
```
Primeiro sync (prod ainda em `v1`): `Synced` e `Healthy`, 3 pods `Running`, imagem `agenda:v1`.

2. Branch `promocao-v2` com o overlay de produção em `newTag: v2` (commit `894cf01`).

Link do pull request: https://github.com/lucasgl004/lab3-openshift-config/pull/1

3. Merge do PR #1 no `main` (commit de merge `e9e20bb`) e sincronização de `agenda-prod-lucasladeira`.

Estado da Application:
```
Synced Healthy e9e20bb8599072fe4597ae5d581be68a7f876c04
```

Pods de produção (3, todos `Running`, criados depois do merge):

NAME                          READY   STATUS    RESTARTS   AGE
agenda-web-569865d77f-7qh8j   1/1     Running   0          2m21s
agenda-web-569865d77f-99nn6   1/1     Running   0          2m37s
agenda-web-569865d77f-ltxdd   1/1     Running   0          2m5s


Imagem do Deployment em produção: `image-registry.openshift-image-registry.svc:5000/lucasladeira-dev/agenda:v2`


Critério de aceite: `agenda-prod-lucasladeira` está `Synced` e `Healthy`, com três pods usando a versão 2.

Observação: o nome `agenda-prod` é compartilhado no namespace `openshift-gitops`, por isso usei `agenda-prod-lucasladeira`.


# Tarefa 9.8 — Rollback pelo Git

Reversão do merge do PR #1, indicando a linha principal com `-m 1` (o pai 1 é o `main`):

```
git revert -m 1 e9e20bb --no-edit
git push
```

SHA do commit de reversão:
```
a6f09db75e21fa70b37d06892a5dc2a776a3514b
```

Sincronização de `agenda-prod-lucasladeira`:
```
Synced Healthy a6f09db75e21fa70b37d06892a5dc2a776a3514b
```

Histórico de sincronização da Application:
```
0  2026-12-05T16:37:13Z  83db20a60c0dade257b9190da66b96671f937175
1  2026-12-05T16:44:26Z  e9e20bb8599072fe4597ae5d581be68a7f876c04
2  2026-12-05T16:50:13Z  a6f09db75e21fa70b37d06892a5dc2a776a3514b
```

Route de produção (`http://agenda-web-lucasladeira-prod.apps.riopomba.aopatricio.com`):
```
<p>Versão da aplicação: <strong>versão 1</strong></p>
```
-m 1 indica que o pai 1 (o main) é a linha principal, e o merge é desfeito em relação a ele.

## Tarefa 9.9 — Reversão manual

Comando: `oc rollout undo deployment/agenda-web -n lucasladeira-dev`

Acompanhamento (imagem do Deployment e estado da Application):
```
deployment.apps/agenda-web rolled back
13:59:50  agenda:v1  OutOfSync
13:59:53  agenda:v1  OutOfSync
13:59:57  agenda:v2  Synced
14:00:00  agenda:v2  Synced
```

Estado final:
```
NAME                      SYNC STATUS   HEALTH STATUS
agenda-dev-lucasladeira   Synced        Healthy
```
Imagem do Deployment: `image-registry.openshift-image-registry.svc:5000/lucasladeira-dev/agenda:v2`

Frase: depois de alguns segundos, o Deployment voltou para a versão 2, porque a Application `agenda-dev-lucasladeira` tem sincronização automática com `selfHeal` ligado: o Argo CD detectou que o cluster divergiu do Git (a Application ficou `OutOfSync`) e reaplicou o estado declarado no repositório, que ainda aponta para `v2`. O Git é a fonte da verdade, então um rollback manual no cluster não persiste, e só uma reversão feita no Git (como o `git revert` da Tarefa 9.8) altera de fato a versão.

## Tarefa 9.10 — Canary

Arquivo: `canary-agenda.yaml` (não aplicado no cluster)

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: agenda-web
  labels:
    app: agenda-web
spec:
  port:
    targetPort: http
  to:
    kind: Service
    name: agenda-web
    weight: 80
  alternateBackends:
    - kind: Service
      name: agenda-web-v2
      weight: 20
```

A Route `agenda-web` envia 80% do tráfego para o Service `agenda-web` (`to`) e 20% para o Service `agenda-web-v2` (`alternateBackends`). Os pesos somam 100. O arquivo foi validado com `oc create --dry-run=client -f canary-agenda.yaml -o yaml`, sem criar nada no cluster.

## Questões (Bloco 9)

# 1. Por que a Application fica OutOfSync depois de uma alteração manual?

Porque o Argo CD compara continuamente o estado desejado, que vem do Git (os manifestos renderizados pelo Kustomize), com o estado real do cluster. Uma alteração manual, como o oc rollout undo da Tarefa 9.9, muda o cluster sem mudar o Git, e essa diferença (drift) é o que o Argo CD marca como OutOfSync. Na 9.9, a Application ficou OutOfSync com agenda:v1 no cluster, enquanto o Git ainda declarava v2.

# 2. Qual é a diferença entre prune e selfHeal?

O prune remove do cluster os recursos que foram apagados do Git: se um manifesto sai do repositório, o Argo CD apaga o objeto correspondente. O selfHeal reverte as alterações feitas à mão nos recursos que continuam no Git: se alguém muda a imagem ou as réplicas no cluster, o Argo CD reaplica o valor declarado. O prune trata do que sobrou a mais (recursos removidos do Git), e o selfHeal trata do que foi alterado (campos divergentes). Ambos fazem parte da política de sincronização automática (syncPolicy.automated) da Application.

# 3. Por que o rollback recomendado é pelo Git?

Porque o Git é a fonte da verdade, e um rollback manual no cluster não persiste: na 9.9, o Argo CD reverteu o oc rollout undo em cerca de 7 segundos. Reverter pelo Git (como o git revert -m 1 da 9.8) muda o estado desejado, então o Argo CD aplica a reversão sozinho. Além disso, a reversão fica registrada com autor, data e commit, passa por revisão como qualquer outra mudança, e dá para reverter a reversão. O cluster e o repositório continuam coerentes, sem drift nem alterações escondidas.

# 4. Quando você escolheria Recreate em vez de RollingUpdate?

Quando a versão antiga e a nova não podem rodar ao mesmo tempo. Isso acontece, por exemplo, com uma aplicação que usa um volume ReadWriteOnce, que só pode ser montado por um pod de cada vez (como o PVC da Tarefa 6.3), com migrações de banco de dados incompatíveis entre as versões, ou com recursos que só admitem uma instância. O Recreate derruba todos os pods antigos antes de criar os novos, o que causa uma pequena indisponibilidade. O RollingUpdate, que é o padrão, troca os pods aos poucos e mantém o serviço no ar, e por isso é preferível quando duas versões convivem sem problema.

# Desafio final — Plantão de incidentes

Projeto: `lucasladeira-plantao`

## CH-01 — plantao-api não pronta
Causa: o container saía logo depois de iniciar (a imagem `nginx-126` é S2I e o comando padrão só imprime a ajuda), e a readiness probe pedia `/saude`, que o nginx não servia.
Correção: comando `/usr/libexec/s2i/run` e um ConfigMap (`plantao-api-saude`) montado em `/opt/app-root/src/saude`.
Resultado: `plantao-api` `1/1 Running`, e o log mostra `GET /saude` com `200`.

## CH-02 — Route plantao-web com 503
Causa: a Route apontava para o Service `plantao-web-antigo`, que não existe (`oc get svc`), e o pod do `plantao-web` também não subia pelo mesmo motivo do CH-01.
Correção: Route apontando para o Service `plantao-web` (nome da Route mantido), pod corrigido com o comando `/usr/libexec/s2i/run` e um `index.html` por ConfigMap (`plantao-web-html`).
Resultado: `curl` devolveu `200`, e `oc get endpoints plantao-web` mostrou `10.128.1.162:8080`.

## CH-03 — plantao-fila não inicia
Causa: evento do pod `Error: secret "plantao-credenciais" not found`.
Correção: `oc create secret generic plantao-credenciais ...` com valores de teste.
Resultado: `plantao-fila` `1/1 Running`, e o Secret existe no projeto.

## CH-04 — plantao-lote sem todas as réplicas
Causa: a cota `limite-memoria` (`requests.memory` 384Mi) e cada réplica pedindo 128Mi. Com os pods dos outros chamados, as 4 réplicas não cabiam (eventos `exceeded quota`).
Correção: sem aumentar a cota, reduzi os requests do `plantao-lote` para 32Mi e usei a estratégia `Recreate` (a `api`, a `web` e o `lote`), para o rollout não precisar de um pod extra de reserva.
Resultado: `plantao-lote` `4/4`, e `requests.memory` em 320Mi de 384Mi, sem eventos novos de cota.

## Checagem final (12.3)

[x] Projeto e acesso (Bloco 1)
[x] Pods e Deployment diagnosticados, com autorrecuperação observada (Bloco 3)
[x] RBAC, ServiceAccount e UID verificados (Bloco 4)
[x] Build com estratégia Docker concluído (Bloco 5)
[x] Route HTTP e TLS e PVC criados (Bloco 6)
[x] Eventos e métricas consultados (Bloco 7)
[x] Pipeline executado com o digest registrado (Bloco 8)
[x] Promoção e rollback pelo Git (Bloco 9). Observação: usei `agenda-dev-lucasladeira` e `agenda-prod-lucasladeira`, porque os nomes `agenda-dev` e `agenda-prod` colidiram no namespace compartilhado.
[x] CH-01 a CH-04 resolvidos

## Fechamento

Falha que resolvi: o CH-04 (cota). O `oc describe quota` e os eventos `FailedCreate` mostraram que as 4 réplicas de 128Mi não cabiam em 384Mi de `requests.memory`, junto com os outros pods do projeto. O recurso decisivo foi a leitura da cota e a troca da estratégia de rollout: com `RollingUpdate`, o pod extra de reserva também estourava a cota, e a mudança para `Recreate`, com requests menores, resolveu sem aumentar a cota.
