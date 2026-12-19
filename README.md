# MyKodi_PublicLibrarian

**Uma build para Kodi feita por portugueses e para portugueses.** A edição pública do MyKodi combina uma skin pensada para navegar com o comando da televisão, que também funciona com teclado e rato no PC, e um assistente que configura o Kodi em português de Portugal.

**A reprodução online de filmes e séries através do Umbrella trabalha exclusivamente com Real-Debrid na configuração suportada pelo MyKodi.** Para a usar, precisas de Internet e de uma conta Real-Debrid ativa. A edição pública vem sem contas pessoais pré-configuradas. Podes usar a skin e a tua biblioteca local independentemente da autorização do Real-Debrid.

## Lançamento público 1.3.55

Descarrega o ficheiro [MyKodi_PublicLibrarian.zip](https://github.com/jex276/MyKodi_GT/releases/download/v1.3.55/MyKodi_PublicLibrarian.zip) da [release v1.3.55 do MyKodi GT](https://github.com/jex276/MyKodi_GT/releases/tag/v1.3.55). Mantém o ZIP fechado para o instalar no Kodi.

**SHA-256 do ZIP**  
`c086c44032c9b98b2b9dd1775696efa9cd3c862644ffe6d0a10a6fff49042015`

Esta edição corrige a gestão dos trailers quando mudas rapidamente de filme durante o arranque do vídeo. Inclui também a correção do arranque da intro quando escolhes instalar apenas o Néon intenso.

### O que inclui

- **Skin MyKodi** com separadores Início, Filmes, Séries e Pesquisar. Inclui categorias Umbrella, fanart, sinopses, elenco e filas de capas com destaque de foco.
- **Português de Portugal** na interface e nos metadados quando disponíveis. Inclui relógio de 24 horas, preferência por áudio no idioma original e pesquisa de legendas em português de Portugal e do Brasil através do a4kSubtitles.
- **Umbrella com CocoScrapers** e integração com o menu de reprodução do TMDb Helper. O assistente oferece a autorização nativa do Real-Debrid antes de mostrar o relatório final.
- **Trailers** pelo YouTube, com reprodução automática só no Início por defeito, modo manual e diagnóstico de tempos opcional.
- **Dois vídeos iniciais no ZIP.** O assistente permite instalar o original, o Néon intenso a 1080p e 60 fps ou os dois. Com os dois instalados, podes pré-visualizar e escolher nas definições da skin. Com apenas um, tens um interruptor para ligar ou desligar a intro. Numa instalação nova com ambos, toca o original por defeito.
- **Armazenamento** com resumo do espaço livre e da cache de imagens, limpeza manual e limpeza automática opcional de imagens antigas.

## Compatibilidade e preparação

- **Kodi 21 Omega** em **Android TV ARM64** ou num **PC com Windows, macOS ou Linux**.
- **Na Android TV**, o assistente oferece os perfis **NVIDIA SHIELD TV Pro (2019)**, **NVIDIA SHIELD TV (2017)** e **Xiaomi Mi Box 3s original**, além de **Normal**, que conserva a configuração de cache do Kodi. A SHIELD TV em formato tubo fica fora dos perfis. Na Mi Box 3s, a compatibilidade das dependências ARM64 depende do sistema instalado e ainda está por validar.
- **No PC**, escolhe o perfil **Normal**. A navegação funciona com teclado, rato ou comando.
- **Trailers no PC.** O YouTube precisa do **InputStream Adaptive** para tocar os trailers. O ZIP só inclui a versão para Android ARM64. No Windows e no macOS, este componente já vem com o Kodi oficial. No Linux, instala-o antes da build pelo gestor de pacotes da distribuição (por exemplo, `sudo apt install kodi-inputstream-adaptive` em Ubuntu e Debian).
- Copia o ZIP para uma pen USB ou para uma pasta a que o Kodi tenha acesso. O ZIP inclui os pacotes da build para instalação offline. Para uma preparação totalmente offline, leva também o instalador oficial do Kodi. A autorização do Real-Debrid, os catálogos online e os trailers precisam de Internet.

## 1. Instalar o Kodi 21 Omega

### Na Android TV

1. Abre a **Google Play Store**, procura **Kodi** e confirma que a versão instalada pertence à série **21 Omega**. Se a loja disponibilizar outra série, procura um APK **21 Omega** na lista oficial ARM64.
2. Se usares o APK, copia-o para a pen USB ou para a box. Abre-o com o gestor de ficheiros. Se o Android pedir autorização para instalar aplicações dessa origem, dá-a ao gestor de ficheiros que estás a usar e conclui a instalação.
3. Abre o Kodi uma vez e concede acesso aos ficheiros quando o Android o pedir, para que o Kodi possa ler a pen ou a pasta que contém o ZIP.

[APK oficiais ARM64 do Kodi](https://mirrors.kodi.tv/releases/android/arm64-v8a/) · [Guia oficial de instalação do Kodi para Android](https://kodi.wiki/view/HOW-TO:Install_Kodi_for_Android)

### No PC

1. **Windows.** Descarrega o instalador **64-bit** da série **21 Omega** e conclui a instalação.
2. **macOS.** Descarrega o ficheiro DMG da série **21 Omega** para o teu processador (Intel ou Apple Silicon) e arrasta o Kodi para **Aplicações**. Se o macOS bloquear a primeira abertura, abre-o com o botão direito → **Abrir**.
3. **Linux.** Instala o Kodi 21 pelo gestor de pacotes ou pela loja da distribuição (por exemplo, o PPA oficial do Kodi no Ubuntu ou o Flathub). Instala também o `kodi-inputstream-adaptive`. Na versão Flatpak, este componente já vem incluído.
4. Abre o Kodi uma vez para que crie a sua pasta de configuração.

[Transferências oficiais do Kodi](https://kodi.tv/download/) · [Arquivo oficial de versões do Kodi](https://mirrors.kodi.tv/releases/) · [Guia oficial de instalação do Kodi](https://kodi.wiki/view/Installing)

## 2. Instalar a build MyKodi

1. Descarrega `MyKodi_PublicLibrarian.zip`. Na Android TV, copia o ZIP fechado para a pen. No PC, basta guardá-lo numa pasta, como **Transferências**.
2. No Kodi, abre **Definições → Sistema → Add-ons → Origens desconhecidas** e confirma o aviso.
3. Volta a **Add-ons**, abre o instalador de pacotes (ícone da caixa aberta) e escolhe **Instalar de um ficheiro ZIP**. Se a interface ainda estiver em inglês, procura **Install from zip file**.
4. Seleciona a pen ou a pasta local onde guardaste o ficheiro, escolhe o ZIP da edição pública e espera pela confirmação do Kodi.
5. Abre **Add-ons → Add-ons de programas**, entra em **MyKodi 1.3.55_PublicLibrarian** e escolhe **Instalar / configurar MyKodi**.
6. Confirma a instalação e escolhe os vídeos iniciais. Numa instalação nova, escolhe também o modelo da tua box ou **Normal** (no PC, escolhe sempre **Normal**) e confirma o resumo.
7. Espera que o assistente termine. Para ativar a reprodução online, segue o passo seguinte quando aparecer a opção **Ligar Real-Debrid**.

[Guia oficial do instalador de add-ons do Kodi](https://kodi.wiki/view/Add-on_manager)

## 3. Ligar o Real-Debrid e concluir

1. Seleciona **Ligar Real-Debrid** no assistente. Se já tiveres uma conta configurada no Umbrella, o assistente reutiliza-a.
2. Lê o QR apresentado pelo Umbrella com o telemóvel. Se o diálogo mostrar um endereço e um código em vez do QR, abre a página oficial de autorização, inicia sessão na tua conta e introduz o código mostrado no ecrã.
3. Aguarda que o diálogo de autorização feche e verifica o estado do Real-Debrid no **relatório final**. Se preferires ligar mais tarde, escolhe **Agora não**. Depois podes autorizar em **Umbrella → Definições → Providers → Real-Debrid → Autorizar**.
4. Fecha o relatório e reinicia o Kodi quando o assistente o sugerir:
   - **Android TV e macOS:** escolhe **Fechar Kodi** e volta a abrir o Kodi a partir do menu de aplicações.
   - **Windows e Linux:** escolhe **Reiniciar Kodi** e o Kodi volta a abrir sozinho.

[Página oficial de autorização de dispositivos Real-Debrid](https://real-debrid.com/device)

## Atualizar uma instalação existente

Instala o novo ZIP, abre novamente o assistente e executa **Instalar / configurar MyKodi**. Escolhe os vídeos que queres manter instalados e reinicia o Kodi no fim. O assistente mantém o perfil de cache já configurado.

## Depois de instalar

- **Filmes e séries.** Abre um título e usa **Reproduzir** para ver as ações do Umbrella. Na biblioteca local, o Kodi continua a reproduzir os teus próprios ficheiros.
- **Intro e cache.** Vai a **Definições → Interface → Configurar skin → Intro e armazenamento**. Aí podes escolher ou pré-visualizar a intro, consultar o espaço ocupado e limpar a cache de imagens.
- **Trailers.** Na secção **Trailers** das definições da skin escolhes **Só no Início**, **Automático** ou **Manual**. Se estiveres a investigar um atraso, ativa **Diagnóstico de trailers**, testa um título e volta a **Ver último diagnóstico**.
