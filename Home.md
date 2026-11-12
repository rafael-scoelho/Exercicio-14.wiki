# Documentação Técnica — Exercício 14

Bem-vindo ao Wiki do nosso grupo. Esta documentação está dividida em três guias práticos sobre virtualização, administração de sistemas Linux e controlo de versões.

## Índice de Conteúdos
1. **VirtualBox:** Instalação, criação, configuração e clonagem de máquinas virtuais.
2. **Administração Básica de Linux:** Comandos essenciais, gestão de ficheiros e utilizadores.
3. **Controlador de Versões Git:** Configuração inicial, repositórios, commits e merges.

---
*Utilize o menu lateral direito para navegar entre as páginas.*
---
# Guia de Implementação de Máquinas Virtuais (VirtualBox)

Este documento explica como instalar o VirtualBox e gerir máquinas virtuais em ambientes Windows e Linux.

## 1. Instalação do VirtualBox

### No Windows
1. Aceda ao site oficial da Oracle VirtualBox e descarregue o instalador para **Windows hosts** (`.exe`).
2. Execute o ficheiro descarregado e siga os passos do assistente de instalação com as opções predefinidas.
3. Conclua a instalação e reinicie o computador, caso seja solicitado.

### No Linux (Ubuntu / Debian)
Abra o terminal e execute os seguintes comandos para atualizar os repositórios e instalar o programa:

```bash
sudo apt update
sudo apt install virtualbox -y
```

---

## 2. Criação de uma Máquina Virtual
1. Abra o VirtualBox e clique no botão **Novo** (ou `Ctrl + N`).
2. **Nome e Sistema Operativo:** Atribua um nome à máquina (ex: `Ubuntu-Server`), escolha a pasta de destino e selecione o tipo e a versão do sistema operativo.
3. **Memória RAM:** Defina a quantidade de memória a alocar (recomenda-se pelo menos `2048 MB` para sistemas modernos, mantendo o indicador na zona verde).
4. **Disco Rígido Virtual:** Selecione **Criar um novo disco rígido virtual agora**, escolha o formato **VDI (VirtualBox Disk Image)**, opte por **Dinamicamente alocado** e defina o tamanho (ex: `20 GB`).

---

## 3. Configurações Essenciais
Antes de iniciar a máquina pela primeira vez, selecione-a e clique em **Configurações**:

* **Sistema > Processador:** Aumente para 2 CPUs se o computador anfitrião o permitir, garantindo melhor desempenho.
* **Armazenamento:** Clique no ícone de disco vazio (*Vazio*) em *Controladora: IDE*, clique no ícone do CD à direita e selecione **Escolher um ficheiro de disco** para carregar a imagem `.iso` do sistema operativo.
* **Rede:** 
  * **NAT:** Permite que a máquina virtual aceda à internet através da ligação do computador principal.
  * **Placa em Modo Bridge:** Faz com que a máquina virtual receba um endereço IP próprio na rede local, como se fosse um computador físico independente.

---

## 4. Clonagem e Snapshots

### Snapshots (Instantâneos)
Um *Snapshot* guarda o estado exato da máquina num determinado momento.
1. No menu da máquina, aceda a **Snapshots** e clique em **Tirar**.
2. Dê um nome e uma descrição. Se alguma configuração falhar no futuro, pode restaurar este estado rapidamente.

### Clonagem de Máquinas
A clonagem cria uma cópia exata de uma máquina virtual já configurada (a máquina deve estar **desligada**):
1. Clique com o botão direito do rato sobre a máquina e selecione **Clonar**.
2. Atribua um nome ao clone e escolha a política de endereços MAC (recomenda-se *Gerar novos endereços MAC para todas as placas de rede*).
3. Escolha o tipo de clone:
   * **Clone Completo:** Cria uma cópia totalmente independente da máquina original. Ocupa mais espaço em disco.
   * **Clone Ligado:** Depende dos ficheiros de disco da máquina original para funcionar. Ocupa muito menos espaço e é criado mais depressa.
---

# Administração Básica de Linux

Guia de referência rápida para gestão de ficheiros, utilizadores e pacotes através do terminal Linux.

## 1. Navegação e Gestão de Ficheiros
Comandos fundamentais para operar no sistema de ficheiros:

