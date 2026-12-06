# Configuração

A precedência de configuração é: **flag de CLI → variável de ambiente → arquivo `.env` → default compilado**. Uma variável já exportada no ambiente ganha do arquivo, sempre. Em produção, use variáveis de ambiente.

## Onde o arquivo é procurado

O CLI lê **um** arquivo de ambiente. O primeiro candidato que existir vence, e **nada é mesclado**:

| Ordem | Candidato | Observação |
|---|---|---|
| 1 | o arquivo indicado por `CA_CLI_ENV_FILE` | Escape hatch explícito, por invocação. Se a variável estiver definida e o arquivo não puder ser lido, o CLI **falha** — nunca cai em silêncio para o próximo candidato. |
| 2 | `<raiz do repo>/.env` | O caminho de sempre, ao lado de `bin/`, independentemente do diretório de onde você invoca o CLI. **Pulado dentro de um PHAR**: ali ele resolveria para um `phar://…/.env` que ninguém pode criar. |
| 3 | `~/.config/conta-azul-cli/.env` | O arquivo do usuário, no mesmo diretório em que já moram `tokens.json` e o log. É o que torna um `ca` global utilizável. |

Mesclar candidatos tornaria `ca config set` ambíguo — gravou em qual arquivo? — e transformaria um arquivo esquecido num override parcial silencioso. A regra cabe numa frase de propósito, e `ca config path` imprime a decisão inteira, com o motivo de cada candidato ter vencido ou sido descartado:

```bash
ca config path
```

> **`getcwd()/.env` não é candidato, e isso é deliberado.** Se o diretório de trabalho entrasse na busca, rodar o `ca` de dentro de qualquer projeto alheio que tenha um `.env` faria o CLI absorver as variáveis daquele projeto — credenciais de terceiros, em silêncio, sem nada na saída indicando de onde vieram. `CA_CLI_ENV_FILE` cobre a mesma necessidade de forma explícita, por invocação, e aparece em `ca config path`.

## Configurando uma instalação global

Com o `ca` instalado como binário ([Instalação](instalacao.md)), não há repositório por perto e o candidato 3 é o que vale. Os comandos `ca config` funcionam **mesmo sem credencial nenhuma** — são o caminho para sair desse estado:

```bash
ca config init                        # cria ~/.config/conta-azul-cli/.env
ca config set CA_CLIENT_ID <id>
ca config set CA_CLIENT_SECRET <secret>
ca config show                        # confere o resultado
```

