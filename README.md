# Laboratório Amazon S3 — Básico, Avançado e Acesso a Logs

Projeto de aprendizado prático realizado como **atividade da Escola da Nuvem**, com foco em organização, segurança, rastreabilidade e otimização de custos no **Amazon S3**.

> Este repositório documenta minha prática de estudo. Todos os prints são de autoria própria e foram revisados antes da publicação; nenhum e-mail, ID de conta ou credencial é exposto aqui.

## Objetivos

- Criar buckets no **Amazon S3** seguindo configurações recomendadas de segurança.
- Ativar e utilizar o **versionamento** para manter múltiplas versões de um objeto.
- Configurar **regras de ciclo de vida** para transição e expiração de objetos.
- Gerar **URLs pré-assinadas** para compartilhamento temporário e seguro.
- Ativar e consultar **logs de acesso** em um bucket dedicado.

## Requisitos

- Conta ativa na AWS (conta de laboratório fornecida pela Escola da Nuvem).
- Navegador web atualizado.
- Permissões de IAM para utilizar o Amazon S3.
- Um arquivo local para os testes (neste lab, `Lab9.txt`).
- Familiaridade básica com o Console de Gerenciamento da AWS.

## Cenário

Você é responsável pela gestão de armazenamento na nuvem de uma empresa. A missão é manter os dados organizados, protegidos e com custos sob controle, aplicando boas práticas de versionamento, automação de ciclo de vida e monitoramento de acessos no Amazon S3.

## Arquitetura

![Arquitetura do laboratório Amazon S3](images/arquitetura-s3.svg)

- **Bucket principal:** armazena os objetos, com versionamento, regra de ciclo de vida e criptografia SSE-S3.
- **Bucket de logs:** recebe os registros de acesso ao servidor gerados pelo bucket principal.
- **URL pré-assinada:** permite que um usuário externo acesse um objeto específico por tempo limitado, sem credenciais AWS.

## Passo a passo

### 1. Criar o bucket principal

1. Acessar o Console da AWS e abrir o serviço **S3**.
2. Clicar em **Criar bucket**.
3. Informar um nome único globalmente, por exemplo `bucket-<seu-nome>-<numero>`.
4. Manter a região definida pelo instrutor.
5. Configurar:
   - **Propriedade do objeto:** ACLs desabilitadas (recomendado).
   - **Bloquear todo o acesso público:** habilitado.
   - **Versionamento:** desativado neste primeiro momento (será ativado depois).
   - **Criptografia padrão:** SSE-S3 (chaves gerenciadas pelo Amazon S3).
   - **Bloqueio de objeto:** desativado.
6. Revisar e clicar em **Criar bucket**.

### 2. Upload inicial e versionamento

1. Criar na Área de Trabalho o arquivo `Lab9.txt` com o conteúdo `Versão 1`.
2. Abrir o bucket criado e clicar em **Fazer upload**.
3. Adicionar o `Lab9.txt` e concluir o upload.
4. Acessar a aba **Propriedades** → **Versionamento de bucket** → **Editar**.
5. Selecionar **Ativar** e clicar em **Salvar alterações**.
6. Editar o `Lab9.txt` local, acrescentando `Versão 2`, e fazer um novo upload.
7. Na aba **Objetos**, marcar **Mostrar versões** para visualizar as duas versões do arquivo.

> O download de uma versão antiga não a torna atual automaticamente. Para restaurá-la como versão mais recente, é necessário baixá-la e fazer um novo upload.

### 3. Regra de ciclo de vida

1. No bucket, acessar **Gerenciamento** → **Regras de ciclo de vida** → **Criar regra de ciclo de vida**.
2. Informar um nome descritivo, como `MoverParaGlacierApos30Dias`.
3. Selecionar **Aplicar a todos os objetos no bucket** e confirmar o reconhecimento.
4. Em **Ações de regras de ciclo de vida**, marcar:
   - **Transição de versões atuais de objetos entre classes de armazenamento**.
   - **Expirar versões atuais de objetos**.
5. Confirmar o reconhecimento do custo de transição por solicitação.
6. Configurar a transição para **Glacier Flexible Retrieval** após **30 dias** (classe usada no laboratório).
7. Configurar a expiração para **31 dias** (um dia após a transição).
8. Revisar e clicar em **Criar regra**.

A ideia é reduzir custos movendo objetos pouco acessados para uma classe mais econômica e, depois, removendo os que não são mais necessários.

### 4. Gerar uma URL pré-assinada

1. Na aba **Objetos**, desmarcar **Listar versões** e abrir o `Lab9.txt` mais recente.
2. Clicar em **Ações** → **Compartilhar com um URL pré-assinado**.
3. Definir a expiração em **1 minuto** e clicar em **Criar URL pré-assinado**.
4. Copiar o link e abri-lo em uma janela anônima/privada do navegador.
5. Confirmar que o arquivo pode ser acessado e que o link deixa de funcionar após o tempo definido.

### 5. Bucket de logs e registro de acesso ao servidor

1. Voltar ao console do S3 e clicar em **Criar bucket**.
2. Criar um segundo bucket, por exemplo `s3-access-logs-<seu-nome>`.
3. No bucket principal, acessar **Propriedades** → **Registro em log de acesso ao servidor** → **Editar**.
4. Selecionar **Ativar** e escolher o bucket de logs como destino.
5. Salvar as alterações.
6. Fazer um novo upload no bucket principal para gerar atividade.
7. Aguardar a entrega dos logs — a AWS informa que esse processo é eventual e pode levar de 1 a 2 horas.
8. Acessar o bucket de logs e conferir os registros gerados.

## Evidências da avaliação

### 1. Buckets criados — 25 pontos

Print dos buckets principal e de logs criados no Amazon S3.

![Print dos buckets criados](images/buckets-criados.png)

### 2. Versionamento ativado — 25 pontos

Print da tela de versionamento do bucket com a opção **Ativar** selecionada.

![Print do versionamento ativado](images/versionamento-ativado.png)

### 3. Registro em log de acesso ao servidor ativado — 25 pontos

Print do registro de acesso habilitado, apontando para o bucket de logs.

![Print do registro em log de acesso ao servidor ativado](images/log-acesso-ativado.png)

### 4. Regra de ciclo de vida criada — 25 pontos

Print da regra de ciclo de vida configurada e habilitada no bucket.

![Print da regra de ciclo de vida criada](images/regra-ciclo-vida.png)

## Boas práticas aplicadas

- **Bloquear acesso público** ao bucket, expondo objetos apenas quando necessário.
- **Criptografia SSE-S3** para proteção dos dados em repouso.
- **Versionamento** para recuperar versões anteriores após alterações ou exclusões.
- **Ciclo de vida** para automatizar transições e expiração, reduzindo custos.
- **URL pré-assinada com expiração curta** para compartilhamentos pontuais.
- **Bucket separado para logs**, facilitando auditoria e rastreabilidade.
- **Nunca versionar credenciais** ou arquivos com dados sensíveis.

## Limpeza do ambiente

Ao concluir o laboratório, vale remover os recursos criados para evitar custos desnecessários:

- Excluir os objetos e as versões dos buckets.
- Excluir as regras de ciclo de vida, se necessário.
- Excluir os buckets principal e de logs.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    ├── arquitetura-s3.svg
    ├── buckets-criados.png
    ├── versionamento-ativado.png
    ├── log-acesso-ativado.png
    └── regra-ciclo-vida.png
```

## Créditos

Atividade prática realizada como parte do meu aprendizado na **Escola da Nuvem**. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras.

---

**Data da atividade:** 01 de outubro de 2026.
