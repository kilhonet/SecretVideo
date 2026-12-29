# SecretVideo

**Um player dedicado para assistir a vídeos de vários sites — e salvá-los quando você precisar.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · Português (Brasil) · [Français](README.fr.md)

> Este documento é uma tradução. Em caso de divergência, prevalece a [versão em coreano](README.ko.md).

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/secretvideo?lang=pt)

![Captura de tela do SecretVideo](images/secretvideo-en.webp)

## Visão geral

O SecretVideo é um player em estilo de navegador feito para sites de vídeo. Escolha um site na tela inicial e ele abre na hora; ao colocar um vídeo em tela cheia, ele vira uma pequena **janela PIP** para você continuar assistindo enquanto faz outra coisa.

Quando o vídeo que você está assistindo pode ser salvo, um **botão de download** aparece ao lado da barra de endereços. Um clique salva no formato e na qualidade que você escolheu — original, MP4 ou MP3 — ou salva só as legendas em SRT. Sites que exigem login também funcionam: entre uma vez dentro do SecretVideo e a sessão é mantida.

O bloqueio de anúncios vem ligado, `Ctrl+P` salva a página inteira que você está vendo como imagem e `Ctrl+R` grava o que você está assistindo, com som, como vídeo.

## Recursos

- **Tela inicial de sites** — YouTube, Netflix, TVING, Wavve, Coupang Play, Disney+, Watcha, Laftel, Prime Video, Apple TV+, CHZZK, TikTok e outros em um só lugar. Adicione ou edite a lista como quiser.
- **Tela cheia → PIP automaticamente** — colocar um vídeo em tela cheia o transforma em uma pequena janela sempre no topo. Arraste para onde quiser e redimensione pelas bordas.
- **Botão de download que aparece só quando funciona** — ele desliza para a tela quando há um vídeo pronto para salvar.
- **Formato e qualidade à sua escolha** — Original / MP4 / MP3 / SRT (só legendas), 720p / 1080p / Melhor qualidade. Os MP3 recebem a miniatura do vídeo como capa do álbum.
- **Legendas salvas junto** — quando a página carrega um arquivo de legendas, ele é salvo com o mesmo nome do vídeo.
- **Janela de lista de downloads** — miniaturas e progresso em um relance. Até 3 downloads rodam juntos, com notificação do Windows ao concluir cada um.
- **Amplo suporte a sites** — traz embutido um mecanismo de download muito usado (yt-dlp), então dá para salvar vídeos de muitíssimos sites de vídeo, e em outros sites também dá para salvar o vídeo que está tocando.
- **Continue logado** — faça login em um site dentro do SecretVideo e vídeos exclusivos para membros também podem ser assistidos e salvos.
- **Bloqueio de anúncios** — o uBlock Origin Lite vem embutido e pode ser ligado ou desligado pelo menu. Ele se atualiza sozinho para a versão mais recente.
- **Captura de página inteira** — `Ctrl+P` salva a página completa, incluindo tudo abaixo da dobra, como PNG.
- **Gravação de tela** — o botão Gravar ou `Ctrl+R` grava o que você está assistindo em MP4. Só o som do próprio SecretVideo é gravado.
- **Janela de configurações** — opções de salvamento, qualidade, PIP, aceleração de hardware, extensões e atalhos em uma única janela. Os atalhos podem ser trocados pela tecla que você quiser.
- **Visual escuro** — o próprio programa usa tema escuro, e sites que oferecem tema escuro também aparecem escuros.
- **Lembra suas janelas** — posição/tamanho/estado maximizado da janela principal, posição e tamanho da janela PIP, posição da lista de downloads.

## Download / Instalação

