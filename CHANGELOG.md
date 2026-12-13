# Changelog do Vídeo de colagem

A versão vale aqui, no `modulos.json` (módulo `video-colagem`) e na marca `video-colagem-v<versão>` do git. Até a
0.1.0 o módulo morava no repositório [meu-bot-video](https://github.com/diegofornalha/meu-bot-video), em `colagem/`.

## 0.1.1 — 2026-12-13

### Mudou
- **Repositório próprio**: o Vídeo de colagem passa a morar em `diegofornalha/meu-bot-video-colagem` e se instala
  colando o link em Módulos › Meus módulos. O id (`video-colagem`), a porta (8881) e a pasta dos dados
  (`~/.local/share/meu-bot-video/colagem`) são os mesmos: os projetos de antes continuam lá.
- Para testar sem tocar no Estúdio de verdade, os scripts aceitam `PORTA_DE_TESTE` (outra porta),
  `MODULO_DADOS` (outra pasta de dados) e `COLAGEM_SEM_BAIXAR=1` (não baixa tipos, mapas nem o Python ao ligar).

## 0.1.0 — 2026-12-11

### Novo
- **Estúdio de colagem**: uma história real contada em cima de um mapa, de 25 a 60 segundos, com narração. O mapa é
  gravado em papel, a câmera voa entre os lugares de verdade, e recortes, tinta amarela e letras de recorte caem na
  palavra em que são ditos. Tudo é desenhado por código neste computador: não usa Blender nem navegador.
- O vídeo passa por três paradas em que você decide. O **roteiro**: o agente pesquisa a história e devolve uma frase
  por batida, os lugares, o número da revelação, o que é disputado e as fontes com link; você edita, pede outro ou
  confirma. A **narração**: você ouve a voz antes de qualquer desenho e pode mudar o texto, a voz ou a velocidade.
  A **folha de teste**: doze quadros do vídeo e a tabela do que aparece em cada batida; você aprova ou pede um ajuste
  em uma frase.
- **Narração pelas duas vias**: a voz local deste computador (Santa, Dora ou Alex) ou um áudio seu (mp3, wav ou m4a).
  Com o áudio enviado, o roteiro é a transcrição dele, dividida em batidas, e a parada da narração é pulada.
- **Dois formatos**: horizontal 16:9 (1920 × 1080) e vertical 9:16 (1080 × 1920), cada um com uma cena de exemplo que
  funciona (a compra do Alasca e a compra do Acre), de onde o agente parte.
- **Qualquer lugar do mundo**: o mapa é montado por configuração (janela, região em destaque, fronteiras da época,
  cidades e nomes), com os dados do Natural Earth. Regiões históricas ou bíblicas entram como um contorno aproximado.
- **Conferência antes de você ver**: erro na cena, palavra que não está na narração, mapa acabando dentro do quadro,
  texto cortado na borda, quadro vazio e trecho parado reprovam a cena; o agente tem até duas correções.
- **Som**: a voz mais os efeitos de papel, marcador e carimbo, feitos por código e presos aos mesmos quadros.
- Os tipos de letra e os mapas são baixados na primeira vez, de endereço fixo e conferidos por sha256; o Python das
  cenas fica num ambiente só do módulo. Nada disso vai para o repositório.
- O Estúdio lê a mesma memória de gostos dos outros Estúdios (`GOSTOS.md`).
- Entrega em MP4 com som, "Baixar" e "Salvar em uma pasta…". Cada ajuste vira uma versão nova; as anteriores ficam.
