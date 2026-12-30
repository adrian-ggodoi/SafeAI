# SafeAI — Detector de Spam com Inteligência Artificial

O **SafeAI** é uma aplicação web desenvolvida para analisar conteúdos de e-mails e identificar possíveis mensagens de spam, phishing e tentativas de golpe utilizando inteligência artificial.

A aplicação permite que o usuário envie o texto de um e-mail e imagens relacionadas à mensagem. A partir dessas informações, a inteligência artificial realiza uma análise e apresenta uma classificação, um nível de risco e uma explicação dos sinais identificados.

## Funcionalidades

- Análise de textos de e-mails utilizando inteligência artificial.
- Envio de imagens relacionadas ao conteúdo do e-mail.
- Identificação de possíveis sinais de spam, phishing e golpes.
- Classificação do e-mail em três categorias:
  - **Spam**
  - **Suspeito**
  - **Legítimo**
- Avaliação do nível de risco:
  - **Baixo**
  - **Médio**
  - **Alto**
- Apresentação de uma explicação sobre o resultado da análise.

## Tecnologias utilizadas

**Frontend**
- HTML5
- CSS3
- JavaScript

**Backend**
- Node.js
- Express.js
- Multer

**Inteligência Artificial**
- Groq API
- Modelo de IA configurado no backend: `qwen/qwen3.8-27b`

**Outras ferramentas**
- dotenv — gerenciamento de variáveis de ambiente.

## Estrutura do projeto

```text
SafeAI/
│
├── public/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── server.js
├── package.json
├── package-lock.json
├── .env.example
├── .gitignore
└── README.md
```

## Como executar o projeto

### 1. Pré-requisitos

Antes de iniciar, é necessário ter instalado:

- [Node.js](https://nodejs.org/) — recomenda-se uma versão LTS.
- npm — normalmente instalado junto com o Node.js.
- Uma chave de API da [Groq](https://console.groq.com/).

### 2. Baixar o projeto

Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/SafeAI.git
```

Entre na pasta:

```bash
cd SafeAI
```

### 3. Instalar as dependências

Execute no terminal:

```bash
npm install
```

Esse comando instala as dependências necessárias para executar o backend.

### 4. Configurar a chave da API

Na pasta principal do projeto, crie um arquivo chamado `.env`.

Utilize o arquivo `.env.example` como referência e configure:

```env
GROQ_API_KEY=sua_chave_da_api
PORT=3000
```

Substitua `sua_chave_da_api` pela sua própria chave de API da Groq.

A chave é necessária para que o sistema consiga realizar as análises utilizando inteligência artificial.

**Importante:** o arquivo `.env` contém informações privadas e não deve ser enviado ao GitHub. Cada pessoa que executar o projeto deverá configurar sua própria chave.

### 5. Iniciar o servidor

Execute:

```bash
npm start
```

Quando o servidor iniciar corretamente, será exibida uma mensagem semelhante a:

```text
SafeAI rodando em http://localhost:3000
```

### 6. Acessar a aplicação

Abra o navegador e acesse:

http://localhost:3000

## Como utilizar

1. Acesse a aplicação pelo navegador.
2. Na área **Texto do e-mail**, cole o conteúdo da mensagem que deseja analisar.
3. Se desejar, adicione imagens relacionadas ao e-mail.
4. Clique em **Analisar e-mail**.
5. Aguarde o processamento realizado pela inteligência artificial.
6. Consulte o resultado apresentado na tela.

O sistema exibirá a classificação da mensagem, o nível de risco e uma explicação dos possíveis sinais identificados.

## Limites de envio

- Texto do e-mail: até 20.000 caracteres.
- Quantidade de imagens: até 3 por análise.
- Tamanho máximo: 5 MB por imagem.
- Formatos aceitos: arquivos de imagem.

## Segurança e observações

- A chave da API deve permanecer armazenada no arquivo `.env`.
- Não compartilhe credenciais ou informações privadas no repositório.
- A análise realizada pela inteligência artificial pode apresentar erros ou interpretações incorretas.
- O resultado deve ser utilizado como auxílio na identificação de mensagens suspeitas, e não como garantia absoluta de segurança.

## Objetivo acadêmico

O SafeAI foi desenvolvido como projeto durante a formação técnica em **Desenvolvimento de Sistemas na ETEC**, com o objetivo de aplicar conhecimentos de desenvolvimento web, programação JavaScript, criação de APIs e integração com serviços de inteligência artificial.

---

**SafeAI — Tecnologia e inteligência artificial aplicadas à identificação de e-mails suspeitos.**
