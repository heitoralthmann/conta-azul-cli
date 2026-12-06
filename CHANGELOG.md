# Changelog

Todas as mudanças notáveis deste projeto são documentadas neste arquivo.

O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/),
e este projeto segue [Semantic Versioning](https://semver.org/lang/pt-BR/).
A política de versionamento do enum `kind` do envelope de erro está descrita
no [contrato de saída](docs/guia/contrato-de-saida.md).

## [Unreleased]

## [0.20.1] - 2026-12-06

### Fixed

- **O aviso de par misturado deixou de acusar o par do Portal do
  Desenvolvedor.** Num `invalid_grant` da troca do código, o CLI avisava sempre
  que `CA_AUTHORIZE_URL` e `CA_TOKEN_URL` estivessem em hosts diferentes. O par
  que a documentação oficial descreve para as aplicações do portal atual
  (`login.contaazul.com/#/oauth/authorize` com
  `api-v2.contaazul.com/oauth/token`) fica em dois hosts por desenho, e recebia
  o aviso errado. O CLI agora conhece os dois servidores de autorização da
  Conta Azul: só avisa quando o par está de fato misturado e diz qual
  `CA_TOKEN_URL` combina com a autorização configurada. Para um servidor
  desconhecido, continua comparando os hosts.

### Docs

- **Os dois pares de endpoints OAuth estão documentados.** A configuração
  dizia para nunca usar `login.contaazul.com/#/oauth/authorize`. Isso vale
  contra o `/oauth2/token` do Cognito, mas é exatamente o endpoint das
  aplicações criadas no Portal do Desenvolvedor atual, cujo `client_id` o
  Cognito recusa com `invalid_request`. `docs/guia/configuracao.md`, o
  `.env.example` e o modelo do `ca config init` passam a mostrar os dois pares e
  como saber qual usar. Os defaults não mudam.

## [0.20.0] - 2026-12-06

### Changed

- **Aceita Symfony 7.4 além do 8.x.** `symfony/console`, `dotenv`,
  `http-client` e `yaml` passam a `^7.4 || ^8.0`. O pacote não instalava em
  projetos presos ao Symfony 7.4, como o Drupal 11: o Composer resolvia em
  silêncio a v0.1.0, última versão que ainda aceitava o 7. A camada de API só
  depende de `symfony/http-client-contracts`, e a suíte e o PHPStan passam nas
  duas versões. O `composer.lock` continua no 8, que é o que vai no PHAR e no
  Homebrew; um job novo no CI resolve o 7.4 e roda testes e análise estática
  contra ele.

### Security

- **`symfony/http-client` 8.1.13**, fora do alcance da
  [CVE-2026-133758](https://symfony.com/cve-2026-133758) e da
  [CVE-2026-134792](https://symfony.com/cve-2026-134792). A constraint sobe
  para `^7.4.24 || ^8.1.12`, então nenhum projeto que instale o pacote resolve
  uma versão afetada, seja qual for o major. O job `audit` estava vermelho no
  `main` desde 30/11 por causa delas.

## [0.19.4] - 2026-08-28

### Changed

- **`--version` passa a reportar só o número.** A saída era `ca 0.19.3`: o
  Symfony Console monta a versão longa concatenando o nome da aplicação, e o
  nome aqui é justamente `ca`. Para quem lê, o prefixo é ruído; para quem
  automatiza, é um campo a mais para descartar antes de comparar com um
  semver. Passa a sair `0.19.4`, e nada no repositório dependia do formato
  antigo.

## [0.19.3] - 2026-08-26

### Fixed

- **`auth login` deixou de depender de `.certs/` num checkout local.** O
  Homebrew instala o PHAR, não o repositório, então numa máquina nova
  `brew install` não bastava para reautenticar: o callback HTTPS procurava
  certificados que só existiam ao lado de `bin/`. O comando agora emite uma
  CA e um certificado em `~/.config/conta-azul-cli/certs/` e instala a CA no
  trust store do usuário. O default compilado de `CA_REDIRECT_URI` passa a
  ser `https://conta-azul-cli.ddev.site:9876/callback`, que é o valor que o
  portal da Conta Azul aceita. `CA_CALLBACK_CERT` / `CA_CALLBACK_KEY`
  continuam como override; caminhos apontando para um checkout que não
  existe nesta máquina são ignorados.

## [0.19.2] - 2026-08-26

### Fixed

- **`financeiro alteracoes` não paginava.** A API aceita `pagina` e
  `tamanho_pagina` (iguais às outras listagens financeiras), mas o comando
  não expunha `--pagina`/`--tamanho-pagina` e o cliente nem mandava os
  parâmetros. Passa a enviar os dois, com o mesmo default do restante do
  CLI (`1` / `50`).

### Changed

- **Requisito mínimo de PHP subiu de 8.4 para 8.4.1.** O código do CLI não
  precisa de nada que só exista no 8.4.1 — quem exige é o PHPUnit 13, adotado
  junto com as outras atualizações de ferramentas de desenvolvimento. Declarar
  `^8.4` enquanto o `require-dev` exige `>= 8.4.1` deixava um install de
  desenvolvimento em 8.4.0 exato falhar na resolução em vez de na validação,
  então o piso passou a dizer a verdade. Para quem só instala o CLI o efeito é
  nulo na prática: o `require-dev` não é resolvido, e o 8.4.1 substituiu o
  8.4.0 na sequência.

## [0.19.1] - 2026-08-22

### Fixed

- **A receita de instalação pelo Homebrew estava incompleta.** O Homebrew 6 não
  carrega fórmula de tap não oficial sem consentimento explícito, então
  `brew tap` + `brew install` parava em `Refusing to load formula ... from
  untrusted tap`. A documentação passa a trazer o
  `brew trust --formula heitoralthmann/tap/conta-azul-cli` — recorte na fórmula,
  não no tap inteiro, para que uma fórmula futura não seja aceita sem revisão.

## [0.19.0] - 2026-08-22

### Added

- **Publicado no Packagist** como
  [`heitoralthmann/conta-azul-cli`](https://packagist.org/packages/heitoralthmann/conta-azul-cli):
  `composer global require heitoralthmann/conta-azul-cli`. A documentação
  prometia esse canal desde a v0.1.0 e agora ele existe — com a ressalva dita em
  voz alta de que `composer global` compartilha o espaço de dependências com as
  outras ferramentas globais, coisa que o PHAR e o Homebrew não fazem.

- **Atestação de proveniência nos artefatos da release.** Cada `.phar` publicado
  passa a carregar uma declaração assinada, via Sigstore, ligando o digest do
  arquivo ao workflow, ao repositório e ao commit que o construíram. Confere-se
  com `gh attestation verify conta-azul-cli.phar --repo heitoralthmann/conta-azul-cli`.
  A documentação diz o que isso prova — que o binário saiu daqui — e o que não
  prova: a atestação é emitida pela identidade do workflow, não pela minha, e
  não existe assinatura GPG do autor sobre o artefato.
- **Guarda para o secret do tap.** Um `HOMEBREW_TAP_TOKEN` ausente e um vazio
  chegavam iguais ao `actions/checkout`, que respondia aos dois com `Input
  required and not supplied: token`. O job agora falha antes, dizendo a causa.
  Não é hipótese: foi como a v0.18.0 terminou com o tap uma versão atrás.

### Changed

- **`composer.json` passa a declarar `type: library`.** `project` sinaliza
  "instale com `create-project`", o oposto do que se quer de uma ferramenta
  instalada globalmente. Preparação para a publicação no Packagist; `support.docs`
  passa a apontar para o site da documentação.

## [0.18.0] - 2026-08-22

### Added

- **Tap do Homebrew.** `brew tap heitoralthmann/tap && brew install
  conta-azul-cli` instala o mesmo `.phar` que a release publica, com PHP 8.4+
  resolvido como dependência da fórmula em vez de pré-requisito documentado, e
  `brew upgrade` no lugar de repetir o `curl`/`shasum`/`install` a cada versão.
  A fórmula vive em [`heitoralthmann/homebrew-tap`](https://github.com/heitoralthmann/homebrew-tap)
  e instala dois nomes para o mesmo wrapper: `ca`, o da documentação, e
  `conta-azul-cli`, para quando `ca` já estiver ocupado no `PATH`.
- **`release.yml` atualiza o tap sozinho.** Um job novo reescreve `url` e
  `sha256` da fórmula a cada tag `v*`, a partir do checksum que o job de build
  já calculava sobre o artefato publicado. O passo tem guarda: `sed` não falha
  quando o padrão não casa, então o job confere que as duas linhas mudaram de
  fato antes de commitar — sem isso, uma reformatação da fórmula viraria um
  no-op verde e o tap ficaria para trás em silêncio.

## [0.17.1] - 2026-08-21

Nada mudou em `src/`: esta versão corrige documentação, endurece a publicação
e conserta asserções de teste que não valiam no Windows.

### Fixed

- **`posix` não é obrigatória**, ao contrário do que o README e o guia de
  instalação afirmavam. Ela está em `suggest`, toda chamada a ela é guardada
  por `function_exists`, e a matriz de CI a omite de propósito no Windows —
  onde a extensão não existe. A documentação exigia justamente na plataforma
  em que a exigência é impossível de satisfazer.
- **As asserções de permissão agora dizem a verdade no Windows.** O `chmod` do
  PHP naquela plataforma só alterna o atributo de somente-leitura, então
  `0600`/`0700` nunca são gravados. O código sempre esteve certo; os testes é
  que afirmavam algo que a plataforma não sustenta, e quebravam nas duas pernas
  Windows da matriz.

### Added

- **Seção de Windows no guia de instalação**, que antes não existia: rodar o
  PHAR com `php`, o shim `ca.cmd`, `Get-FileHash` no lugar de `shasum`, e o
  aviso de que os scripts de build são bash e pedem WSL ou Git Bash.
- **Documentada a ressalva de permissões**: em Unix o `0600` do `.env` e do
  `tokens.json` significa o que promete; no Windows a proteção fica por conta
  das ACLs do perfil. Documentado também que `cp .env.example .env` cria o
  arquivo com o `umask` do usuário — tipicamente `0644` —, e que só
  `ca config init` e `ca config set` aplicam `0600`.

### Changed

- **A release passou a depender dos mesmos checks que guardam a `main`.** Uma
  tag disparava `release.yml` sozinha: na v0.17.0 o artefato foi publicado
  enquanto o job de testes ficava vermelho no Windows.
- **Uma tag só publica se apontar para um commit contido em `main`.** Tags
  vivem em `refs/tags/*`, que nenhuma regra de proteção de branch alcança, de
  modo que um `git tag` em qualquer commit local disparava uma release a partir
  de código que nunca passou pelo histórico revisado. Os checks de qualidade
  provavam que o código era bom, nunca que era o código revisado.

## [0.17.0] - 2026-08-21

Desamarra o CLI do diretório do projeto. As credenciais deixam de precisar
morar em `<raiz do repo>/.env`, e o PHAR volta como canal de distribuição —
desta vez com o defeito que o inutilizava corrigido **antes** de o pipeline ser
religado.

### Added

- **Search path para o arquivo de ambiente.** A ordem é `CA_CLI_ENV_FILE` →
  `<raiz do repo>/.env` → `~/.config/conta-azul-cli/.env`, e **o primeiro que
  existir vence, sem mesclagem**. A regra cabe numa frase de propósito: mesclar
  tornaria `ca config set` ambíguo (gravou em qual arquivo?) e transformaria um
  arquivo esquecido num override parcial silencioso. O candidato do meio é
  pulado dentro de um PHAR, onde ele resolveria para um `phar://…/.env` que
  ninguém pode criar.
- **`CA_CLI_ENV_FILE`**, o escape hatch explícito, avaliado antes de tudo.
  Apontar para um arquivo ilegível é **erro duro**, nunca um pulo silencioso
  para o próximo candidato: cair no arquivo errado autenticaria contra outra
  conta, e o engano reapareceria muito depois como um `401` sem explicação.
- **Quatro comandos `ca config`**, registrados **mesmo quando o bootstrap
  falha** — são justamente o caminho para sair desse estado:
    - `ca config path` — o caminho resolvido e todos os candidatos, com o
      motivo de cada um ter vencido ou sido descartado. É a ferramenta de
      diagnóstico da precedência.
    - `ca config init` — cria `~/.config/conta-azul-cli/.env` a partir de um
      modelo embutido no binário, em diretório `0700` e arquivo `0600`. Recusa
      sobrescrever sem `--force`.
    - `ca config set <chave> <valor>` — upsert no arquivo **em vigor**,
      preservando comentários, linhas em branco e ordem. Uma chave fora da
      lista conhecida é recusada na hora, em vez de virar uma variável que
      nunca faz efeito.
    - `ca config show` — toda a configuração efetiva, com a origem de cada
      valor: `ambiente`, `arquivo` ou `default`.
- **`ca config show` nunca imprime segredo.** `CA_CLIENT_SECRET` e
  `CA_BOOTSTRAP_REFRESH_TOKEN` saem como `(definido)` ou `(ausente)` — sem
  máscara parcial e sem flag para revelar. Meio segredo num relatório de bug
  ainda é um segredo num relatório de bug; não haver forma de revelar é
  exatamente o que torna essa saída segura de colar numa issue.
- **O canal PHAR de volta.** `composer build:phar` produz
  `build/conta-azul-cli.phar`, e o workflow de release anexa o arquivo mais o
  `.sha256` a cada tag `v*`. Sem compressão desta vez: ela acrescentaria
  dependência de `ext-zlib` a um canal cujo argumento inteiro é rodar em
  qualquer lugar que tenha PHP.
- **Smoke test do artefato empacotado** (`tools/smoke-test.sh`, também como
  `composer smoke:phar`), rodando **antes** do upload no CI. São seis
  verificações executadas contra o `.phar` construído, incluindo a que prova a
  tese inteira: o binário enxerga credenciais de um arquivo fora dele. Nenhum
  teste do PHPUnit executa o binário empacotado — a suíte instancia a aplicação
  in-process —, então este script é a única guarda sobre o artefato que as
  pessoas baixam.
- `tools/install-box.sh`, que baixa o Box de uma release fixa e **confere o
  SHA-256** antes de usá-lo. CI e máquina local rodam o mesmo script. O Box não
  entra em `require-dev` porque o PHAR precisa de um `vendor/` construído com
  `--no-dev`, onde ele não estaria.

### Changed

- **A lista de comandos sempre disponíveis deixou de ser mantida à mão.** Ela
  passa a ser os built-ins do Symfony mais os nomes vindos do módulo
  sempre-disponível, para um comando novo de configuração não depender de
  alguém lembrar de acrescentá-lo a um array.
- **Preparação para o repositório público.** Os sete workflows passam a
  declarar `permissions: contents: read` explicitamente. Hoje o default do
  repositório já é `read`, mas isso é uma configuração que pode mudar sem
  ninguém revisar os workflows; declarar torna a intenção parte do arquivo.
- Os payloads de exemplo da referência trocaram dois ids reais da conta de
  desenvolvimento — um cliente e um produto — por placeholders sintéticos
  (`11111111-…`, `22222222-…`). Não eram exploráveis sem um token do mesmo
  tenant, mas quem copiasse o exemplo tomava `404`.
- **Marcadores de teste despersonalizados.** Os payloads de exemplo passam a
  usar `TESTE CLI CONTA AZUL` no lugar de um nome próprio, e as fixtures de
  `HomeDirectoryTest` usam `testuser` em vez do usuário da máquina do autor.
  Vale também onde a string era afirmação de fato — a busca que devolveu `0`
  em `venda list`, as notas de 2024 exercitadas em `vincular-mdfe`: por decisão
  do titular da conta, o registro guarda a intenção e o achado, não qual string
  literal foi usada na sessão.
- **O marcador virou convenção documentada**, em
  [Notas para quem for estender](docs/guia/estendendo.md): todo registro criado
  para teste leva `TESTE CLI CONTA AZUL` no campo de texto livre que o recurso
  oferecer, marcar não substitui limpar, e o caminho de volta se confere antes
  da primeira escrita — a API não publica `DELETE` para todo recurso.

### Removed

- `docs/desenvolvimento/going-live.md`. Era um checklist operacional de
  publicação — passos na UI do GitHub e do Packagist —, útil enquanto o
  repositório era privado e sem sentido para quem chega ao projeto depois.
  O conteúdo segue no histórico do Git para quem precisar.

### Fixed

- **Os dezesseis PHARs publicados entre a `v0.1.0` e a `v0.15.1` nunca leram um
  `.env`.** Dentro do arquivo, `__DIR__ . '/../.env'` vira `phar://…/.env`, que
  não pode existir; o `file_exists()` respondia `false` em silêncio e o binário
  caía no modo degradado de quatro comandos — que responde JSON válido com exit
  code `0`, indistinguível de um CLI que legitimamente tem quatro comandos. O
  canal foi publicado e **nunca exercitado**: nada no CI executava o artefato, e
  os dezesseis anexos somam zero downloads. É a regressão que o smoke test
  existe para impedir de voltar, e a razão de o search path vir antes de o
  pipeline ser religado.
- **Um `.env` malformado deixa de ser fatal não tratado.** O carregamento do
  Dotenv saiu de `bin/ca`, onde rodava sem `try/catch` antes de a aplicação
  existir, e passou para dentro do bootstrap. Um arquivo quebrado ou com
  permissão errada agora degrada para o mesmo modo "erro acionável, comandos de
  configuração ainda disponíveis" de credencial ausente — o que passou a
  importar mais agora que `ca config set` escreve nesse arquivo.
- **O workflow `Docs` não fica mais vermelho por Pages ainda não existir.** O
  GitHub Pages precisa ser habilitado uma vez à mão em Settings → Pages, e no
  plano Free isso só é oferecido para repositório público; até lá a API de
  deploy responde `404` e pintava de vermelho todo push na `main` por um
  motivo que nada tem a ver com o código — que é como se ensina alguém a
  ignorar o CI. Um job novo consulta a API de Pages e o deploy só roda quando
  ela responde. A distinção importa: **só `Not Found` pula**; qualquer outra
  resposta (permissão, indisponibilidade) falha alto, para que um deploy real
  quebrado nunca se disfarce de "ainda não configurado". Quando o job pula,
  emite um `::notice` dizendo o que fazer.

## [0.16.0] - 2026-08-20

Reestrutura a documentação: a referência de comandos deixa de ser escrita à
mão e passa a ser **gerada a partir do próprio CLI**, e o conjunto vira um
site publicado no GitHub Pages. Nenhuma mudança em `src/` — o comportamento
do CLI é idêntico ao da `0.15.2`.

### Added

- **Gerador da referência de comandos** (`tools/DocsGenerator/`, entrada em
  `tools/generate-docs.php`). A metade mecânica da referência — nomes,
  argumentos, opções, defaults — é lida de volta de
  `bin/ca list --format=json`, então não pode divergir do código. A metade
  que nenhuma introspecção conhece — o endpoint que cada comando chama, a
  marca de verificação e as armadilhas descobertas exercitando — vive em
  `docs/_data/commands/<grupo>.yaml` e é mesclada por cima.
- **`composer docs:generate` e `composer docs:check`.** O `docs:check` roda
  no CI e falha em três situações: uma nota curada cita um comando ou
  parâmetro que o CLI não tem mais; um comando existente não está
  documentado em fragmento nenhum; um grupo novo não aparece no `nav` do
  `mkdocs.yml` (o MkDocs descarta página fora do `nav` em silêncio). Os três
  guardas foram exercitados negativamente.
- **Site de documentação** em MkDocs Material (`mkdocs.yml`,
  `docs/requirements.txt`), com busca em português, alternância de tema e
  build em `--strict` — link interno quebrado vira falha de CI.
- **Superfície legível por máquina**, publicada na raiz do site:
  `docs/commands.json` (manifesto dos 83 comandos com argumentos, opções e
  endpoints), `docs/llms.txt` e `docs/llms-full.txt` na convenção
  [llmstxt.org](https://llmstxt.org). O consumidor primário do projeto é um
  agente; fazer parsing de Markdown para recuperar uma lista de opções era
  trabalho que ele não deveria ter.
- **Workflow `docs.yml`**: verifica a referência, constrói o site e publica
  no GitHub Pages a cada push na `main`.
- **Geração hermética.** O gerador invoca `bin/ca` com credenciais de
  fachada, então a referência não depende de haver um `.env` na máquina. Sem
  isso o CLI registra só os quatro built-ins do Symfony — `ContaAzulApplication`
  mantém `list` e `help` vivos de propósito quando o bootstrap falha, para
  renderizar um erro acionável —, e `list --format=json` responde JSON válido
  com exit code 0, indistinguível de um CLI que legitimamente tem quatro
  comandos. O `DefinitionLoader` agora também recusa uma lista sem nenhum
  comando de negócio, apontando a causa real em vez de acusar a referência
  inteira de estar errada.
- `symfony/yaml` como dependência de desenvolvimento, usada pelo gerador.

### Changed

- **`COMMANDS.md` foi decomposto e removido.** As 2.298 linhas viraram 21
  páginas geradas em `docs/referencia/`, 20 fragmentos curados em
  `docs/_data/commands/` e 11 páginas de guia em `docs/guia/`. A prosa foi
  extraída por parsing, não redigitada, e conferida linha a linha contra o
  original.
- **`README.md` reduzido de 333 para 158 linhas.** O que era referência e
  guia migrou para `docs/`; o README ficou com panorama, instalação,
  configuração mínima e ponteiros.
- `API_COVERAGE.md`, `ESPECIFICACAO.md` e `GOING_LIVE_NOTES.md` saíram da
  raiz para `docs/desenvolvimento/`. A raiz agora tem só os arquivos que a
  convenção de open source espera encontrar nela.
- `phpcs.xml.dist` passa a cobrir `./tools`, e o gerador nasceu sob o mesmo
  padrão (Doctrine, 2 espaços) e sob PHPStan.
- `.gitattributes` deixa de exportar `tools/`, `mkdocs.yml`,
  `docs/_data/` e `docs/requirements.txt` no pacote Composer;
  `docs/commands.json` continua sendo distribuído, para o agente lê-lo
  localmente sem rede.

## [0.15.2] - 2026-08-20

### Changed

- Instalação simplificada para um único caminho, documentado e testado:
  `git clone` + `composer install`. Ajustes correspondentes em
  `.gitignore`, `.gitattributes` e na decisão de empacotamento registrada
  em `ESPECIFICACAO.md`.

## [0.15.1] - 2026-08-20

### Fixed

- **Toda a família de comandos com opções próprias parou de responder no
  lançamento do `0.15.0`.** `ContaAzulApplication` passou a registrar a
  opção `--format` em cada comando dentro do construtor, antes de qualquer
  chamada a `getDefinition()` — e `Command::getNativeDefinition()` do
  Symfony só promove as próprias `#[Option]`/`#[Argument]` de um comando
  invocável para a `InputDefinition` da primeira vez que é chamado, e só
  enquanto essa definição ainda está vazia. Com `--format` já presente, essa
  promoção nunca mais acontecia: `categoria list`, por exemplo, perdia
  silenciosamente `--pagina` e `--tamanho-pagina`. Em tempo de execução isso
  virava uma `InvalidArgumentException` que o Symfony renderiza só como o
  sinopse do comando (sem texto de erro), e o `catch` genérico do
  `ContaAzulApplication::run()` convertia em saída 1 — o comando parecia não
  fazer nada. Afetava 30 dos 59 comandos que declaram parâmetros próprios
  por atributo, não só `categoria list`.

## [0.15.0] - 2026-08-20

Concentra a **campanha de verificação de endpoints** (2026-08-15 a
2026-08-19): os nove grupos de comandos do CLI foram exercitados contra a API
de produção, um a um, e **todos tinham pelo menos um defeito**. As entradas
abaixo foram agrupadas por tipo, não por grupo verificado; o histórico por
grupo, com as armadilhas de cada um, mora em
[Notas para quem for estender](docs/guia/estendendo.md) (na época,
`COMMANDS.md`).

### Added

- **Formatadores de resposta, por composição.** `ResponseFormatterInterface`
  + `FormatterRegistry`: um formato novo é uma classe e um registro em
  `FormatterRegistry::withDefaults()`. `--format=toon|json` escolhe o
  encoder. Comandos continuam só chamando `ResponseRenderer::render()`.
- **`PageSizeRule`.** Descreve a *forma* do limite de página de um endpoint —
  degraus discretos ou qualquer inteiro até o teto —, porque medir só o teto
  não descrevia `captura status`. Os demais endpoints seguem no padrão
  anterior sem mudança de comportamento.
- **Guarda local de 20 ids em `captura status`.** Acima disso a API responde
  `400` ("O campo 'ids' não pode conter mais de 20 itens"); agora o CLI
  recusa antes da ida à rede, como já fazia com o tamanho de página.
- **`parcela update`.** Expõe `PATCH /v1/financeiro/eventos-financeiros/parcelas/{id}`
  pelo que ele é — atualização parcial da parcela (nota, descrição,
  vencimento, `composicao_valor`, método de pagamento, perda, `nsu`, conta
  financeira). Escrita síncrona; `versao` obrigatório no payload.

### Changed

- **Saída padrão passou de JSON compacto para TOON.** Sucesso (stdout),
  erros e avisos (stderr) usam o mesmo formatter. JSON compacto — o
  contrato anterior — só sai com `--format=json`. `--json`
  continua sendo o payload de entrada das escritas. **Mudança
  incompatível** para quem parseava stdout/stderr com `jq` sem a flag.
- **Formato de saída passou a ser opção dos comandos da Conta Azul.** O
  atalho JSON `--raw` foi removido sem período de depreciação; use
  `--format=json`. A separação elimina a colisão que impedia os comandos
  Symfony `list` e `help` de executar. Eles voltaram ao comportamento nativo:
  texto por padrão, formatos de descriptor próprios e `--raw` textual.
- **`parcela baixar` agora quita de verdade, por outro endpoint.** Passou a
  chamar `POST /v1/financeiro/eventos-financeiros/parcelas/{id}/baixa`, e
  ganhou a opção obrigatória `--conta-financeira` (a API exige a conta que
  recebe a baixa). As opções `--poll-timeout` e `--no-wait` saíram: a escrita
  é síncrona e nunca devolveu protocolo. **Mudança incompatível** para quem
  usava as opções removidas.
- **Grupo `notas fiscais` verificado contra a produção (2026-08-19).** Os
  quatro comandos foram exercitados e passaram a ✅ em `COMMANDS.md`. As duas
  listagens tiveram **todos os catorze filtros provados um a um** com valor
  discriminante, depois de confirmar com `zzz_bogus=abc` que ambas descartam
  parâmetro desconhecido em silêncio: os três de `nota-fiscal list`
  (`documento_tomador`, `numero_nota`, `id_venda`) e os onze de
  `nota-fiscal-servico list` estavam **todos corretos** — o primeiro grupo da
  campanha cujo conjunto de filtros veio inteiro certo da documentação.
  `nota-fiscal get` foi exercitado nos dois formatos que devolve: XML puro para
  uma nota `EMITIDA` e ZIP (NF-e + carta de correção) para a única
  `CORRIGIDA_SUCESSO` da conta. Testes de módulo passaram a inspecionar a URL
  de saída dos catorze filtros, já que os testes de cliente não pegam nome
  errado.
- **`nota-fiscal vincular-mdfe` exercitado em produção, com autorização
  explícita do titular da conta.** Era a única escrita do CLI que jamais tinha
  retornado sucesso. O ciclo completo (`AUTORIZADO` → `ENCERRADO` →
  `CANCELADO`) foi executado sobre notas de 2024 marcadas com o `identificador`
  de teste `TESTE CLI CONTA AZUL`, confirmando o `204 No Content` que a documentação afirmava
  sem prova. Também foram medidos o array plural, a repetição da mesma chave, a
  reautorização depois do cancelamento e o lote misto com chave inexistente.
  O XML das quatro notas envolvidas foi conferido por SHA-256 antes e depois:
  **byte a byte idêntico** — a escrita cria metadado e não toca o documento
  fiscal.
- **Grupo `contrato` verificado contra a produção (2026-08-19).** Os seis
  comandos foram exercitados — dois contratos de teste criados, um
  encerrado e ambos excluídos, com a listagem de volta a zero e a contagem
  de vendas de volta a 6652 — e passaram a ✅ em `COMMANDS.md`. Os seis
  parâmetros de `contrato list` sobreviveram à receita completa, o terceiro
  grupo seguido **sem nenhum bug de filtro**. O que estava errado era a
  descrição de tudo o mais: a resposta da listagem é `{itens_totais,
  itens[]}` e não `items[]`; `contrato create` cobra **onze** campos
  obrigatórios, não os quatro documentados, com `numero` aninhado em
  `termos` (a mensagem de erro não diz onde) e `itens` na raiz (em `termos`
  é recusado), e `data_fim` exigido mesmo com `tipo_expiracao: NUNCA`; a
  resposta da criação é `{id, id_legado}`, sem o `id_venda` documentado; e
  a `observacoes` enviada na raiz reaparece em
  `condicao_pagamento.observacoes_pagamento`, mesma troca vista em
  `orcamento`.
- **`contrato delete` documentado como exclusão lógica, não permanente.**
  Depois do `DELETE`, `contrato get` continua respondendo `200` com
  `status: DELETADO` — só a listagem para de mostrá-lo. As vendas
  associadas, essas, são canceladas mesmo: um contrato que gerou 25 vendas
  agendadas devolveu a contagem global ao valor anterior.
- **Documentado que criar um contrato cria vendas imediatamente.** Um
  contrato mensal com `tipo_expiracao: NUNCA` gerou 25 vendas agendadas de
  uma vez, agendando dois anos à frente e ignorando o `data_fim`; com
  `tipo_expiracao: DATA` e janela de um mês, gerou 2. Vale saber antes de
  exercitar o endpoint numa conta real.
- **Documentado que `contrato get`, `delete` e `encerrar` devolvem `500`
  para um uuid válido inexistente**, em vez de `404`. Nas duas escritas o
  CLI classifica isso como `ambiguous` e sugere `ca financeiro alteracoes`,
  sugerindo reconciliar uma operação que nunca existiu. A classificação não
  foi alterada porque ela é compartilhada por todos os grupos; fica
  registrada como comportamento conhecido.
- **Grupo `orcamento` verificado contra a produção (2026-08-19).** Os
  quatro comandos foram exercitados — três orçamentos de teste criados,
  lidos e excluídos, com a listagem de volta aos 158 registros — e passaram
  a ✅ em `COMMANDS.md`. Os nove filtros de `orcamento list` sobreviveram à
  receita completa, então **nenhum bug de filtro**; as divergências foram
  outras duas, e das piores já encontradas neste projeto:
  **`total_itens` conta errado** (responde `157` junto de 158 itens
  distintos, porque ignora os orçamentos em `ORCAMENTO_RECUSADO` que a
  mesma resposta devolve — quem paginar por ele perde registros); e
  **`observacoes` e `observacoes_pagamento` trocam de lugar entre escrita e
  leitura**, confirmado com valores distintos em cada campo e
  `descricao`/`previsao_entrega` como controle. Nenhuma das duas é
  compensada no CLI, que repassa `--json` sem transformação. Documentado
  ainda: os três pares de data são tudo-ou-nada (um lado sozinho devolve
  `400`) e `--data-alteracao-*` é o único que exige data-time ISO 8601;
  `numero` é atribuído pela API, do mesmo contador das vendas; a exclusão é
  **física** (`get` passa a `404`), ao contrário de `venda excluir-lote`, e
  o `204` não distingue um uuid excluído de um inexistente; e o recurso não
  tem update nem exclusão individual — `PUT` e `DELETE` em
  `/v1/orcamentos/{id}` respondem `405`.
- **Filtros por array de `orcamento list` reavaliados.** `situacoes`,
  `numeros` e `ids_clientes` foram exercitados e **funcionam**, inclusive
  com um único valor escalar (e com valores repetidos ou separados por
  vírgula; a forma `campo[]` devolve `400`). Continuam fora da CLI, mas a
  justificativa registrada — de que o comando genérico de listagem só
  suporta filtros escalares — não era o impedimento que parecia, e o texto
  em `COMMANDS.md` foi corrigido para dizer que é decisão de escopo.
- **Grupo `venda` verificado contra a produção (2026-08-19).** Os nove
  comandos foram exercitados num CRUD completo — três vendas de teste
  criadas, uma atualizada e todas excluídas, com a listagem de volta ao
  total de 6652 no final — e passaram a ✅ em `COMMANDS.md`. **Nenhum bug
  de filtro:** `venda list` tem o maior conjunto de filtros do CLI e os
  oito sobreviveram à receita completa (baseline, `zzz_bogus=abc`, valor
  discriminante), o primeiro grupo em que isso acontece. As divergências
  estavam na escrita, e estão documentadas: `condicao_pagamento` é
  obrigatório no `create` e não constava da lista; `venda update` exige
  `versao` mas **recusa o valor `0`** que toda venda recém-criada tem, e
  ignora o número enviado (não é trava otimista, o servidor incrementa o
  próprio contador); `venda create` responde com o enum em inglês
  (`IN_PROCESS`) enquanto `venda get` responde `EM_ANDAMENTO` para a mesma
  venda; `venda vendedores` não devolve o `id_legado` prometido; `venda
  get` não traz os itens, só contagens; e `excluir-lote` é **exclusão
  lógica** — `get` e `itens` seguem em 200, `status` vira `CANCELADO` e
  `situacao` fica como estava, então só o sumiço da listagem prova a
  remoção. Registrado também que `venda list` e `venda itens` aceitam
  `--tamanho-pagina 1000`, ou seja, não são afetados pelo limite de 100 de
  `servico list` e das notas fiscais.
- **Grupo `servico` verificado contra a produção (2026-08-19).** Os cinco
  comandos foram exercitados num CRUD completo — criar, ler, atualizar e
  excluir —, com o serviço de teste removido ao final, e passaram a ✅ em
  `COMMANDS.md`. Documentadas três armadilhas confirmadas: `servico
  delete` exige o `id_servico` **inteiro** (uuid devolve 400 pedindo
  `int64`), enquanto `get`/`update` usam o uuid; a exclusão é **lógica** e
  invisível para `servico get`, que continua respondendo 200 com `status`
  `ATIVO` depois de o serviço sumir das listagens; e `servico list`
  responde `{itens[], paginacao}`, uma terceira convenção de paginação.
- **Grupo `produto` verificado contra a produção (2026-08-19).** Dez dos
  onze comandos foram exercitados num CRUD completo — criar, ler,
  atualizar, excluir, mais os cinco catálogos — com o produto de teste
  removido ao final, e passaram a ✅ em `COMMANDS.md`. O restante,
  `produto ecommerce-categorias`, continua ⚠️: responde `400` em toda
  tentativa, inclusive sem parâmetro nenhum. O path está confirmado
  (caminhos vizinhos inventados caem na rota `/v1/produtos/{id}` e
  reclamam de uuid, este cai num handler de e-commerce real), então a
  hipótese que sobra é pré-condição de conta, não erro do CLI.
- **Grupo `pessoa` verificado contra a produção (2026-08-19).** Os dez
  comandos (`list`, `create`, `get`, `legado`, `update`, `patch`,
  `ativar`, `inativar`, `excluir`, `conta-conectada`) foram exercitados
  em um CRUD completo — criar, ler, atualizar, ativar/inativar e
  excluir, com o registro de teste removido ao final — e passaram a
  ✅ em `COMMANDS.md`. Nenhuma mudança de código foi necessária: todos
  os paths e payloads já estavam corretos.

### Removed

- **`servico list --codigo`, `--ids` e `--status`.** `GET /v1/servicos`
  honra **um único filtro**. Nenhum nome testado para os outros três
  (`codigo`, `codigos`, `codigo_servico`, `sku`, `ids`, `id`, `uuid`,
  `uuids`, `id_servico`, `status`, `situacao`, `ativo`, `filtro_status`,
  …) mudou o resultado, nem com valor exclusivo de um único registro.
  Ordenação também não existe neste endpoint. Mesmo motivo do caso de
  produtos: devolviam o catálogo inteiro fingindo filtrar.
- **`produto list --ids` e `produto list --categoria-id`.** Exercitados
  contra a produção, nenhum dos dois filtrava: `GET /v1/produtos`
  responde `200` e **ignora em silêncio** todo parâmetro que não
  reconhece, então as duas opções devolviam o catálogo inteiro como se
  tudo casasse — pior que não existir. Nenhum nome alternativo
  (`id`, `uuid`, `uuids`, `produto_id`, `ids[]`, repetido, separado por
  vírgula, `id_categoria`, `categoria_uuid`, …) surtiu efeito, e um
  parâmetro propositalmente inexistente se comporta igual, o que
  confirma o descarte silencioso. Removidas em vez de continuarem
  anunciando um filtro que não filtra.

### Fixed

- **`captura status` só funcionava com um id.** O cliente mandava os ids
  juntos num parâmetro só, separados por vírgula, seguindo o `explode: false`
  do OpenAPI publicado — e é exatamente essa forma que a API recusa com
  `400` ("O valor informado para o campo 'ids' é inválido"). Ela quer o
  parâmetro repetido (`ids=a&ids=b`). Como as duas codificações são idênticas
  para **um** id, todo teste de um id só passava, e a opção que existe para
  consultar vários documentos de uma vez nunca funcionou. Varridas e
  descartadas contra a produção: vírgula, espaço, `|`, `;`, JSON e `ids[]=`.
- **`captura status --tamanho-pagina` era validado contra a regra errada, nos
  dois sentidos.** Esse endpoint aceita **qualquer inteiro de 1 a 20**, e não
  os degraus discretos (`10, 20, 50, …`) das demais listagens. Validá-lo com
  a régua dos outros deixava `--tamanho-pagina 1000` chegar na API e voltar
  `400`, e recusava localmente `15`, que a API aceita. É o único limite de
  página do CLI que nunca tinha sido medido, por exigir um id de documento
  real para chamar o endpoint.
- **Nenhuma escrita assíncrona fazia polling.** O envelope de escrita aceita
  nomeia o campo `protocolo`; o CLI lia `protocolId`, nunca encontrava, e
  devolvia o envelope `PENDING` cru como se fosse o resultado final. Na
  prática `conta-a-receber create` e `conta-a-pagar create` entregavam um
  protocolo não resolvido, e `--poll-timeout` e `--no-wait` não tinham
  efeito observável — os dois caminhos faziam a mesma coisa. Agora a escrita
  é acompanhada até o estado terminal e devolve `evento_financeiro_id`.
- **Um delete bem-sucedido reportava falha.** `cobranca delete` e
  `baixa delete` respondem `200` com corpo vazio, não `204`. Como o
  tratamento de corpo vazio dependia do status ser `204`, o parser estourava
  uma `JsonException` que escapava do `CommandExecutor` (que só captura
  `CliException`): o comando imprimia a linha de uso do Symfony em stderr e
  saía com código `1`, violando o contrato de saída, embora a exclusão
  tivesse sido aplicada. Corpo vazio agora vira `[]` em qualquer status.
- **`parcela baixar` respondia sucesso sem registrar pagamento.** Mandava
  `{valor, data}` num `PATCH` da parcela; nenhum dos dois campos existe no
  schema desse endpoint, e a API descarta campo desconhecido em silêncio
  **também no corpo da escrita**. O `409` por falta de `versao` mascarava o
  problema — o comando falhava antes de conseguir não fazer nada. Ver
  *Changed*.
- **`--json '{}'` era recusado como "JSON deve ser um objeto".**
  `json_decode('{}', true)` devolve `[]`, que `array_is_list()` considera uma
  lista. O objeto vazio agora chega na API, que é quem sabe dizer quais
  campos faltam. `[]` e listas continuam recusados localmente.
- **`--tamanho-pagina` era validado com a mesma lista larga em todo
  endpoint, e três deles não a aceitam.** `PaginationValidator` liberava
  `10, 20, 50, 100, 200, 500, 1000` para qualquer listagem, mas
  `GET /v1/servicos`, `/v1/notas-fiscais` e `/v1/notas-fiscais-servico`
  respondem `400` acima de `100` ("O tamanho da página deve ser um dos
  seguintes valores: 10, 20, 50 ou 100"). Resultado: `--tamanho-pagina 200`
  passava na validação local e voltava `400` da API — o oposto do que
  validar localmente existe para fazer. O validador agora recebe o limite do
  endpoint (`validatePageSize($size, $maxSize)`), e as três listagens
  passam `PaginationValidator::CAPPED_MAX_SIZE`; a mensagem de erro lista só
  os tamanhos que aquele endpoint aceita. Os limites foram **medidos** um a
  um contra a produção em 2026-08-19, não deduzidos da documentação: as
  outras listagens (produtos e catálogos, pessoas, vendas, itens de venda,
  orçamentos, contratos, transferências, contas a pagar/receber, categorias,
  centros de custo, contas financeiras) aceitam `1000` de verdade e ficaram
  como estavam — `captura status` foi a única que não deu para medir, por
  exigir um id de documento real. Os testes de comando constroem o cliente
  **sem nenhuma resposta enfileirada**, de modo que voltar a não passar o
  limite falha ao atingir o transporte em vez de passar em silêncio, e há o
  teste oposto em `venda list` provando que `1000` continua aceito.
- **`servico list --busca` não filtrava nada.** A API chama esse filtro de
  `busca_textual`, não `busca` (o nome que produtos e pessoas usam para a
  mesma ideia); como a listagem descarta parâmetros desconhecidos em
  silêncio, o comando devolvia os 26 serviços da conta em vez do único que
  casava. `--busca` continua sendo o nome na CLI, por consistência com os
  outros grupos, mas agora vai para a API como `busca_textual`, com teste
  de módulo travando o mapeamento.
- **`produto list --codigo` não filtrava nada.** A opção era enviada à
  API como `codigo`, mas o parâmetro aceito é `sku`; como a listagem
  descarta parâmetros desconhecidos sem erro, o comando devolvia os 420
  produtos da conta em vez do único que casava. Agora `--codigo` é
  mapeado para `sku`, e um teste de módulo trava esse mapeamento.
- **`nota-fiscal list` sem datas falhava sempre.** `GET /v1/notas-fiscais`
  limita o intervalo a **15 dias** — a mesma restrição que já era conhecida em
  `nota-fiscal-servico list` — mas o comando caía no mês corrente quando as
  datas eram omitidas, e a API respondia `400 {"error":"O período entre
  data_inicial e data_final não pode ser maior que 15 dias"}`. Ou seja,
  `ca nota-fiscal list` puro **nunca funcionou**; o defeito passou despercebido
  porque toda chamada testada até aqui informava as datas. O default agora são
  os últimos 15 dias, como na listagem de serviço, e o aviso em stderr menciona
  o teto. O limite foi medido contra a produção: 15 dias de diferença passam,
  16 respondem `400`.
- **Documentação:** `COMMANDS.md` afirmava que uma resposta `204 No
  Content` é renderizada como `{}`. Ela sai como `[]` — um corpo vazio
  (e também um `{}` vindo da API) vira array PHP vazio e volta a ser
  serializado como array. Corrigido em `nota-fiscal vincular-mdfe` e
  registrado como nota geral no contrato de saída, já que afeta todos
  os comandos que respondem `204`.

### Documented

- **Grupo `captura` verificado contra a produção** (5 comandos), encerrando a
  campanha de verificação — resta só `produto ecommerce-categorias`, que
  responde `400` sob todo parâmetro tentado. Exercitado com dois recibos em
  PDF gerados para o teste, um aceito e um recusado. `COMMANDS.md` ganhou:
  o `201` (não `200`) de `captura enviar`; o `415` com que a API recusa
  formato não suportado; o fato de que **`captura enviar` cria um fornecedor
  no cadastro de pessoas** antes de qualquer aceite, reaproveitando o
  registro em documentos do mesmo CNPJ; que os ids da Captura são uuid **v7**;
  que este grupo devolve erro num **terceiro envelope** (`{"error": …}`), com
  rota inexistente caindo no `404 page not found` em texto puro do gateway;
  que `sugestao_evento_financeiro`, declarado no OpenAPI e documentado aqui,
  **nunca vem na resposta**; que `--descricao` é escrita sem leitura
  correspondente; e as três respostas diferentes para "o recurso já mudou de
  estado" — `aceitar` duas vezes devolve `200` sem criar segundo lançamento,
  `recusar` duas vezes devolve `204` das duas, e `get` numa captura recusada
  devolve `404`. Registrado também que **`aceitar` não tem volta** (cria
  evento financeiro, que a API não deixa apagar) enquanto **`recusar` tem**:
  recusar todas as capturas tira o documento da listagem, e é o único jeito,
  já que `DELETE /v1/captura/documentos/{id}` não existe.
- **`captura status` trata zero como valor, não como ausência.** A API aceita
  `pagina=0` e `tamanho_pagina=0` com `200` e cai no default (`-1` é que
  devolve `400`, "deve ser maior ou igual a 1") — ou seja, ela valida o
  negativo e deixa o zero passar como se não tivesse sido informado. O CLI
  recusa `--tamanho-pagina 0` de propósito: aceitar em silêncio um valor que
  não faz o que foi pedido é o mesmo defeito do descarte silencioso.
- **`pessoa excluir` pode ser recusado, e a mensagem funde dois casos.** Uma
  pessoa vinculada a qualquer lançamento devolve `400` ("… já foram removidos
  anteriormente ou estão vinculados a um lançamento …"), sem dizer qual dos
  dois aconteceu. Documentado depois de esbarrar nisso ao limpar o fornecedor
  que a Captura criou: aceitar a captura deu a ele um evento financeiro e a
  exclusão deixou de ser possível. `pessoa inativar` continua funcionando.
- **Notas obsoletas de "ainda não exercitado" corrigidas.** `API_COVERAGE.md`
  ainda declarava não verificados os grupos de Notas Fiscais, Vendas,
  Orçamentos, Cobranças, `parcela list` e `financeiro saldo-inicial`, todos
  fechados durante a campanha; o mesmo texto sobrevivia nos docblocks de
  `NotasFiscaisClient`, `FinanceiroClient` e `FinanceiroClientTest`. Em
  particular, o `200` com corpo vazio de `cobranca delete`/`baixa delete`
  estava marcado como "comportamento real não verificado" no mesmo commit
  em que foi corrigido por ter sido verificado.
- **O caminho `/_bundle/open-api-docs/{slug}.json` voltou a funcionar** — via
  `fetch()` de dentro da página, já que curl leva 403 —, e por ele saiu a
  spec inteira da Captura, que não é linkada em `/aboutapis`. Com a ressalva
  registrada: essa spec **estava errada** sobre a codificação de `ids`.
- **Grupo `financeiro` verificado contra a produção** (16 comandos), fechando
  a campanha iniciada em 2026-08-15. `COMMANDS.md` ganhou o payload mínimo
  real de `conta-a-receber create` — que a documentação oficial erra em dois
  pontos —, o teto de **365 dias** não documentado de `financeiro
  saldo-inicial` e `financeiro alteracoes`, os pares de campos que trocam de
  nome entre escrita e leitura (`detalhe_valor`/`composicao_valor` →
  `valor_composicao`), os `409` e `500` onde se esperava `400`, e o aviso de
  que **a API não publica `DELETE` para evento financeiro nem para centro de
  custo** — o que se cria por lá só sai pela interface web.
- **O que `nota-fiscal vincular-mdfe` faz, e o que não dá para saber sobre
  ele.** O endpoint registra na Conta Azul que um conjunto de NF-e pertence a
  um MDF-e emitido em outro sistema; **não emite MDF-e nem transmite nada à
  SEFAZ**. Os três campos são obrigatórios (a página anterior dizia que
  `status` era opcional — era falso, e é o primeiro campo validado), o
  `identificador` é texto livre, e o enum vai em caixa-alta exata. O vínculo
  **não é legível por nenhum endpoint**: não há `GET`, a nota não muda no
  `list`, repetir a chamada nunca acusa duplicata, e por isso não existe como
  desfazer nem como conferir. Um lote com uma chave válida e outra inexistente
  devolve `404` e deixa a atomicidade **indeterminada** — documentado como
  desconhecido em vez de suposto.
- **A que serve `vincular-mdfe`, confirmado pela documentação de ajuda da
  Conta Azul.** A plataforma **não emite MDF-e nativamente** — a emissão sai
  por um parceiro externo, a LOG CT-e. Este endpoint é o caminho de volta
  dessa integração: o emissor externo avisa a Conta Azul de que certas NF-e
  foram manifestadas e em que estado o manifesto está. Isso explica o payload
  magro e a ausência de `GET` — quem chama já é o dono do dado. A
  documentação oficial descreve `status` como opcional ("também é possível
  informar o status do vínculo"); produção o exige, e o valida primeiro.
- **O vínculo trava o cancelamento da NF-e.** A Conta Azul documenta o erro
  "Há um CT-e ou MDF-e vinculado a esta nota": cancelar uma nota manifestada
  exige cancelar o manifesto antes. O artigo trata do vínculo **na SEFAZ**, e
  não ficou testado se o ERP também consulta o registro interno gravado por
  este endpoint. Não afeta as notas da verificação — o prazo de cancelamento
  de NF-e é de 24 h, e nem o extemporâneo mais generoso entre as UFs (30 dias)
  alcança notas de 2024 — mas muda a recomendação de uso: **não vincule uma
  NF-e ainda dentro do prazo de cancelamento** sem manifesto real por trás.
- **`nota-fiscal list` superconta pior que `orcamento list`.** O `total_itens`
  soma notas de todos os status, mas `itens` só traz `EMITIDA` e
  `CORRIGIDA_SUCESSO`; há janelas que devolvem `itens: []` ao lado de
  `total_itens: 3`. Numa varredura de dois anos, 147 notas devolvidas contra
  contadores bem maiores. Conte `len(itens)`. Sem nenhum resultado, a API ainda
  devolve `tamanho_pagina: 9223372036854775807`.
- **Duas armadilhas novas em "Notas para quem for estender":** um default de
  intervalo pode ser inválido para o próprio endpoint (exercite o comando sem
  argumento nenhum), e uma escrita pode não ter leitura correspondente — caso
  em que só dá para provar o que **não** mudou.
- **A marca `⚠️` do `COMMANDS.md` foi reescrita.** Ela dizia "path correto
  conforme a documentação, mas nunca exercitado", o que sugere que só a
  escrita é arriscada. Depois de dois dos três grupos verificados
  aparecerem com filtros que não filtravam nada, isso é enganoso: num
  comando `⚠️` desconfie do path, do nome do filtro, do nome do campo do
  payload, do tipo do id e do formato da resposta.
- **`COMMANDS.md` ganhou a receita de verificação de listagem** em "Notas
  para quem for estender": baseline, parâmetro de controle inexistente
  (`zzz_bogus`), valor discriminante por filtro e varredura de nomes. Junto
  com o truque de `--debug` + `log.jsonl` para ver o status HTTP real, a
  tabela de onde travar cada tipo de descoberta em teste, e o estado da
  campanha por grupo. Antes, essa seção só listava as duas armadilhas de
  path da era dos 404.
- **`CONTRIBUTING.md` passou a exigir teste de mapeamento de filtro.** Os
  testes de cliente não pegam nome de filtro errado — o cliente repassa
  qualquer chave que recebe —, então quem mexer no `$filters` de um
  `*CommandModule` precisa escrever o teste de módulo que inspeciona a URL.
- Armadilhas do grupo `pessoa` confirmadas em produção: os enums vão
  acentuados como na interface (`Física`/`Jurídica`/`Estrangeira`,
  `Cliente`/`Fornecedor`/`Transportadora`) e não em maiúsculas;
  `pessoa list` responde `{totalItems, items[]}` em camelCase, com
  `items: null` quando nada casa; `--data-criacao-*` usa `YYYY-MM-DD`
  enquanto `--data-alteracao-*` exige ISO 8601 sem timezone; `pessoa
  legado` consome o `uuid_legado`, não o `id_legado`; e `pessoa update`
  (PUT) é substituição real, exigindo `cpf` (não `documento`) mais
  `codigo`, `rg`, `data_nascimento`, `email`, `telefone_comercial`,
  `observacao`, `inscricoes[]`, `outros_contatos[]` e `enderecos[]`
  não vazios.

## [0.14.0] - 2026-08-19

### Added

- Sessão de Baixas completa: `baixa create`
  (`POST /v1/financeiro/eventos-financeiros/parcelas/{id}/baixa`,
  escrita síncrona — registra data, valor, juros, multa, desconto e
  método de pagamento; uma parcela pode ter mais de uma baixa,
  pagamento parcial), `baixa list` (`GET .../parcelas/{id}/baixa`, sem
  paginação), `baixa get` (`GET .../parcelas/baixa/{id}`), `baixa
  update` (`PATCH .../parcelas/baixa/{id}`, controle de concorrência
  otimista — exige o campo `versao` atual, incrementado pela API após
  o sucesso) e `baixa delete` (`DELETE .../parcelas/baixa/{id}`,
  mesma observação de `cobranca delete`: a API documenta `200 OK` sem
  schema de corpo, não `204`). Baixas é um recurso dedicado, mais rico
  que o `PATCH` simples de `parcela baixar` (que continua funcionando
  como está). Spec OpenAPI próprio (`acquittance-apis-openapi`) que
  não aparecia linkado na página inicial do portal e nunca tinha sido
  levantado. Paths e schemas conferidos direto no OpenAPI renderizado,
  ainda não exercitados contra a API real.
- **`API_COVERAGE.md` fecha em 83/83.** Essa era a última área
  descoberta na varredura de 2026-08-19 (junto com Contratos e
  Cobranças, já resolvidas em v0.12.0/v0.13.0); todos os endpoints
  publicados no portal do desenvolvedor agora têm comando.

## [0.13.0] - 2026-08-19

### Added

- Sessão de Cobranças completa: `cobranca create`
  (`POST /v1/financeiro/eventos-financeiros/contas-a-receber/gerar-cobranca`,
  escrita síncrona — gera boleto, PIX ou link de pagamento para a
  parcela de uma conta a receber), `cobranca get`
  (`GET .../contas-a-receber/cobranca/{id}`) e `cobranca delete`
  (`DELETE .../contas-a-receber/cobranca/{id}`, recomendado só para
  cobrança gerada incorretamente ou a invalidar antes do pagamento — a
  API documenta resposta `200 OK` sem schema de corpo, diferente da
  convenção `204` do resto do CLI, comportamento real ainda não
  verificado). Cobranças é um spec OpenAPI próprio
  (`charge-apis-openapi`) que não aparecia linkado na página inicial
  do portal e nunca tinha sido levantado. Paths e schemas conferidos
  direto no OpenAPI renderizado, ainda não exercitados contra a API
  real. Resta só **Baixas** como recurso dedicado
  (`acquittance-apis-openapi`) fora do CLI.

## [0.12.0] - 2026-08-19

### Added

- Comandos `contrato get` (`GET /v1/contratos/{id}`), `contrato delete`
  (`DELETE /v1/contratos/{id}`, exclusão permanente que cancela as
  vendas associadas — contratos em reajuste de valor não podem ser
  removidos) e `contrato encerrar` (`POST /v1/contratos/{id}/encerrar`,
  sem corpo, desativa o contrato sem excluí-lo), completando a sessão
  de Contratos. O levantamento original de `API_COVERAGE.md` só tinha
  encontrado 3 dos 6 endpoints do spec real — o nome interno da rota
  no portal (`open-api-scheduled-sales`) não aparece linkado na página
  `/aboutapis`. Paths e schemas conferidos direto no OpenAPI
  renderizado, ainda não exercitados contra a API real.

### Changed

- `API_COVERAGE.md`/`COMMANDS.md` passam a documentar explicitamente
  duas famílias inteiras que seguem fora do CLI — **Cobranças**
  (`charge-apis-openapi`, boleto/PIX sobre contas a receber) e
  **Baixas** como recurso dedicado (`acquittance-apis-openapi`, mais
  rico que `parcela baixar`) — descobertas na mesma varredura que
  achou o gap de Contratos.

## [0.11.0] - 2026-08-18

### Added

- Comando `centro-de-custo create` (`POST /v1/centro-de-custo`),
  completando a sessão de Centros de custo. Escrita síncrona (`nome`
  obrigatório, `codigo` opcional; a resposta já traz o centro de custo
  criado, sem protocolo). Era o único endpoint que faltava em todo o
  `API_COVERAGE.md` — os 72 endpoints publicados no portal têm comando
  agora. Path e schema conferidos direto no OpenAPI renderizado (o
  portal bloqueia `WebFetch`), ainda não exercitado contra a API real.

## [0.10.0] - 2026-08-18

### Added

- Sessão de Captura (Developer Platform) completa: `captura enviar`
  (`POST /v1/captura/documentos`, multipart/form-data — `arquivo`
  obrigatório, PDF/JPEG/PNG/BMP até 10 MB, `descricao` opcional),
  `captura status` (`GET /v1/captura/documentos/status`, até 20 ids
  separados por vírgula), `captura get` (`GET /v1/captura/{id}`,
  dados extraídos pela IA), `captura aceitar`
  (`POST /v1/captura/{id}`, sem corpo, cria o evento financeiro a
  partir da prévia) e `captura recusar` (`DELETE /v1/captura/{id}`,
  sem corpo, resposta `204 No Content`). Era a última área listada
  como "fora do escopo" em `API_COVERAGE.md` (71/72 endpoints agora
  implementados — falta só criar centro de custo). Primeiro comando do
  CLI a enviar um corpo `multipart/form-data`; nenhuma mudança foi
  necessária no transporte HTTP, já que o Symfony HttpClient monta o
  multipart sozinho a partir de um resource de arquivo. Paths e
  schemas conferidos direto no OpenAPI renderizado (o portal bloqueia
  `WebFetch`), ainda não exercitados contra a API real.

## [0.9.0] - 2026-08-18

### Added

- Sessão de Orçamentos completa: `orcamento list` (`GET /v1/orcamentos`,
  filtros opcionais — mesmo recorte de `venda list`, a API não exige
  intervalo de datas), `orcamento create` (`POST /v1/orcamentos`),
  `orcamento get` (`GET /v1/orcamentos/{id}`) e `orcamento excluir-lote`
  (`DELETE /v1/orcamentos`, até 10 uuids por chamada, resposta
  `204 No Content`). Os filtros de array do endpoint de listagem
  (`ids_vendedores`, `ids_clientes`, `situacoes`, `numeros` etc.) ficam
  de fora, mesma lacuna de `venda list`: o comando genérico de listagem
  só suporta filtros escalares hoje. Paths e schemas conferidos direto
  no OpenAPI renderizado (o portal bloqueia `WebFetch`), ainda não
  exercitados contra a API real.

## [0.8.0] - 2026-08-18

### Added

- Sessão de Vendas completa: `venda list` (`GET /v1/venda/busca`,
  filtros opcionais — diferente de `contrato list`, a API não exige
  intervalo de datas), `venda create` (`POST /v1/venda`), `venda get`
  e `venda update` (`GET`/`PUT /v1/venda/{id}` — a API não expõe
  `PATCH` para vendas), `venda imprimir`
  (`GET /v1/venda/{id}/imprimir`, PDF binário devolvido em base64,
  mesmo tratamento de `nota-fiscal get`), `venda itens`
  (`GET /v1/venda/{id_venda}/itens`), `venda vendedores`
  (`GET /v1/venda/vendedores`, não pagina), `venda proximo-numero`
  (`GET /v1/venda/proximo-numero`, inteiro solto ou `null`, mesmo
  formato de `contrato proximo-numero`) e `venda excluir-lote`
  (`POST /v1/venda/exclusao-lote`, até 10 uuids por chamada). Paths e
  schemas conferidos direto na documentação renderizada (o portal
  bloqueia `WebFetch`), ainda não exercitados contra a API real.

## [0.7.0] - 2026-08-18

### Added

- Sessão de Notas Fiscais completa: `nota-fiscal list`
  (`GET /v1/notas-fiscais`, NFe de produto), `nota-fiscal get`
  (`GET /v1/notas-fiscais/{chave}`), `nota-fiscal vincular-mdfe`
  (`POST /v1/notas-fiscais/vinculo-mdfe`) e `nota-fiscal-servico list`
  (`GET /v1/notas-fiscais-servico`, NFS-e de serviço). Paths e schemas
  conferidos direto na documentação renderizada (o portal bloqueia
  `WebFetch`), ainda não exercitados contra a API real.
- `ApiTransportInterface::requestBinary()`, um caminho de transporte
  dedicado para respostas que não são JSON. `nota-fiscal get` devolve o
  XML da NF-e (ou um ZIP, quando há carta de correção) em vez de JSON; o
  conteúdo cru quebraria tanto `request()` quanto `requestScalar()`
  (ambos tentam decodificar JSON). O comando embrulha o binário em base64
  dentro do envelope de sempre, preservando o contrato de stdout só-JSON.
- `PeriodoPadrao::inicioUltimos15Dias()`/`hoje()`. Diferente dos demais
  endpoints com intervalo obrigatório, `nota-fiscal-servico list` limita
  o intervalo a 15 dias — usar o default de "mês corrente" dos outros
  comandos estouraria esse limite quase sempre.

## [0.6.0] - 2026-08-18

### Added

- Sessão de Contratos completa: `contrato list` (`GET /v1/contratos`),
  `contrato create` (`POST /v1/contratos`) e `contrato proximo-numero`
  (`GET /v1/contratos/proximo-numero`). A criação é uma escrita síncrona —
  diferente das escritas financeiras, não devolve protocolo. A consulta do
  próximo número devolve um inteiro solto no corpo da resposta, não um
  objeto; o transporte HTTP ganhou um caminho de decodificação dedicado a
  esse formato (`ApiTransportInterface::requestScalar`).

## [0.5.0] - 2026-08-18

### Added

- Comando `financeiro saldo-inicial`, completando a sessão de Eventos
  financeiros / diversos (`GET /v1/financeiro/eventos-financeiros/saldo-inicial`).

## [0.4.0] - 2026-08-18

### Added

- Comando `parcela list`, completando a sessão de Parcelas
  (`GET /v1/financeiro/eventos-financeiros/{id_evento}/parcelas`). O
  endpoint não pagina: devolve o array completo de parcelas do evento.

## [0.3.0] - 2026-08-18

### Added

- Comando `transferencia list`, cobrindo o endpoint da sessão de
  Transferências (`GET /v1/financeiro/transferencias`).

## [0.2.0] - 2026-08-18

### Added

- Comandos `categoria configuracao-padrao` e `categoria dre`, cobrindo os
  dois endpoints restantes da sessão de Categorias
  (`GET /v1/categorias/configuracao-padrao` e
  `GET /v1/financeiro/categorias-dre`).
- Testes de comando com `CommandTester` cobrindo exit code, stdout e stderr
  para todos os comandos-folha exceto `auth login` (depende de um listener
  TCP real, sem transporte injetável).
- `.gitattributes` com `export-ignore` para arquivos de desenvolvimento.
- `CONTRIBUTING.md` e `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1).
- Dependabot para `composer` e `github-actions`.
- Cobertura de testes medida com `pcov` no CI (sem gate).
- Arquivo `VERSION` como fonte única da versão do CLI.
- Templates de issue (bug e feature request) e de pull request.
- `shipmonk/composer-dependency-analyser` para detectar dependência não
  usada ou usada sem estar declarada.
- Badges no README (Tests, PHP Version, License) e um parágrafo em inglês
  no topo para descoberta internacional.
- PHPStan passou a analisar `tests/` em level 6, além de `src/` em level max.

### Changed

- CI passou a rodar `composer lint` em vez de invocar `phpcs` diretamente,
  o que passa a cobrir `bin/ca` (antes ignorado silenciosamente).
- `ci.yml` fatiado em `tests.yml`, `static-analysis.yml`, `code-style.yml`,
  `security.yml` (com cron semanal) e `coverage.yml`.
- Actions do GitHub fixadas por SHA de commit em todos os workflows.
- `ext-ctype` e `symfony/http-client-contracts` passaram a ser dependências
  diretas — eram usadas mas resolvidas só transitivamente.
- Piso de PHP subiu para `^8.4` e `symfony/console`, `symfony/dotenv` e
  `symfony/http-client` para `^8.0` (resolve para 8.1.x atual;
  `symfony/http-client-contracts` permanece em `^3.0`, sem release v4). CI:
  `tests.yml` perdeu 8.3 da matriz (agora `8.4`/`8.5`); `static-analysis.yml`,
  `code-style.yml`, `coverage.yml`, `mutation-testing.yml`, `security.yml` e
  `release.yml`, antes fixados em 8.3, passaram para 8.4. README e badge
  atualizados para "PHP 8.4+". O Console 8 renomeou
  `Application::add()` para `addCommand()`; `addCommands()` (usado pelo
  bootstrap em `ContaAzulApplication`) segue existindo e chama o método novo
  internamente, sem impacto — só o helper de teste `CommandTestCase`, que
  chamava `add()` diretamente, precisou de ajuste.
- 21 dos 26 comandos-folha que estendiam `Command` diretamente com nome e
  descrição estáticos migraram para o estilo invokable do Console
  (`__invoke()` + `#[Argument]`/`#[Option]`, sem `configure()`/`execute()`).
  `Pessoa\BatchCommand` e as quatro classes reutilizáveis
  `Support/Resource*Command` continuam no estilo clássico: seus
  nomes/descrições são resolvidos em runtime pelos módulos que as
  instanciam, e `#[AsCommand]` exige valores estáticos.
- `Configuration` trocou os 13 pares `private readonly`/getter por
  propriedades `public readonly`, no mesmo estilo já usado por `TokenData`
  e `CliException`.
- `ProtocolPoller` passou a comparar o status do protocolo contra o novo
  enum `ProtocolStatus` em vez de comparar strings soltas
  (`'SUCCESS'`/`'ERROR'`) diretamente.
- `Pessoa\BatchCommand` passou a receber um `BatchOperation` (enum) em vez
  de uma string literal `'activate'|'deactivate'|'delete'`.
- `BaseClient`, já documentada como fachada legada sem uso fora dos
  próprios testes, ganhou o atributo nativo `#[\Deprecated]` — no
  construtor, já que PHP não permite aplicá-lo à declaração da classe.

### Removed

- `sistema_agentes_ia.html`, arquivo sem relação com o CLI versionado na raiz.
- `api-drift.yml`: sempre gravava `drift=false` (a detecção estava
  inteiramente comentada, esperando uma URL de spec que a Conta Azul não
  publica) e lia como proteção ativa sem ser. Disciplina de checagem virou
  processo manual, documentado no `CONTRIBUTING.md`.

## [0.1.0] - 2026-08-16

Primeira versão tagueada.

### Added

- LICENSE (Apache 2.0).
- `SECURITY.md`, apontando para o GitHub Private Vulnerability Reporting.
- `composer validate --strict` e `composer audit` no CI.
- Matriz de PHP no CI expandida para 8.3, 8.4 e 8.5.

### Changed

- Pacote renomeado de `contaazul-cli/cli` para `heitoralthmann/conta-azul-cli`,
  com aviso de não-oficialidade adicionado ao README.

[Unreleased]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.20.1...HEAD
[0.20.1]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.20.0...v0.20.1
[0.20.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.19.4...v0.20.0
[0.19.4]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.19.3...v0.19.4
[0.19.3]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.19.2...v0.19.3
[0.19.2]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.19.1...v0.19.2
[0.19.1]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.19.0...v0.19.1
[0.19.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.18.0...v0.19.0
[0.18.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.17.1...v0.18.0
[0.17.1]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.17.0...v0.17.1
[0.17.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.15.2...v0.16.0
[0.15.2]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.15.1...v0.15.2
[0.15.1]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/heitoralthmann/conta-azul-cli/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/heitoralthmann/conta-azul-cli/releases/tag/v0.1.0