O arquivo nasce `0600`, dentro de um diretório `0700` — em Unix. No Windows, essa garantia não existe; veja [Permissões dos arquivos](#permissoes).

`ca config set` valida a chave contra a lista de variáveis conhecidas: um nome digitado errado é recusado na hora, em vez de virar uma linha no arquivo que nunca faz efeito.

**`init` e `set` não têm o mesmo alvo.** `ca config init` grava **sempre** em `~/.config/conta-azul-cli/.env`, mesmo que outro candidato esteja valendo — é a razão de ele existir. Já `ca config set` grava no arquivo **em vigor**, seja ele qual for. Num clone que tenha `.env` na raiz, `init` cria um segundo arquivo que só passa a valer quando o primeiro sair do caminho; `ca config path` mostra isso.

`ca config show` lista todas as variáveis com o valor efetivo e a origem de cada uma — `ambiente`, `arquivo` ou `default`. **A saída nunca contém segredo:** `CA_CLIENT_SECRET` e `CA_BOOTSTRAP_REFRESH_TOKEN` aparecem só como `(definido)` ou `(ausente)`, sem máscara parcial e sem opção para revelar. É o que torna essa saída segura para colar numa issue.

Os quatro comandos, com o que cada um responde: [Configuração na referência](../referencia/config.md).

## Configurando um clone

Num clone, o candidato 2 vence. Copie `.env.example` para `.env` e preencha as credenciais:

```bash
cp .env.example .env
```

## Variáveis

| Variável | Obrigatória | Default |
|---|---|---|
| `CA_CLIENT_ID` | sim | — |
| `CA_CLIENT_SECRET` | sim | — |
| `CA_REDIRECT_URI` | não | `https://conta-azul-cli.ddev.site:9876/callback` |
| `CA_SCOPE` | não | omitido da requisição |
| `CA_CALLBACK_CERT` | não | — |
| `CA_CALLBACK_KEY` | não | — |
| `CA_API_BASE_URL` | não | `https://api-v2.contaazul.com` |
| `CA_AUTH_BASE_URL` | não | `https://auth.contaazul.com` |
| `CA_AUTHORIZE_URL` | não | `{CA_AUTH_BASE_URL}/oauth2/authorize` |
| `CA_TOKEN_URL` | não | `{CA_AUTH_BASE_URL}/oauth2/token` |
| `CA_CALLBACK_TIMEOUT` | não | `300` (segundos) |
| `CA_CLI_TOKEN_PATH` | não | `~/.config/conta-azul-cli/tokens.json` |
| `CA_BOOTSTRAP_REFRESH_TOKEN` | não | — |
| `CA_CLI_ENV_FILE` | não | — (veja abaixo) |

`CA_CLI_ENV_FILE` é a única da lista que **só funciona no ambiente**, nunca dentro de um arquivo: ela *escolhe* o arquivo, então defini-la lá dentro jamais poderia fazer efeito. Por isso `ca config set` a recusa, e é `ca config path` que mostra seu valor.

`.env` e `tokens.json` **nunca** devem ser versionados.

## Permissões dos arquivos { #permissoes }

O CLI grava arquivos que carregam credencial:

| Arquivo | O que guarda |
|---|---|
| `~/.config/conta-azul-cli/.env` | `CA_CLIENT_SECRET` — e o `CA_BOOTSTRAP_REFRESH_TOKEN`, se você o definir ali |
| `~/.config/conta-azul-cli/tokens.json` | O access token e o **refresh token** do OAuth, a credencial de longa duração |
| `~/.config/conta-azul-cli/certs/` | A CA e a chave privada do certificado TLS do callback, gerados por `ca auth login` |

Em todos esses caminhos o CLI cria o diretório com `0700` e o arquivo com `0600`, e **reaplica a permissão a cada escrita**, não só na criação. Em Unix isso significa o que promete: nenhum outro usuário da máquina lê esses arquivos.

> **No Windows essa garantia não existe.** O `chmod` do PHP naquela plataforma só liga e desliga o atributo de somente-leitura — ele não escreve bits de modo POSIX, porque o sistema de arquivos não os tem. O código chama `chmod` em todas as plataformas e está correto; o que não existe no Windows é o efeito. Quem protege os arquivos ali são as ACLs do próprio perfil do usuário (`C:\Users\<você>`), que por padrão já barram os demais usuários locais.
>
> Numa máquina Windows de um usuário só, isso costuma ser suficiente. O que **não** é verdade é a garantia: num perfil com ACL afrouxada, numa pasta sincronizada para a nuvem ou num diretório compartilhado, não há um `0600` segurando a ponta. Se for o seu caso, restrinja o diretório à mão (`icacls`) ou mantenha as credenciais em variáveis de ambiente, fora de arquivo.
>
> A suíte de testes se comporta do mesmo jeito: em Windows, os casos que verificam bits de permissão são pulados explicitamente, em vez de afirmar algo que a plataforma não sustenta.

Uma ressalva sobre o caminho de clone: `cp .env.example .env` cria o arquivo com o que o seu `umask` mandar — tipicamente `0644`, legível por qualquer usuário da máquina. Só `ca config init` e `ca config set` aplicam `0600`. Num clone em máquina compartilhada, vale um `chmod 600 .env` depois de copiar.

## Sobre `CA_SCOPE`

Valores aceitos dependem do app registrado. O scope do app de produção é:

```bash
CA_SCOPE="openid profile aws.cognito.signin.user.admin"
```

O valor **precisa de aspas**: contém espaços, e o Dotenv rejeita valores não citados com espaço.

Nem todo scope serve: `financeiro` é recusado com `invalid_scope`. Se `CA_SCOPE` ficar indefinida, o parâmetro é omitido da requisição e o provedor aplica os escopos configurados no painel do app — também um caminho válido. Ao receber `invalid_scope` no login, o primeiro lugar a olhar é o valor no `.env`.

## `CA_AUTHORIZE_URL` e `CA_TOKEN_URL` andam em par

**Um authorization code só pode ser resgatado no servidor que o emitiu.** A
Conta Azul tem dois servidores de autorização, e cada aplicação pertence a um
deles. Os dois endpoints têm que ser do mesmo par:

| Aplicação | `CA_AUTHORIZE_URL` | `CA_TOKEN_URL` |
|---|---|---|
| Criada antes do Portal do Desenvolvedor atual (o default) | `https://auth.contaazul.com/oauth2/authorize` | `https://auth.contaazul.com/oauth2/token` |
| Criada no [Portal do Desenvolvedor](https://developers-portal.contaazul.com/) atual | `https://login.contaazul.com/#/oauth/authorize` | `https://api-v2.contaazul.com/oauth/token` |

O segundo par é o que a documentação oficial descreve, em
[Solicitar um Código de Autorização](https://developers.contaazul.com/requestingcode)
e [Trocar o código por tokens](https://developers.contaazul.com/changecode). É
também a URL que o portal mostra pronta nos detalhes da aplicação. Os defaults
seguem no primeiro par porque é nele que as instalações existentes estão.

Na prática, o `client_id` denuncia o servidor: o par do Cognito
(`auth.contaazul.com`) emite ids de 26 caracteres em minúsculas e dígitos; o
portal atual, de 48 caracteres com maiúsculas e minúsculas. Um `client_id` do
portal no `/oauth2/authorize` do Cognito é recusado logo no login, com
`error=invalid_request`.

> **Não misture os pares.** Autorizar em `login.contaazul.com` e trocar o code
> no `/oauth2/token` do Cognito é a combinação que engana: a tela de login
> funciona, exibe o nome do app e devolve um `code` no callback, mas a troca
> falha com **`invalid_grant`**, como se o código tivesse expirado. Já caímos
> nessa. Quando a troca falha assim, o erro do CLI aponta o par misturado e diz
> qual `CA_TOKEN_URL` combina com a autorização configurada.

Para uma aplicação do portal atual:

```dotenv
CA_AUTHORIZE_URL=https://login.contaazul.com/#/oauth/authorize
CA_TOKEN_URL=https://api-v2.contaazul.com/oauth/token
CA_SCOPE="openid profile aws.cognito.signin.user.admin"
```

## Callback OAuth com HTTPS

O provedor da Conta Azul **recusa `redirect_uri` em `http://localhost`**: exige HTTPS e um domínio real. O default compilado já é esse valor:

```
https://conta-azul-cli.ddev.site:9876/callback
```

`ca auth login` emite sozinho o certificado TLS em `~/.config/conta-azul-cli/certs/` e instala a CA no trust store do usuário (no macOS, o login keychain — pode pedir a senha da conta uma vez). Não depende de um checkout, de `.certs/` na raiz do repositório, nem de `mkcert`. É o que torna `brew install` + `ca auth login` suficiente numa máquina nova.

> **Não altere esse domínio.** O nome sugere uma dependência de DDEV que **não existe**: o projeto não usa DDEV, e `*.ddev.site` é apenas um wildcard DNS público apontando para `127.0.0.1`. A escolha é imposta pelo provedor — já tentamos trocar por um nome mais neutro e não funcionou. Ao registrar a aplicação com `conta-azul-cli.localtest.me`, que tem exatamente a mesma propriedade de DNS, o portal da Conta Azul respondeu **erro interno de servidor** e recusou o cadastro; com `ddev.site` aceitou. O critério de validação de domínio deles não é documentado, então vale o valor que funciona.

Registre exatamente esse `redirect_uri` no painel do app na Conta Azul.

`CA_CALLBACK_CERT` e `CA_CALLBACK_KEY` continuam valendo como override: se os dois arquivos existirem, o CLI usa-os e não mexe no trust store. Caminhos copiados de um checkout antigo que não existem nesta máquina são ignorados, e o CLI cai no par gerado. Sem as duas variáveis, o servidor de callback abre um socket TLS com o certificado gerado; um `CA_REDIRECT_URI` em `http://` (não o default) cai no modo `http://` simples.
