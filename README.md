# VDO Ninja Local (via Docker)

Este projeto roda uma instância local do [VDO.Ninja](https://vdo.ninja/) com suporte a HTTPS usando certificados gerados localmente com [`mkcert`](https://github.com/FiloSottile/mkcert).

---

## ✅ Requisitos

- Docker
- Docker Compose
- mkcert

---

## ⚠️ Observação para usuários Windows

Para instalar o `mkcert`, você precisa do **Chocolatey**.

### 🔧 Como instalar o Chocolatey:

1. **Abra o PowerShell como administrador**
   - Menu Iniciar → PowerShell → Clique com o direito → **Executar como administrador**

2. **Rode o seguinte comando inteiro no PowerShell:**
```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; `
[System.Net.ServicePointManager]::SecurityProtocol = `
[System.Net.ServicePointManager]::SecurityProtocol -bor 3072; `
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

## ⚙️ Como rodar

### 1. Instale o `mkcert`

No Windows (via Chocolatey):

```powershell
choco install mkcert -y
mkcert -install
```

### 2. Gere os certificados

No diretório raiz do projeto:

```powershell
mkcert vdo-local.ninja
mkdir certs
mv vdo-local.ninja*.pem certs/
```

Isso vai gerar dois arquivos dentro da pasta certs/:

- vdo-local.ninja.pem
- vdo-local.ninja-key.pem

### 3. Configure o domínio local

**Opção 1 – Via roteador**
Configure seu DNS local para apontar vdo-local.ninja para o IP da máquina que está rodando o Docker (ex: 192.168.1.4).

**Opção 2 – Via hosts (manual)**
Abra o arquivo C:\Windows\System32\drivers\etc\hosts como administrador e adicione:

```
192.168.1.4 vdo-local.ninja
```

### 4. Suba os containers

```powershell
docker-compose up -d
```

### 5. Acesse no navegador

Abra o navegador e vá para:

```
https://vdo-local.ninja
```

#### 📁 Estrutura do projeto

```lua
.
├── certs/                       # Contém os certificados locais (não vai pro Git)
│   ├── vdo-local.ninja.pem
│   └── vdo-local.ninja-key.pem
├── docker-compose.yml
├── nginx.conf
└── README.md
```

#### 📌 Notas

O NGINX faz proxy reverso para o container umlatt/vdo.ninja.

Certificados locais só funcionam em máquinas que instalaram a CA do mkcert.
