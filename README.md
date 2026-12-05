# nifi-mcp-k3s-deploy

k3s(Kubernetes)에 **Apache NiFi 2.11.0**과 **[nifipilot-plus](https://github.com/edb-korea/nifipilot-plus) MCP 서버**를
한 Pod 안의 사이드카로 배포하는 매니페스트와 스크립트입니다. AI 에이전트(Claude 등)가 MCP로 NiFi 플로우를 조회·구성·운영할 수 있게 합니다.

```
┌──────────────────────────── k3s VM ─────────────────────────────┐
│  Pod "nifi" (한 Pod = 같은 localhost)                             │
│   ┌──────────────────┐  https://localhost:8443  ┌──────────────┐ │
│   │ nifi (2.11.0)    │ <──────────────────────  │ mcp (사이드카) │ │
│   │ 8443  UI/API     │                          │ 8000  /mcp   │ │
│   └──────────────────┘                          └──────────────┘ │
│   PVC nifi-data (저장소)      Secret nifi-credentials             │
│   Service nifi (8443)         Service nifi-mcp (8000, ClusterIP)  │
└──────────────────────────────────────────────────────────────────┘
        ▲ kubectl port-forward + SSH 터널로만 접근 (외부에 포트를 열지 않음)
```

## 검증 상태

| 항목 | 상태 |
|---|---|
| 매니페스트 + 스크립트(build/deploy/verify)를 Docker 안의 실제 k3s(v1.34)에 배포 | 통과 |
| 그 NiFi에 port-forward로 접속해 쓰기 도구 포함 59단계 live 테스트 | 통과 (59/59) |
| 사이드카 amd64 이미지 빌드 | 통과 |
| 방법 A 전체(`bootstrap-on-vm.sh`: GitHub clone → Docker 빌드 → k3s 임포트 → 배포 → 검증), 재실행, 커밋 SHA 고정, `rollout restart` 후 재검증 | 통과 (Docker 안의 k3s, Docker 빌더) |
| **AWS VM에서의 실행, Podman 빌더 경로, `push-image.sh`(scp/ssh) 구간** | **미검증: 이 VM에서 처음 실행하게 됩니다** |
| NiFi 1.x, 클러스터, LDAP/OIDC 로그인, Ingress 노출 | 미검증 |

## 사전 준비

**k3s VM**
- 메모리 **8GB 이상 권장**(NiFi 힙 최대 2GB, 컨테이너 한도 4GB). 4GB VM은 OOMKilled 위험이 큽니다. vCPU 2개 이상, 디스크 20GB 이상.
- k3s가 설치되어 있고 `sudo k3s kubectl get nodes`가 `Ready`, `sudo k3s kubectl get sc`에 `local-path (default)`가 있어야 합니다.
- Security Group에서 **SSH(22)만** 열면 됩니다. 8443/8000은 열지 마세요. MCP 엔드포인트에는 인증이 없습니다.
- Red Hat 계열이면 `nm-cloud-setup` 비활성화, firewalld, SELinux(`k3s-selinux`) 확인이 필요합니다. 아래 문제 해결 참고.

**VM에서 이미지를 빌드하려면 (방법 A, 권장)**: `git`과 Docker 또는 Podman이 필요합니다. k3s 자체에는 이미지 빌더가 없습니다.

```bash
# Amazon Linux 2023
sudo dnf install -y git docker && sudo systemctl enable --now docker && sudo usermod -aG docker $USER   # 다시 로그인
# RHEL / Rocky
sudo dnf install -y git podman
# Ubuntu / Debian
sudo apt-get install -y git podman        # 또는 docker.io
```

**작업 PC에서 이미지를 빌드하려면 (방법 B)**: Docker(buildx 포함), `ssh`/`scp`, [nifipilot-plus](https://github.com/edb-korea/nifipilot-plus) 체크아웃(이 repo와 같은 상위 폴더).

```bash
git clone https://github.com/edb-korea/nifipilot-plus ../nifipilot-plus   # 이 repo 옆에 둡니다
ssh <user>@<vm-ip> uname -m      # x86_64 = amd64, aarch64 = arm64
```

## 배포 순서

### 방법 A (권장): VM에서 빌드와 배포를 한 번에

VM이 소스(GitHub의 nifipilot-plus)를 직접 받아 **VM의 CPU 아키텍처에 맞게** 빌드하므로, 아키텍처를 신경 쓸 필요도 이미지를 옮길 필요도 없습니다.

```bash
# VM
ssh <user>@<vm-ip>
git clone https://github.com/edb-korea/nifi-mcp-k3s-deploy
cd nifi-mcp-k3s-deploy
./scripts/bootstrap-on-vm.sh
```

VM에서 github.com에 접속할 수 없으면 작업 PC에서 복사합니다:
`rsync -av --exclude dist --exclude .git ./ <user>@<vm-ip>:~/nifi-mcp-k3s-deploy/`

`bootstrap-on-vm.sh`는 세 단계를 순서대로 실행합니다.
1. `build-on-vm.sh`: nifipilot-plus를 clone하고 이미지를 빌드해 k3s containerd에 임포트
2. `deploy.sh`: 비밀번호를 물어보고(**12자 이상**, 화면에 표시되지 않음) 네임스페이스와 Secret을 만든 뒤 매니페스트를 적용
3. `verify.sh`: 컨테이너 상태와 MCP 호출 확인

**NiFi 이미지(약 1GB)를 받고 첫 기동하는 데 수 분이 걸립니다.** 단계를 따로 실행해도 됩니다(`KUBECTL="sudo k3s kubectl"`을 붙여서).

| 환경변수 | 기본값 | 설명 |
|---|---|---|
| `NIFIPILOT_REF` | `main` | 빌드할 브랜치, 태그, 커밋. 재현성이 필요하면 커밋 SHA로 고정 |
| `NIFIPILOT_REPO` | `https://github.com/edb-korea/nifipilot-plus` | 소스 주소 |
| `BUILDER` | 설치된 것(docker 우선) | `docker` 또는 `podman` |
| `MCP_IMAGE` | `nifipilot-plus:0.1.0` | 이미지 이름과 태그 |
| `NIFI_PASSWORD` | (질문) | 비밀번호를 환경변수로 줄 때 |
| `NIFI_PUBLIC_HOST` | EC2 퍼블릭 IP(메타데이터에서 자동) | 브라우저에서 쓰는 퍼블릭 IP나 도메인. NiFi 허용 Host에 추가됨 |
| `INGRESS` | `1` | `0`이면 Ingress를 적용하지 않음 |

**소스를 바꿔 다시 빌드할 때**: `./scripts/build-on-vm.sh` 후 `sudo k3s kubectl -n nifi rollout restart deploy/nifi`. 같은 태그를 쓰므로 Pod를 다시 만들어야 새 이미지가 적용됩니다(NiFi도 함께 재시작됩니다).

### 방법 B: 작업 PC에서 빌드해 VM으로 전달

VM에 Docker/Podman을 설치하고 싶지 않을 때 쓰는 대안입니다.

```bash
./scripts/build-image.sh                        # 기본 linux/amd64
PLATFORM=linux/arm64 ./scripts/build-image.sh   # Graviton(arm64) VM이면
./scripts/push-image.sh <user>@<vm-ip>                                   # VM 아키텍처에 맞는 tar를 자동 선택
SSH_OPTS="-i ~/.ssh/my-key.pem" ./scripts/push-image.sh <user>@<vm-ip>   # 키 파일을 쓰는 경우
rsync -av --exclude dist --exclude .git ./ <user>@<vm-ip>:~/nifi-mcp-k3s-deploy/

ssh <user>@<vm-ip>
cd ~/nifi-mcp-k3s-deploy
KUBECTL="sudo k3s kubectl" ./scripts/deploy.sh
KUBECTL="sudo k3s kubectl" ./scripts/verify.sh
```

Apple Silicon에서 amd64를 빌드하면 에뮬레이션이라 느립니다. 이미지는 레지스트리 없이 k3s의 containerd에 직접 임포트합니다(매니페스트는 `imagePullPolicy: IfNotPresent`).

### 정상 확인

`verify.sh`에서 컨테이너 2개가 `ready`이고 `tools: 66  mode: full (write tools enabled)`와 `NiFi 2.11.0`이 출력되면 정상입니다.

### 접속

| 대상 | 방법 | 주소 |
|---|---|---|
| NiFi UI (인터넷) | Ingress (Traefik, 443) | `https://<퍼블릭 IP>/nifi` — 보안 그룹에서 443 허용 필요, 아래 "퍼블릭 IP로 접속" 참고 |
| NiFi UI (터널) | port-forward + SSH 터널 | `https://localhost:8443/nifi` |
| MCP 엔드포인트 | port-forward + SSH 터널 (외부 노출 안 함) | `http://localhost:8000/mcp` |

계정은 `admin`, 비밀번호는 `deploy.sh`에서 정한 값입니다. 두 방법 모두 자체 서명 인증서 경고가 나옵니다.

#### port-forward와 SSH 터널

VM에서 port-forward하고, 작업 PC에서 SSH 터널로 가져옵니다.

```bash
# VM (각각 별도 터미널)
sudo k3s kubectl -n nifi port-forward svc/nifi 8443:8443
sudo k3s kubectl -n nifi port-forward svc/nifi-mcp 8000:8000

# 작업 PC
ssh -N -L 8443:localhost:8443 -L 8000:localhost:8000 <user>@<vm-ip>
```

- NiFi UI: <https://localhost:8443/nifi> (자체 서명 인증서 경고는 무시, 계정은 `admin` + 위에서 정한 비밀번호)
- 반드시 `localhost:8443`으로 접속하세요. NiFi는 `Host` 헤더를 검사하고 `NIFI_WEB_PROXY_HOST`에 등록된 값만 허용합니다(그 밖의 주소는 400).
- Claude Code에 MCP 연결:

```bash
claude mcp add --transport http nifi http://localhost:8000/mcp
```

#### 퍼블릭 IP로 접속 (Ingress)

`deploy.sh`는 k3s에 기본 포함된 Traefik에 Ingress(`manifests/nifi-ingress.yaml`)도 적용합니다. 접속 주소는 다음과 같습니다.

- NiFi UI: `https://<퍼블릭 IP>/nifi`
- 자체 서명 인증서라 브라우저 경고가 나옵니다.
- `http://`로 접속하면 `https://`로 리다이렉트됩니다. NiFi 로그인은 HTTPS에서만 됩니다.

필요한 조건:
- **AWS 보안 그룹에 인바운드 TCP 443(리다이렉트를 쓰려면 80도)을 추가**하세요. 소스는 접속할 PC의 IP(`x.x.x.x/32`)로 제한하는 것을 권장합니다.
- NiFi는 `Host` 헤더를 검사합니다. `deploy.sh`가 EC2 메타데이터에서 퍼블릭 IP를 읽어 `NIFI_WEB_PROXY_HOST`에 추가합니다. 도메인을 쓰거나 Elastic IP가 아닌 IP가 재시작 후 바뀌면 `NIFI_PUBLIC_HOST=<IP 또는 도메인>`을 주고 `deploy.sh`를 다시 실행하세요. 그렇지 않으면 400 `Invalid host header`가 납니다.
- MCP 엔드포인트는 노출하지 않습니다. 위의 port-forward와 SSH 터널을 쓰세요.

### 방법 C: Ansible

`ansible/`의 플레이북은 이 repo의 `manifests/`와 `scripts/`를 노드의 `/opt/nifi-mcp-k3s-deploy`에 복사하고, 방법 A와 같은 스크립트를 root로 실행합니다. 순서는 다음과 같습니다.

1. 사전 점검: k3s 설치와 노드 `Ready` 확인
2. 사이드카 이미지 빌드(`build-on-vm.sh`): containerd에 이미지가 없을 때만 실행하며, docker와 podman이 둘 다 없으면 git과 podman을 설치합니다.
3. 배포(`deploy.sh`): Secret, JDBC 드라이버, NiFi + MCP, Ingress
4. 검증(`verify.sh`)

k3s는 미리 설치되어 있어야 합니다.

```bash
cd ansible
cp inventory.example.yml inventory.yml                               # 호스트 설정
cp group_vars/nifi/vault.example.yml group_vars/nifi/vault.yml       # nifi_password 입력(12자 이상)
ansible-vault encrypt group_vars/nifi/vault.yml
ansible-playbook site.yml --ask-vault-pass
```

다시 실행해도 안전합니다. 매니페스트, 드라이버 목록, 비밀번호 중 하나가 바뀔 때만 Pod가 재시작됩니다. 주요 변수(`roles/nifi_k3s/defaults/main.yml`):

| 변수 | 기본값 | 설명 |
|---|---|---|
| `nifi_password` | (필수) | NiFi 비밀번호, vault에 보관 |
| `nifi_mcp_mode` | `full` | `full`(쓰기 도구 포함) / `readonly` |
| `nifi_jdbc_mirror` | `""` | 인터넷이 없을 때 Maven 미러 URL(`https://repo1.maven.org/maven2` 대신 사용) |
| `nifi_public_host` | `""` | Ingress 주소(비우면 EC2 메타데이터의 퍼블릭 IP) |
| `nifi_ingress` | `true` | Traefik Ingress 적용 여부 |
| `nifipilot_ref` | `main` | 사이드카 소스 브랜치/태그/SHA |
| `nifi_rebuild_image` | `false` | `true`면 이미지를 다시 빌드하고 재시작 |

## 설정

기본은 **쓰기 가능(`full`)**입니다. `readonly`로 바꾸면 쓰기/제어 도구가 등록되지 않아 모델에게 보이지 않습니다. 사이드카 환경변수는 `manifests/nifi-with-mcp.yaml`의 `mcp` 컨테이너에 있습니다.

| 변수 | 기본값 | 설명 |
|---|---|---|
| `MCP_MODE` | `full` | `full`은 쓰기/제어 도구 37개 포함(총 66개), `readonly`는 조회 도구 29개만 |
| `MCP_TOOLSETS` | `all` | `core,flow,services,parameters,ports,guides` 중 일부만 노출 |
| `MCP_DRY_RUN` | `false` | `true`면 쓰기 도구가 실행하지 않고 "무엇을 할지"만 보고 |
| `NIFI_VERIFY_SSL` | `false` | NiFi의 자체 서명 인증서 때문에 `false` |

`deploy.sh`를 실행할 때 `MCP_MODE=readonly`를 주면 매니페스트를 고치지 않아도 그 값으로 배포됩니다(Ansible은 `nifi_mcp_mode`).

적용된 Deployment를 직접 바꾸는 방법(매니페스트를 고치고 `deploy.sh`를 다시 실행해도 됩니다):

```bash
sudo k3s kubectl -n nifi set env deploy/nifi -c mcp MCP_MODE=full      # 쓰기 도구 켜기
sudo k3s kubectl -n nifi set env deploy/nifi -c mcp MCP_MODE=readonly  # 다시 읽기 전용
```

> `set env`를 쓰면 NiFi도 함께 재시작됩니다(같은 Pod). `full` 모드는 에이전트가 플로우를 삭제·수정할 수 있으므로, 먼저 `MCP_DRY_RUN=true`로 확인하세요.

## JDBC 드라이버

`deploy.sh`가 아래 드라이버를 NiFi에 넣습니다. Pod가 시작될 때 init 컨테이너 `jdbc-drivers`가 `manifests/jdbc-drivers.yaml`의 목록대로 Maven Central에서 받아 SHA-256을 확인하고 PVC(`nifi-data`의 `jdbc-drivers`)에 저장합니다. 이미 받은 파일은 다시 받지 않습니다.

### 설치 위치

| 위치 | 경로 | 용도 |
|---|---|---|
| NiFi 컨테이너 안 (읽기 전용) | `/opt/nifi/nifi-current/jdbc/` | NiFi의 **Database Driver Location(s)**에 쓰는 경로 |
| PVC | `nifi-data`의 `jdbc-drivers` 폴더 | 실제 저장 위치. Pod를 재시작하거나 다시 만들어도 유지 |
| k3s 호스트 (local-path) | `/var/lib/rancher/k3s/storage/pvc-<UID>_nifi_nifi-data/jdbc-drivers/` | VM에서 파일을 직접 볼 때. `<UID>`는 PVC마다 다름 |

```
/opt/nifi/nifi-current/jdbc/
├── postgresql.jar    # PostgreSQL / WarehousePG / EDB      (42.7.15)
├── mysql.jar         # MySQL Connector/J                   (26.10.0)
├── mariadb.jar       # MariaDB Connector/J                 (3.5.11)
├── ojdbc17.jar       # Oracle                              (23.26.4.0.0)
├── orai18n.jar       # Oracle 다국어 문자셋 (KO16MSWIN949 등) (23.26.4.0.0)
├── mssql.jar         # SQL Server                          (13.6.3.jre11)
├── clickhouse.jar    # ClickHouse (-all, 의존성 포함)        (0.11.3)
├── db2.jar           # IBM Db2 (jcc)                       (12.1.5.0)
└── DRIVERS.txt       # 설치된 목록 (이름, 다운로드 URL, SHA-256)
```

버전은 `manifests/jdbc-drivers.yaml` 기준입니다. 확인하는 방법:

```bash
K="sudo /usr/local/bin/k3s kubectl -n nifi"
$K exec deploy/nifi -c nifi -- ls -la /opt/nifi/nifi-current/jdbc        # NiFi 안에서 본 파일
$K exec deploy/nifi -c nifi -- cat /opt/nifi/nifi-current/jdbc/DRIVERS.txt
$K logs deploy/nifi -c jdbc-drivers                                       # 설치 로그 (installed / ok / WARN)
# 호스트의 실제 경로
pv=$($K get pvc nifi-data -o jsonpath='{.spec.volumeName}')
sudo ls -la /var/lib/rancher/k3s/storage/${pv}_nifi_nifi-data/jdbc-drivers/
```

`./scripts/verify.sh`도 마지막에 드라이버 목록을 확인합니다.

### NiFi에서 사용

DBCPConnectionPool(또는 DBCPConnectionPoolLookup, HikariCPConnectionPool) 컨트롤러 서비스에 아래 값을 넣습니다.

| DB | Database Driver Location(s) | Database Driver Class Name | URL 예 |
|---|---|---|---|
| PostgreSQL / WarehousePG / EDB | `/opt/nifi/nifi-current/jdbc/postgresql.jar` | `org.postgresql.Driver` | `jdbc:postgresql://host:5432/db` |
| MySQL | `/opt/nifi/nifi-current/jdbc/mysql.jar` | `com.mysql.cj.jdbc.Driver` | `jdbc:mysql://host:3306/db` |
| MariaDB | `/opt/nifi/nifi-current/jdbc/mariadb.jar` | `org.mariadb.jdbc.Driver` | `jdbc:mariadb://host:3306/db` |
| Oracle | `/opt/nifi/nifi-current/jdbc/ojdbc17.jar,/opt/nifi/nifi-current/jdbc/orai18n.jar` | `oracle.jdbc.OracleDriver` | `jdbc:oracle:thin:@//host:1521/service` |
| SQL Server | `/opt/nifi/nifi-current/jdbc/mssql.jar` | `com.microsoft.sqlserver.jdbc.SQLServerDriver` | `jdbc:sqlserver://host:1433;databaseName=db;encrypt=false` |
| ClickHouse | `/opt/nifi/nifi-current/jdbc/clickhouse.jar` | `com.clickhouse.jdbc.ClickHouseDriver` | `jdbc:clickhouse://host:8123/db` |
| Db2 | `/opt/nifi/nifi-current/jdbc/db2.jar` | `com.ibm.db2.jcc.DB2Driver` | `jdbc:db2://host:50000/db` |

### 참고

- 파일 이름에 버전이 없어서 드라이버를 올려도 플로우 설정을 바꿀 필요가 없습니다. 설치된 버전은 `/opt/nifi/nifi-current/jdbc/DRIVERS.txt`에 있습니다.
- `orai18n.jar`는 KO16MSWIN949 같은 UTF-8이 아닌 Oracle 문자셋에 필요합니다.
- **드라이버 추가/버전 변경**: `manifests/jdbc-drivers.yaml`에 `이름 URL sha256` 한 줄을 넣거나 고치고 `deploy.sh`를 다시 실행합니다(목록이 바뀌면 Pod가 재시작됨). 목록에서 뺀 JAR는 삭제됩니다.
- **인터넷이 없는 VM**: URL을 내부 미러(Nexus/Artifactory)로 바꾸세요. 받기에 실패하면 경고만 남기고 NiFi는 그대로 뜹니다. 확인: `$K logs deploy/nifi -c jdbc-drivers`
- 라이선스: MySQL Connector/J는 GPLv2(+FOSS 예외), Oracle은 Free Use Terms, Db2는 IBM 라이선스입니다. 이 repo에는 JAR가 없고, 배포할 때 각 배포처에서 받습니다.

## 배포 상태 확인

아래 예시는 `K` 변수를 씁니다. RHEL/Rocky/Amazon Linux는 sudo가 `/usr/local/bin`을 찾지 못하므로 k3s를 절대 경로로 씁니다(`sudo k3s ...`가 되는 환경이면 그대로 써도 됩니다).

```bash
K="sudo /usr/local/bin/k3s kubectl -n nifi"
```

### 한 번에 보기

```bash
$K get pods,pvc,svc,ingress -o wide
```

### Pod

```bash
$K get pods -o wide        # READY 2/2, STATUS Running 이 정상 (nifi + mcp 컨테이너)
$K describe pod -l app=nifi   # 기동이 안 될 때: 맨 아래 Events 확인
$K get events --sort-by=.lastTimestamp | tail -20
```

```
NAME                    READY   STATUS    RESTARTS   AGE
nifi-799d5b477f-6ch8b   2/2     Running   0          2m39s
```

첫 기동은 수 분 걸립니다. 그동안 `READY 1/2`나 `0/2`로 보이는 것은 정상입니다(startupProbe가 최대 10분 대기).

### PVC (데이터 볼륨)

```bash
$K get pvc
sudo /usr/local/bin/k3s kubectl get pv               # 실제 볼륨
sudo /usr/local/bin/k3s kubectl get storageclass     # local-path (default) 가 있어야 함
```

```
NAME        STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS
nifi-data   Bound    pvc-20eae22e-3321-43de-9e10-a62b10bd72af   10Gi       RWO            local-path
```

`STATUS Bound`가 정상입니다. local-path 볼륨은 VM의 `/var/lib/rancher/k3s/storage/` 아래에 있습니다(`sudo sh -c 'du -sh /var/lib/rancher/k3s/storage/*_nifi_*'`로 사용량 확인).

### Service와 Ingress

```bash
$K get svc
$K get ingress
$K describe ingress nifi                         # 경로(/nifi, /nifi-api ...)와 백엔드 확인
$K get serverstransport,middleware               # Traefik 설정 (백엔드 TLS 검증 생략, HTTPS 리다이렉트)
sudo /usr/local/bin/k3s kubectl -n kube-system get svc traefik   # Traefik이 80/443을 받는지
```

```
NAME                 CLASS     HOSTS   ADDRESS      PORTS   AGE
nifi                 traefik   *       10.0.8.192   80      2m41s
nifi-http-redirect   traefik   *       10.0.8.192   80      2m41s
```

`ADDRESS`는 VM의 사설 IP입니다(퍼블릭 IP는 AWS가 이 주소로 연결합니다). `PORTS`가 80으로 보이는 것은 kubectl 표시 방식 때문이며, `nifi` Ingress는 443(`websecure`)에서 동작합니다.

NiFi가 허용하는 Host(퍼블릭 IP가 들어 있어야 함):

```bash
$K exec deploy/nifi -c nifi -- grep nifi.web.proxy.host conf/nifi.properties
```

### Ingress 동작 확인 (VM에서)

보안 그룹과 무관하게 VM 안에서 Traefik을 직접 호출해 봅니다.

```bash
IP=<퍼블릭 IP>
curl -sk -o /dev/null -w '%{http_code}\n' --resolve $IP:443:127.0.0.1 https://$IP/nifi/   # 200
curl -s  -o /dev/null -w '%{http_code} %{redirect_url}\n' --resolve $IP:80:127.0.0.1 http://$IP/nifi/   # 301 https://...
```

여기서 200인데 브라우저에서 접속이 안 되면 AWS 보안 그룹(인바운드 443/80)을 확인하세요.

### 로그와 재시작

```bash
$K logs deploy/nifi -c nifi --tail 100        # NiFi 로그
$K logs deploy/nifi -c mcp --tail 100         # MCP 서버 로그
$K exec deploy/nifi -c mcp -- tail -n 20 /tmp/audit.log   # MCP 호출 감사 로그
$K rollout restart deploy/nifi                # 재시작 (비밀번호 변경 후에도 필요)
sudo /usr/local/bin/k3s kubectl -n kube-system logs deploy/traefik --tail 50   # Ingress 문제일 때
```

전체 점검은 `KUBECTL="sudo /usr/local/bin/k3s kubectl" ./scripts/verify.sh`로 합니다.

## 운영

- **비밀번호 변경**: `NIFI_PASSWORD=<새 비밀번호> KUBECTL="sudo k3s kubectl" ./scripts/deploy.sh` 후 `rollout restart deploy/nifi`.
- **NiFi 버전 변경**: `manifests/nifi-with-mcp.yaml`의 `apache/nifi:2.11.0`을 바꾸고 `deploy.sh`를 다시 실행합니다. 2.2.0과 2.11.0만 검증했습니다.
- **데이터**: NiFi의 리포지토리와 state는 PVC(`nifi-data`, 10Gi)에 있습니다. 플로우 정의(`flow.json.gz`)는 emptyDir에 있어서 **컨테이너 재시작에는 남지만 Pod가 새로 만들어지면 사라집니다.** 잃으면 안 되는 플로우는 NiFi Registry나 플로우 내보내기로 따로 보관하세요.
- **삭제**: `./scripts/uninstall.sh`는 배포만 지우고 데이터를 남깁니다. `--purge`는 네임스페이스와 데이터를 모두 지웁니다.

## 문제 해결

| 증상 | 원인과 조치 |
|---|---|
| `sudo: k3s: command not found` | RHEL/Rocky/Amazon Linux의 sudo `secure_path`에 k3s가 설치된 `/usr/local/bin`이 없음. 스크립트는 절대 경로를 자동으로 쓰지만, 직접 입력할 때는 `sudo /usr/local/bin/k3s kubectl ...`처럼 절대 경로를 쓰거나 `sudo visudo`로 `secure_path`에 `/usr/local/bin`을 추가하세요 |
| `mcp` 컨테이너 `ErrImagePull` / `ImagePullBackOff` | 이미지가 containerd에 없음. `build-on-vm.sh`(또는 `push-image.sh`)를 다시 실행하고 `sudo k3s ctr images ls \| grep nifipilot-plus`로 확인 |
| `exec format error` | VM과 이미지 아키텍처가 다름(방법 B). `uname -m`을 확인하고 `PLATFORM`을 맞춰 다시 빌드·전달하거나, VM에서 빌드하는 방법 A를 쓰세요 |
| `build-on-vm.sh`: `permission denied ... docker.sock` | 현재 사용자가 docker 그룹이 아님. `sudo usermod -aG docker $USER` 후 다시 로그인하거나 `sudo ./scripts/build-on-vm.sh` |
| `build-on-vm.sh`: git clone 실패 | VM에서 github.com으로 나가는 통신(443)이 막혀 있는지, `git`이 설치됐는지 확인 |
| 빌드 중 메모리 부족/느림 | 빌드는 NiFi를 올리기 전에 하세요(첫 설치). 이미 NiFi가 도는 VM이면 메모리 여유를 확인 |
| `CreateContainerConfigError` | `kubectl describe pod`의 Events 확인. Secret `nifi-credentials`가 없으면 `deploy.sh`를 실행하지 않은 것 |
| `nifi` 컨테이너가 `OOMKilled`로 반복 재시작 | VM 메모리 부족. 8GB 이상으로 올리거나 매니페스트의 `NIFI_JVM_HEAP_MAX`와 메모리 한도를 낮춤 |
| 브라우저에서 `Invalid host header` / 400 | 등록되지 않은 주소로 접속함. 퍼블릭 IP/도메인이면 `NIFI_PUBLIC_HOST=<값>`으로 `deploy.sh`를 다시 실행하고, 그 밖에는 `NIFI_WEB_PROXY_HOST`에 `host:port`를 추가 |
| `https://<퍼블릭 IP>/nifi` 접속 시간 초과 | AWS 보안 그룹에 인바운드 443(80)이 없음. VM에서 `curl -sk --resolve <IP>:443:127.0.0.1 https://<IP>/nifi/`가 200이면 Ingress는 정상 |
| `/nifi`가 404 (Traefik) | Ingress가 없음. `kubectl -n nifi get ingress` 확인, k3s를 `--disable traefik`으로 설치했다면 Traefik이 없음 |
| PVC가 `Pending` | `sudo k3s kubectl get sc`에 `local-path`가 있는지, 디스크 여유가 있는지 확인 |
| 첫 기동이 매우 느림 | 정상입니다. 이미지 다운로드와 초기화로 수 분 걸리며 startupProbe가 최대 10분 기다립니다 |
| Pod 안에서 쓰기 오류(Red Hat, SELinux enforcing) | `k3s-selinux` 설치 여부와 `ausearch -m avc -ts recent` 확인 |
| k3s 자체가 올라오지 않거나 Pod 네트워크 불통(Red Hat) | `sudo systemctl disable --now nm-cloud-setup.service nm-cloud-setup.timer` 후 재부팅, firewalld에서 `10.42.0.0/16`, `10.43.0.0/16`을 신뢰 영역에 추가 |

## 보안 주의

- MCP 엔드포인트(8000)에는 **인증이 없습니다.** Service는 ClusterIP이고, 접근은 port-forward와 SSH 터널로만 하세요. NodePort/Ingress/LoadBalancer로 노출하지 마세요.
- Ingress로 NiFi UI가 인터넷에 열립니다. 보안 그룹의 443/80 소스를 필요한 IP로 제한하고, 충분히 긴 비밀번호를 쓰세요.
- NiFi 비밀번호는 Secret에 저장되며 이 repo에는 없습니다. 스크립트가 임시 파일(권한 600)을 쓰고 끝나면 삭제합니다.
- `.gitignore`가 `dist/`, `*.tar`, `.env`를 제외합니다.

## 파일 구성

| 경로 | 역할 |
|---|---|
| `manifests/nifi-with-mcp.yaml` | Namespace, PVC, Deployment(JDBC 드라이버 init 컨테이너 + NiFi + MCP 사이드카), Service 2개 |
| `manifests/jdbc-drivers.yaml` | NiFi에 넣을 JDBC 드라이버 목록(URL, SHA-256)과 설치 스크립트 (ConfigMap) |
| `manifests/nifi-ingress.yaml` | Traefik Ingress: `https://<퍼블릭 IP>/nifi`, HTTP→HTTPS 리다이렉트 (MCP는 노출 안 함) |
| `ansible/` | Ansible 배포(방법 C): `site.yml`, 역할 `nifi_k3s`, 인벤토리/vault 예시 |
| `scripts/bootstrap-on-vm.sh` | **VM에서** 빌드 + 배포 + 검증을 한 번에 (방법 A) |
| `scripts/build-on-vm.sh` | **VM에서** nifipilot-plus를 clone·빌드(Docker/Podman)하고 k3s containerd에 임포트 |
| `scripts/build-image.sh` | 작업 PC에서 사이드카 이미지를 빌드해 `dist/*.tar`로 저장 (방법 B) |
| `scripts/push-image.sh` | 작업 PC에서 VM으로 복사하고 k3s containerd에 임포트 (방법 B) |
| `scripts/deploy.sh` | 네임스페이스와 Secret 생성, JDBC 드라이버 목록과 매니페스트 적용, 기동 대기 |
| `scripts/verify.sh` | 컨테이너 상태 확인, 사이드카 안에서 MCP 호출, JDBC 드라이버 확인 |
| `scripts/uninstall.sh` | 삭제 (`--purge`는 데이터까지) |

## 라이선스

Apache License 2.0. NiFi 이미지는 Apache NiFi 프로젝트의 것이고, MCP 서버는 [nifipilot-plus](https://github.com/edb-korea/nifipilot-plus)입니다.