* `pwd` — Mostra o caminho completo do diretório atual.
* `ls -la` — Lista todos os ficheiros e pastas, incluindo os ocultos e as respetivas permissões.
* `cd /caminho/pasta` — Muda para o diretório indicado (`cd ..` recua um nível).
* `mkdir nome_pasta` — Cria uma nova pasta.
* `cp origem destino` — Copia ficheiros ou pastas (use `cp -r` para pastas).
* `mv origem destino` — Move ou renomeia ficheiros e pastas.
* `rm ficheiro` — Apaga um ficheiro (use `rm -rf pasta` para apagar pastas sem pedir confirmação).

---

## 2. Gestão de Utilizadores e Grupos
A criação e administração de contas exige privilégios de administrador (`sudo`).

### Criar e Gerir Utilizadores
* **Criar um novo utilizador** (cria também a pasta pessoal em `/home/`):
  ```bash
  sudo adduser nome_utilizador
  ```
* **Alterar a palavra-passe** de um utilizador existente:
  ```bash
  sudo passwd nome_utilizador
  ```
* **Apagar um utilizador** (e a sua pasta pessoal com `-r`):
  ```bash
  sudo userdel -r nome_utilizador
  ```

### Gestão de Grupos
* **Criar um novo grupo:**
  ```bash
  sudo groupadd nome_grupo
  ```
* **Adicionar um utilizador a um grupo** (ex: dar permissões de administrador com o grupo `sudo`):
  ```bash
  sudo usermod -aG nome_grupo nome_utilizador
  ```

---

## 3. Permissões e Atualização do Sistema

### Permissões de Ficheiros
* **Alterar permissões** (`755` dá permissão total ao dono e de leitura/execução aos restantes):
  ```bash
  chmod 755 script.sh
  ```
* **Alterar o proprietário** de um ficheiro ou pasta:
  ```bash
  sudo chown utilizador:grupo ficheiro.txt
  ```

### Atualização de Pacotes (Debian / Ubuntu)
Para manter o sistema seguro e atualizado, execute regularmente:
```bash
sudo apt update && sudo apt upgrade -y
```
---
# Guia Básico do Controlador de Versões Git

Este documento descreve os passos essenciais para instalar, configurar e trabalhar com repositórios Git.

## 1. Instalação e Configuração Inicial

### Instalação
* **No Linux (Ubuntu/Debian):**
  ```bash
  sudo apt update
  sudo apt install git -y
  ```
* **No Windows:** Descarregue e instale o **Git for Windows** a partir do site oficial (`git-scm.com`).

### Configuração de Identidade
Após a instalação, defina o nome e o e-mail que ficarão registados nos seus *commits*:

```bash
git config --global user.name "O Teu Nome"
git config --global user.email "teu.email@exemplo.com"
```

Para verificar se as configurações foram aplicadas:
```bash
git config --list
```

---

## 2. Criação de Repositórios e Commits

### Iniciar ou Clonar um Repositório
* **Criar um repositório novo** numa pasta local:
  ```bash
  git init
  ```
* **Descarregar um repositório existente** do GitHub:
  ```bash
  git clone https://github.com
  ```

### Ciclo Básico de Trabalho
1. **Verificar o estado** dos ficheiros modificados:
   ```bash
   git status
   ```
2. **Adicionar ficheiros** à área de preparação (*Staging Area*):
   ```bash
   git add nome_do_ficheiro
   # Ou para adicionar todas as alterações de uma vez:
   git add .
   ```
3. **Gravar as alterações** no histórico local (*Commit*):
   ```bash
   git commit -m "Adiciona documentação inicial do projeto"
   ```
4. **Enviar alterações** para o repositório remoto (GitHub):
   ```bash
   git push origin main
   ```

---

## 3. Ramificações (Branches) e Fusões (Merges)
O uso de *branches* permite desenvolver novas funcionalidades sem afetar o código principal (`main`).

1. **Criar e mudar para um novo branch:**
   ```bash
   git checkout -b feature-login
   ```
2. **Listar todos os branches** existentes:
   ```bash
   git branch
   ```
3. **Unir alterações (Merge):** Após concluir e fazer *commit* do trabalho no novo branch, regresse ao branch principal e integre as alterações:
   ```bash
   git checkout main
   git merge feature-login
   ```
4. **Apagar o branch secundário** após a fusão estar concluída:
   ```bash
   git branch -d feature-login
   ```
