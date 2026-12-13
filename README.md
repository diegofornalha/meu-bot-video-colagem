# meu-bot-video-colagem

O **Vídeo de colagem** do [meu-bot](https://github.com/diegofornalha/meu-bot): uma história real contada em cima de um
mapa, de 25 a 60 segundos, com narração. O mapa é gravado em papel, a câmera voa entre os lugares de verdade, e
recortes, tinta amarela e letras de recorte caem na palavra em que são ditos. O agente pesquisa e escreve o roteiro com
as fontes, a voz local narra (ou você envia o áudio), ele monta a cena e só renderiza com o seu OK na folha de teste.

Módulo `video-colagem`, página **Estúdio de colagem** em `127.0.0.1:8881`. Antes morava em `colagem/` do
[meu-bot-video](https://github.com/diegofornalha/meu-bot-video); o histórico veio junto.

## Instalar colando o link

1. No meu-bot, abra **Módulos › Meus módulos › Importar pelo link**.
2. Cole `https://github.com/diegofornalha/meu-bot-video-colagem`.
3. Confira a prévia (nome, descrição, requisitos, porta 8881, versão e commit) e clique em **Instalar**.
4. Abra o **Estúdio de colagem** e escreva que história o vídeo deve contar.

**Atualizar** baixa de novo e mostra o commit novo antes de trocar. **Remover** para a página e apaga a cópia. Os
projetos e vídeos ficam em `~/.local/share/meu-bot-video/colagem`, a mesma pasta de quando o módulo vinha no
meu-bot-video, então nada se perde ao trocar de um para o outro.

Requisitos: Claude Code, Node 22 ou mais novo, ffmpeg e Python 3.9 ou mais novo. Na primeira vez o Estúdio baixa os
tipos de letra e os mapas (cerca de 8 MB, conferidos por sha256) e monta um Python só dele (cerca de 180 MB). A voz local
é a do Vídeo cartoon; sem ela, envie o áudio da narração.

## Rodar pelo terminal

```sh
git clone https://github.com/diegofornalha/meu-bot-video-colagem
cd meu-bot-video-colagem
sh modulo-colagem/instalar.sh          # sobe o Estúdio em http://127.0.0.1:8881
sh modulo-colagem/testar.sh            # termina em teste=ok
sh modulo-colagem/desinstalar.sh       # para a página; nunca apaga dados
```

Sem `MODULO_PAGINA_TOKEN` a página abre sem token (só em `127.0.0.1`). Para testar sem tocar no Estúdio de verdade nem
nos seus projetos, use outra porta, outra pasta de dados e pule os downloads:

```sh
D=$(mktemp -d); echo tokenDeTeste > "$D/pagina.token"
export MODULO_DIR="$D" MODULO_PAGINA_TOKEN="$D/pagina.token" MODULO_DADOS="$D/dados" PORTA_DE_TESTE=8882
sh modulo-colagem/instalar.sh
open "http://127.0.0.1:8882/?token=tokenDeTeste"
sh modulo-colagem/testar.sh
sh modulo-colagem/desinstalar.sh
```

| Variável | Padrão | Para quê |
|---|---|---|
| `MODULO_DADOS` ou `MEU_BOT_VIDEO_DADOS` | `~/.local/share/meu-bot-video` | onde ficam projetos, tipos, mapas e o Python (em `colagem/`) |
| `MEU_BOT_VIDEO_ENTREGAS` | `entregas` do `config.json` | para onde vai o MP4 pronto (em `colagem/`) |
| `MODULO_PAGINA_TOKEN` | nenhum | arquivo com o token que a página exige |
| `MODULO_OPCOES` | `~/.local/share/meu-bot/modulos/video-colagem/opcoes.json` | as opções salvas no app |
| `PORTA_DE_TESTE` | `8881` | outra porta, para testar ao lado do Estúdio de verdade |
| `COLAGEM_SEM_BAIXAR` | vazio | `1` não baixa nada ao ligar (o Estúdio baixa no primeiro vídeo) |

## O que tem aqui

```
modulos.json            a ficha do módulo (um só), a que o meu-bot lê na prévia
config.json             caminhos padrão: a voz local (lemo) e a pasta de entregas
modulo-colagem/         instalar.sh, desinstalar.sh e testar.sh (o contrato do meu-bot)
colagem/                o Estúdio: server.mjs, roteiro.mjs, python.mjs, fontes.mjs, voz.py, ui/, base/ e exemplos/
  CONTRATO.md           o que a cena (cena.py) tem de declarar
  MANUAL.md             o ofício e o visual, que o agente lê antes de montar
ferramentas/checar.sh   a prova: sintaxe, JSONs, versão e testes; termina em "erros: 0"
tests/                  o contrato com o meu-bot e uma instalação de verdade numa porta livre
CHANGELOG.md            o que mudou em cada versão
```

## Versões

`x.y.z` em três lugares sempre iguais: `versao` no `modulos.json`, a seção de cima do `CHANGELOG.md` e a marca
`video-colagem-v<versão>` no git (criada sozinha ao mesclar). O que está na `main` é o que o app baixa.

## PR entra sozinha

Como no meu-bot: PR de quem é do repositório entra na `main` sem ninguém apertar botão.

- **Testes** (`testes.yml`) roda o `ferramentas/checar.sh` em toda PR, inclusive de fork, só com leitura e sem segredo.
- **Revisão Claude** (`revisao-pr.yml`) comenta a PR quando ela abre (precisa do segredo `CLAUDE_CODE_OAUTH_TOKEN`).
- **Entrar** (`entrar.yml` + `ferramentas/entrar.mjs`) junta a PR com a `main`, roda a checagem e, passando, mescla e
  cria a marca da versão.
- **Segura a PR:** rascunho, rótulo `nao-mesclar`, "NÃO MESCLAR" no título, conversa da revisão sem resolver, conflito
  ou checagem falhando. PR de fork e PR que mexe em `.github/workflows` entram à mão.

Como contribuir: [CONTRIBUTING.md](CONTRIBUTING.md). Licença: [MIT](LICENSE).