| Pacote | Link |
|---|---|
| Instalador | [Baixar](https://down.kilho.net/secretvideo?lang=pt) |
| Portátil (ZIP) | [Baixar](https://down.kilho.net/secretvideo?lang=pt&nosetup) |

No celular, use o [SecretVideo para Android](https://github.com/kilhonet/SecretVideo-Mobile/blob/main/README.pt-BR.md). Ele adiciona seus próprios arquivos de legenda aos vídeos da web e os reproduz em uma janela pequena enquanto você usa outros aplicativos.

O SecretVideo pode ser usado como aplicativo portátil: descompacte em qualquer lugar e execute `SecretVideo.exe`. O instalador deixa você escolher se cria um atalho na área de trabalho.

**Na primeira execução** ele baixa os componentes necessários para salvar vídeos (mecanismo de download, conversor, bloqueador de anúncios). Aguarde a janela de progresso terminar. Isso acontece uma única vez; depois, só baixa de novo quando um componente mudou.

## Como usar

### Primeiros passos

1. Abra o SecretVideo. A **tela inicial de sites** aparece. Clique no site desejado.
2. Navegue pelo site e reproduza um vídeo como em qualquer navegador.
3. Se o vídeo puder ser salvo, um **botão de download** (↓) aparece à direita da barra de endereços. Clique nele e o salvamento começa na hora.
4. A janela **Lista de downloads** abre automaticamente e mostra o progresso. Ao terminar, aparece uma notificação do Windows; clique nela para abrir a pasta de destino.

A pasta de destino padrão é a pasta **Downloads** do seu PC. Altere em menu (☰) → **Configurações de pasta**, ou abra com **Abrir pasta**.

### A janela

| Controle | O que faz |
|---|---|
| ☰ | Menu |
| ◀ ▶ | Voltar / Avançar |
| Barra de endereços | Normalmente mostra o título da página que você está vendo. Passe o mouse ou clique nela e ela se alarga para você digitar um endereço, ou palavras para pesquisar |
| ⌂ | Voltar à tela inicial de sites (dentro da barra de endereços) |
| ⟳ / ✕ | Recarregar (Parar enquanto uma página carrega; dentro da barra de endereços) |
| ● / ■ | Gravar / Parar gravação (dentro da barra de endereços; sempre visível durante a gravação) |
| ↓ | Botão de download — aparece só quando há um vídeo pronto para salvar |

A barra de endereços fica dentro da barra de título, no topo da janela, deixando mais espaço para a página. Arraste um espaço vazio entre os botões para mover a janela. Quando um site abre uma nova janela, o SecretVideo a abre na janela atual; janelas pequenas, como as de login, abrem separadas.

### Como…

**Salvar um vídeo do YouTube como MP3**
Menu → **Configurações de formato → MP3** e clique no botão de download na página do vídeo. Só o áudio é baixado e convertido para MP3, com a miniatura do vídeo como capa do álbum, para que a capa apareça no Explorador de Arquivos e nos apps de música do celular.

**Salvar também as legendas**
Reproduza o vídeo com as **legendas ativadas** no player e clique no botão de download. O arquivo de legendas que a página carregou (SMI, SRT, VTT, ASS ou SSA) é salvo com o mesmo nome do vídeo, como `Título.mp4` e `Título.srt`, e as legendas aparecem quando você o abre em um player de vídeo.

**Salvar só as legendas, sem o vídeo**
Escolha Menu → **Configurações de formato → SRT** e clique no botão de download: só as legendas são salvas, em um arquivo SRT. Quando há legendas em vários idiomas, como no YouTube, o SecretVideo escolhe primeiro o idioma da própria interface e depois o idioma original do vídeo; se nenhuma legenda foi enviada, ele pega as automáticas no idioma original. Para voltar a salvar vídeos, retorne ao formato anterior.

**Obter um arquivo que toque na TV ou em outros dispositivos**
Escolha **Configurações de formato → MP4**. Na mesma resolução, o SecretVideo prefere o formato H.264, amplamente compatível, então é menos provável que o arquivo não abra em um player básico ou na TV. **Original** salva o que o site fornece como está (unido em MP4 quando necessário).

**Economizar espaço, ou obter a melhor qualidade**
Em **Qualidade do download** escolha **720p**, **1080p** (padrão) ou **Melhor qualidade**. 720p e 1080p significam "até essa resolução": se ela não estiver disponível, usa-se a imediatamente abaixo.

**No Wi-Fi ou na rua, quando a conexão oscila**
Escolha **Velocidade do download → Estável**. Ele baixa uma parte por vez, então o download segue firme mesmo com a conexão oscilando. Se a sua conexão é rápida, **Rápido** (várias partes ao mesmo tempo) é bem mais veloz. O padrão é **Normal**.

**Vídeos exclusivos para membros que exigem login**
Faça login no site dentro do SecretVideo como faria normalmente. O login é mantido, então a partir daí os vídeos de membros tocam direto, e o botão de download aparece sempre que um vídeo puder ser salvo.

**Baixar uma playlist inteira**
Em uma página de playlist do YouTube, clique no botão de download para baixar a lista inteira, um vídeo após o outro.

**Sites em que você rola de vídeo em vídeo (TikTok e similares)**
O SecretVideo percebe qual vídeo está tocando mesmo quando o endereço da página não muda, então basta rolar até o que você gosta e clicar no botão de download.

**Sites de streaming como CHZZK e Twitch**
Reproduza um VOD ou clipe e o botão de download aparece para você salvar na hora.

**Links antigos do Naver TV e clipes do Naver**
Os vídeos do Naver TV foram transferidos para os clipes do Naver, mas, se você abrir um endereço antigo do Naver TV ou um link copiado da busca do Naver, ainda pode salvar o vídeo direto no visualizador de clipes. Ao rolar para o próximo vídeo, é salvo o que você está assistindo no momento.

**Continuar assistindo enquanto trabalha (PIP)**
Coloque um vídeo em **tela cheia** e o SecretVideo vira automaticamente uma pequena janela PIP sempre no topo.
- **Arraste** a janela para movê-la.
- Segure uma **borda** para redimensionar.
- Menu do **botão direito**: Voltar à janela normal / Mudar para tela cheia / Sempre no topo ligado ou desligado / Sair.
- **Mudar para tela cheia** ocupa o monitor inteiro. Pressione `ESC` para voltar à janela original.
- Quando o site sai da tela cheia, a janela volta ao tamanho e à posição anteriores.
- A posição e o tamanho da janela PIP são lembrados para a próxima vez.
- Se não quiser isso, desligue Menu → **Ativar PIP ao entrar em tela cheia**. A tela cheia então usa o monitor inteiro, como em um navegador comum.

**Guardar uma página inteira como imagem**
Pressione `Ctrl+P`. A **página inteira** — não só a parte visível, mas tudo abaixo da dobra — é salva na pasta de destino como `SecretVideo-001.png` e uma notificação aparece. Útil para guardar postagens, comentários ou telas com legendas.

**Guardar o que você está assistindo como vídeo**
Passe o mouse sobre a barra de endereços e clique no botão **Gravar** (●) que aparece na ponta direita, ou pressione `Ctrl+R`. A gravação começa e o botão vira ■. Clique de novo para parar; o vídeo é salvo na pasta de destino com um nome como `SecretVideo-001.mp4` e uma notificação aparece.
- Só o **som que sai do SecretVideo** é gravado. Músicas de outros programas e sons de notificação do Windows ficam de fora.
- Se você mover a janela durante a gravação, a gravação acompanha. O tamanho da gravação é o da janela no início, então ajuste o tamanho antes de começar.
- Se você fechar o programa durante a gravação, o vídeo gravado até ali é finalizado e salvo.

**Anúncios atrapalham / um site falha por causa do bloqueio de anúncios**
O bloqueio de anúncios (uBlock Origin Lite) vem ligado. Se um site específico não funcionar direito, desligue-o por um tempo em Menu → **Extensões** (ou **Configurações → Extensões**). Quando sai uma nova versão do bloqueador, ela é trocada automaticamente na próxima vez que você abrir o programa.

**Gerenciar arquivos baixados (janela Lista de downloads)**
Abra a qualquer momento em Menu → **Lista de downloads**. Cada linha mostra miniatura, título, origem e status (Ocioso → Análise → Recebendo → Convertendo → Concluído), e o fundo da linha mostra o progresso.
- **Clique duplo**: abrir o arquivo baixado
- **Tecla Delete**: remover da lista
- **Botão direito**: Ir à origem / Abrir pasta / Ver log / Excluir
- Ao baixar vários vídeos, até 3 rodam juntos e os demais esperam a vez.
- Fechar a janela ou pressionar `ESC` apenas a oculta; os downloads continuam.
- Clicar no botão de download de um vídeo já baixado ou em download abre esta janela e mostra o status dele.
- Se você fechar o SecretVideo antes de tudo terminar, ele informa quantos downloads faltam e pergunta se deseja sair.

**Baixar o mesmo vídeo duas vezes**
Se já existir um arquivo com o mesmo nome, ele não é sobrescrito; um número como `(1)`, `(2)` é adicionado.

**Editar a tela inicial de sites**
Use **Edit** na tela inicial para adicionar ou remover sites, e **Reset** para restaurar a lista padrão. Manter só os sites que você realmente usa deixa o início mais rápido.

**Continuar da página em que você parou**
Coloque Menu → **Configurações → Geral → Continuar da última página ao iniciar** em **Ligado** e, na próxima vez, o SecretVideo abre a última página em que você estava em vez da tela inicial de sites. Voltar para **Desligado** também apaga o endereço lembrado.

**Trocar os atalhos**
Em Menu → **Configurações → Atalhos**, troque **Captura de tela** (padrão `Ctrl+P`) e **Iniciar/parar gravação** (padrão `Ctrl+R`). Clique em um campo e aparece "Pressione uma tecla…"; pressione a tecla desejada e ela é definida na hora.
- `Backspace`: voltar à tecla padrão só dessa ação
- `Esc` ou clicar de novo no mesmo campo: sair sem alterar
- Uma tecla já usada por outra ação não é aceita; aparece o aviso **Já usada por '…'.**

**Desenhar a tela sem a placa de vídeo**
Em Menu → **Configurações → Geral → Aceleração de hardware**, escolha **Desligado**: a tela é desenhada e os vídeos são reproduzidos pela CPU em vez da placa de vídeo. A mudança vale depois de reiniciar o programa.

### Aviso sobre direitos autorais

O SecretVideo é uma ferramenta para assistir e guardar (salvar e gravar), para uso pessoal, vídeos que você tem o direito de usar. Respeite os termos de serviço e os direitos autorais de cada site.

## Configuração

Tudo é alterado em uma única janela em Menu (☰) → **Configurações** (Geral, Extensões, Atalhos). Em **Sobre** você vê a versão e os avisos de código aberto. Os itens mais usados também podem ser alterados direto pelo menu. As mudanças valem na hora e são salvas automaticamente.

| Item | O que define | Padrão |
|---|---|---|
| Configurações de pasta / Abrir pasta | Onde os arquivos são salvos | Pasta Downloads |
| Configurações de formato | Original / MP4 / MP3 / SRT (só legendas) | Original |
| Velocidade do download | Estável / Normal / Rápido | Normal |
| Qualidade do download | 720p / 1080p / Melhor qualidade | 1080p |
| Lista de downloads | Mostrar ou ocultar a janela da lista | Abre sozinha ao iniciar um download |
| Continuar da última página ao iniciar | Ligado / Desligado | Desligado |
| Ativar PIP ao entrar em tela cheia | Transformar a tela cheia em janela PIP | Ligado |
| Extensões | Bloqueio de anúncios ligado ou desligado | Ligado |
| Aceleração de hardware | Ligado / Desligado (vale após reiniciar) | Ligado |
| Atalho — Captura de tela | Salvar a página inteira como imagem | `Ctrl+P` |
| Atalho — Iniciar/parar gravação | Gravação de tela | `Ctrl+R` |

O idioma da interface segue o formato regional do Windows (coreano, inglês, japonês, chinês, russo, italiano, francês ou espanhol).

## Requisitos

- Windows 10 ou Windows 11, **64 bits**
- Microsoft Edge WebView2 Runtime (já presente no Windows 11 e no Windows 10 recente; o instalador o adiciona se estiver faltando)
- Conexão com a Internet (download de componentes na primeira execução, assistir e salvar vídeos)
- Windows 10 versão 2004 ou posterior para gravar também o som

## Atualizações

O SecretVideo **não** se atualiza sozinho. Novas versões são publicadas manualmente após verificação interna e anunciadas na [página do SecretVideo](https://kilho.net/secretvideo). Veja o [aviso sobre a política de atualizações](https://en.kilho.net/archives/notice/2940).

A única exceção é o bloqueador de anúncios embutido (uBlock Origin Lite): quando sai uma nova versão, ele é trocado automaticamente pela mais recente na próxima vez que você abrir o programa.

## Licença

O SecretVideo é **Freeware**.

Você pode usá-lo em qualquer lugar — em casa, no escritório, em escolas e em órgãos públicos — e redistribuí-lo livremente em sua forma não modificada.

## Links

- Site: <https://kilho.net/secretvideo>
- SecretVideo para celular (Android): <https://github.com/kilhonet/SecretVideo-Mobile>
- Fórum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
