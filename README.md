# LMScenova - Larp

**Português** · [English](README.en.md)

**Port não oficial do [larp](https://github.com/larpcity/larp) para placas AMD Radeon RX 580 de 8 GB.**

> **Versão experimental.** Espere travadas, fps baixo e erros. Este pacote **não** é uma versão oficial do LarpCity: não peça suporte a eles sobre ele.
>
> **Nenhum arquivo do jogo vem aqui.** Você precisa da sua própria cópia (build 1.0.2.1).

Este repositório guarda só a release pronta para baixar (na aba **Releases**) e esta explicação. O código das mudanças vai dentro do próprio zip, na pasta `codigo`.

O lançador e os textos dentro do pacote estão em português do Brasil.

---

## Sumário

- [O que é](#o-que-é)
- [O que precisa](#o-que-precisa)
- [Como instalar e jogar](#como-instalar-e-jogar)
- [O lançador](#o-lançador)
- [A primeira vez é lenta](#a-primeira-vez-é-lenta)
- [Teclas](#teclas)
- [Opções e gráficos](#opções-e-gráficos)
- [Atualizações](#atualizações)
- [Problemas conhecidos](#problemas-conhecidos)
- [Como relatar um problema](#como-relatar-um-problema)
- [As pastas do pacote](#as-pastas-do-pacote)
- [Como funciona por dentro](#como-funciona-por-dentro)
- [Perguntas frequentes](#perguntas-frequentes)
- [Licenças e código-fonte](#licenças-e-código-fonte)

---

## O que é

O **larp** é um programa livre que roda no PC a versão de Xbox Series (build 1.0.2.1) do jogo. Ele faz o papel do console: carrega o executável do Xbox, responde às chamadas do sistema e traduz os gráficos para a placa do PC.

O larp oficial pede uma placa moderna. A RX 580 (arquitetura Polaris, de 2017) não tem vários recursos que ele usa, e por isso o larp oficial recusa essa placa. O **LMScenova - Larp** é um pacote que junta:

- o larp com mudanças para a RX 580, renomeado para `Scenova-Larp.exe`;
- o **vkd3d-proton 3.2** modificado, que roda os gráficos através do Vulkan;
- o **DXVK** (só o `dxgi.dll`);
- um **lançador** (`LMScenova-Larp.exe`) que substitui os scripts `.cmd`/`.ps1`: escolhe a pasta do jogo, abre o jogo com as configurações certas e mostra os erros numa janela.

## O que precisa

| | |
|---|---|
| Sistema | Windows 10 ou 11, 64 bits |
| Placa de vídeo | AMD Radeon RX 580 de **8 GB** (a única testada), com driver AMD Adrenalin recente |
| Jogo | A **sua** cópia da versão de Xbox Series, **build 1.0.2.1** |
| Disco | Uns **6 GB livres** para o cache de shaders |
| .NET | .NET Framework 4.8 (já vem no Windows 10 1903 ou mais novo e no Windows 11) |

## Como instalar e jogar

1. Baixe o zip mais recente na aba **Releases** deste repositório.
2. Extraia o zip **inteiro** para uma pasta sua, por exemplo `D:\Jogos\LMScenova-Larp`.
   - Não use `Arquivos de Programas`.
   - Não extraia dentro da pasta do jogo.
   - Não abra o lançador direto de dentro do zip.
3. Abra o **`LMScenova-Larp.exe`**.
   - Se o Windows mostrar *"O Windows protegeu o computador"*, clique em **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece porque o lançador não tem assinatura digital.
4. Na primeira vez, o lançador abre o seletor de pastas. Mostre a pasta onde está o `game_scarlett_master.exe`. Se você escolher a pasta acima dela, ele também acha. A escolha fica guardada.
5. Clique em **Jogar**.

Nas próximas vezes, é só abrir o `LMScenova-Larp.exe` e clicar em **Jogar**.

Para desinstalar, apague a pasta. Antes, guarde a pasta `data` se quiser manter os jogos salvos.

## O lançador

O lançador tem quatro páginas no menu da esquerda.

Ele fala **português e inglês**: segue o idioma do Windows (ou o formato regional, se for português) e o botão **PT / EN**, no alto da janela, troca na hora.

### Jogar

- **Status:** "Pronto para jogar", "Jogo aberto" ou o que falta (por exemplo, escolher a pasta do jogo).
- **Pasta do jogo:** o caminho escolhido e o link **Trocar**.
- **Botão Jogar:** abre o jogo. Enquanto o jogo roda, o lançador fica minimizado e volta quando o jogo fecha.
- **Ajustes rápidos:** console (Series S ou Series X) e quadros por segundo (30, 40 ou 60).
- **Teclas no jogo** e um aviso com os problemas conhecidos.

Quando o jogo fecha com erro, o lançador mostra um aviso no topo com o motivo, o código do erro e a última linha do log, além dos botões **Juntar os logs** e **Abrir a pasta de logs**. Se a placa travou ("device removed"), o aviso diz isso.

### Opções

- **Console:** Series S (recomendado para 8 GB, usa menos memória de vídeo) ou Series X.
- **Quadros por segundo:** 30, 40 ou 60. Na RX 580 o jogo quase nunca passa de 18, então 30 é o mais estável.
- **Memória para texturas e modelos (MB):** deixe em `default`. Só um número menor que o do jogo (3977 no Series S, 6236 no Series X) muda algo, por exemplo 2000, se a memória de vídeo encher.
- **Gráficos:** o botão **Voltar às opções leves da RX 580** recria as opções gráficas leves (guarda uma cópia da anterior). O botão **Abrir o settings.ini** abre o arquivo de opções do jogo.
- **Pasta do jogo:** mostra e troca a pasta.

Tudo isso é gravado no `options.ini` e vale a partir do próximo **Jogar**.

### Relatar problema

Os botões **Juntar os logs** e **Abrir a pasta de logs**. Veja [Como relatar um problema](#como-relatar-um-problema).

### Licenças

O que vem no pacote, a licença de cada parte e os botões para abrir as pastas `licencas` e `codigo` e o LEIAME.

## A primeira vez é lenta

O jogo usa dezenas de milhares de *shaders* (os programas que a placa de vídeo roda para desenhar). O larp traduz cada um para a placa do PC na primeira vez que o jogo precisa dele, e o driver da AMD ainda compila o resultado.

- Na primeira vez, o menu e o começo do jogo **travam bastante**, e algumas coisas demoram a aparecer.
- **Não feche no meio.** O que fica pronto é guardado na pasta `cache`, e cada vez que você joga fica mais rápido.
- Na tela cinza do começo, aperte **Enter** (ou **Start**/**A** no controle).

## Teclas

| Tecla | O que faz |
|---|---|
| **F10** | Opções do jogo e gráficos |
| **F9** | Painel de desempenho (mostra o fps real) |
| **F7** | Primeira pessoa |
| **Enter** | Sai da tela cinza do começo |

Teclado e mouse funcionam direto. Para mudar as teclas, copie `controls.example.ini` para `controls.ini` (na mesma pasta) e edite.

> O contador de fps de programas externos (overlay da AMD, por exemplo) mostra a taxa em que a imagem é apresentada, não o fps real do jogo. Use o **F9**.

## Opções e gráficos

Na primeira vez que você joga, o lançador cria o preset gráfico leve com que a RX 580 foi testada (o arquivo `data\7952987A\settings.ini`):

- FSR em modo desempenho;
- nitidez do FSR **desligada**;
- texturas dois níveis abaixo (sem isso a memória da placa enche e as texturas somem);
- sem desfoque de movimento e sem geração de quadros;
- sombras, luz, reflexos, água, árvores, cabelo, partículas, volumétricos e ray tracing **no mínimo**;
- menos detalhe ao longe (`object_detail_distance 0.5`), menos grama (`grass_lod 0.25`) e sem objetos muito pequenos (`small_cull_threshold 4`): menos desenhos por quadro.

A resolução fica a do jogo, e os quadros por segundo vêm do lançador.

Mude o que quiser no **F10**. O botão **Voltar às opções leves da RX 580**, na página Opções, volta a esse ponto.

## Atualizações

Quando houver uma versão nova, o lançador mostra **"Nova versão disponível"** com o botão **Atualizar agora**.

- Ele baixa a versão nova da aba **Releases** deste repositório, confere o arquivo (SHA-256) e troca o que mudou.
- Ele guarda uma cópia de cada arquivo trocado até terminar. Se algo falhar, a versão atual continua como estava.
- Os seus **jogos salvos** (`data`), o **cache**, os **logs** e as **suas opções** continuam.
- Feche o jogo antes de atualizar.

Para saber se há versão nova, o lançador consulta o GitHub ao abrir. Ele **não envia nenhum dado seu**. Sem internet, ele só não avisa, e o **Jogar** funciona normalmente.

## Novidades

O que mudou em cada versão está em [NOVIDADES.txt](NOVIDADES.txt) (e em inglês, [CHANGELOG.txt](CHANGELOG.txt)). O lançador mostra a parte da versão nova logo depois de atualizar.

## Problemas conhecidos

- **Desempenho:** roda a uns **9 a 18 fps**, conforme o lugar (**10 a 11** na cidade). Lugares com muitos objetos são os mais pesados.
- **A placa pode parar:** entre **6 e 13 minutos** de jogo, com a memória de vídeo quase cheia, a placa às vezes trava (*device removed*) e o jogo fecha. A causa ainda está em investigação. O jogo salvo continua lá: abra de novo pelo lançador.
- **Branco no começo:** em 1920x1080, a imagem fica branca por 1 a 2 minutos depois de entrar no mundo e depois volta sozinha.
- **Não ligue "Tinted see-through shadows"** no menu F10: o jogo fecha.
- **Tela branca:** deixe a nitidez do FSR (`upscaler_sharpening`) **desligada**. Num teste ela deixou a tela toda branca.
- **Iluminação:** a placa não tem ray tracing, então a luz indireta é uma aproximação. Alguns lugares podem ficar mais escuros ou mais claros que no console.
- **Só foi testado numa RX 580 de 8 GB.** Outras placas Polaris (RX 470, 480, 570, 590) podem funcionar ou não. Placas de 4 GB provavelmente não têm memória suficiente.

## Como relatar um problema

Logo depois do problema, sem abrir o jogo de novo:

1. No lançador, vá em **Relatar problema** e clique em **Juntar os logs**. O zip sai na pasta `logs`, **sem o seu nome de usuário do Windows**.
2. Mande o zip para quem te passou o LMScenova - Larp, ou abra uma [issue](../../issues) aqui.
3. Diga a sua placa de vídeo, a versão do driver, o processador e o que aconteceu (e depois de quanto tempo de jogo).

## As pastas do pacote

| Pasta ou arquivo | O que é |
|---|---|
| `LMScenova-Larp.exe` | O lançador |
| `bin\` | O larp (`Scenova-Larp.exe`), o vkd3d-proton, o DXVK e o que eles usam (FSR, Agility SDK, runtime do Visual C++, shaders substitutos) |
| `cache\` | Shaders já montados. É criada na primeira vez e pode passar de 5 GB |
| `pipelines\` | A lista dos shaders que o jogo realmente usa. O lançador põe no `cache\` para eles serem compilados primeiro |
| `data\` | **Seus jogos salvos** e as opções do jogo. **Não apague** |
| `logs\` | Logs do último jogo e os zips de relato |
| `licencas\` | Licenças dos programas do pacote |
| `codigo\` | As mudanças feitas para a RX 580, o código do lançador e como compilar tudo |
| `options.ini` | Opções do lançador (console, fps, memória) |
| `controls.example.ini` | Modelo para mudar as teclas |
| `BUILD.txt` | De qual código saiu cada arquivo, com os hashes SHA-256 |

## Como funciona por dentro

### O caminho de uma imagem

```
Jogo (Xbox Series)
   │  comandos gráficos do Xbox (D3D12 do console)
   ▼
larp            traduz o executável, o sistema e os shaders do Xbox para o PC
(Scenova-Larp.exe)
   │  D3D12 do PC
   ▼
vkd3d-proton    converte D3D12 em Vulkan (d3d12.dll + d3d12core.dll em bin\)
   │  Vulkan
   ▼
Driver AMD  →  RX 580
```

O `dxgi.dll` do DXVK cuida da janela e da troca de quadros, junto com o vkd3d-proton.

### Por que passar pelo Vulkan

No D3D12 nativo, o driver da AMD não oferece à RX 580 vários recursos que o larp exige: *enhanced barriers*, `SV_Barycentrics`, *mesh shaders* e *shader model* 6.6. No **Vulkan**, o mesmo driver oferece boa parte deles (baricêntricas, sincronização 2, *descriptor buffer*). O vkd3d-proton monta o D3D12 em cima do Vulkan e cobre essa diferença.

O vkd3d-proton 3.2 espera extensões que o driver da RX 580 não tem (`VK_KHR_maintenance5` e `maintenance6`). As mudanças deste pacote fazem o vkd3d-proton funcionar sem elas. Também acrescentam uma segunda tentativa: quando o driver recusa um *pipeline* por causa da forma como certos dados constantes (CBV) são lidos, o vkd3d-proton tenta de novo lendo esses dados como *storage buffer*, que o driver aceita.

### O que o larp precisou mudar

- **Mesh shaders emulados.** O jogo desenha personagens, prédios e boa parte do mundo com *mesh shaders*, que a RX 580 não tem. O larp converte cada *mesh shader* num programa de *compute* que gera os triângulos num buffer, e depois num *vertex shader* que lê esse buffer e desenha. Para pesar menos, ele junta vários desses desenhos em lote, com uma só barreira entre a parte de *compute* e a de desenho. Os desenhos indiretos (cuja quantidade a placa só descobre na hora) também são convertidos.
- **Programas wave32 em wave64.** Os shaders do console rodam em grupos de 32 threads (*wave32*). A RX 580 só tem grupos de 64 (*wave64*). O larp roda esses programas "acolchoados" e faz cada metade de um grupo de 64 se comportar como um grupo de 32.
- **Sem ray tracing.** A placa não tem ray tracing. Os raios do jogo são tratados como se não acertassem nada, os passos que só servem ao ray tracing são pulados e a luz indireta é substituída por uma aproximação (luz ambiente). A exposição foi ajustada para a imagem não ficar escura demais.
- **Limites para a placa.** Tetos para desenhos indiretos muito longos (que podiam travar a placa), espera curta por *pipelines* que ainda não ficaram prontos (o quadro segue sem eles em vez de congelar) e um limite de tempo para o menu esperar a montagem dos shaders.

### O que o lançador faz quando você clica em Jogar

1. Confere se `bin\Scenova-Larp.exe` existe e se o jogo ainda está na pasta escolhida.
2. Na primeira vez, cria o `data\7952987A\settings.ini` com as opções leves.
3. Monta o ambiente do larp para a RX 580: pastas de cache e de dados, fps, FSR, *shader model* 6.6, os limites acima e os logs em `logs\`. Variáveis `LARP_*`, `VKD3D_*` e `DXVK_*` que já existam no seu PC são ignoradas, para não atrapalhar.
4. Abre `bin\Scenova-Larp.exe run "<pasta do jogo>\game_scarlett_master.exe" --execute --console series-s -- -skipToIIS` (ou `series-x`), sem janela de console, com a saída indo para `logs\play.log`.
5. Fica minimizado esperando o jogo fechar. Depois lê o log e mostra o resultado: tudo certo, a placa travou (*device removed*) ou outro erro.

O lançador não muda nada no Windows, não instala nada e não mexe na pasta do jogo.

## Perguntas frequentes

**O antivírus apagou ou bloqueou um arquivo.**
O larp lê e traduz outro executável, e alguns antivírus desconfiam disso. Restaure o arquivo e coloque a pasta do pacote nas exceções do antivírus.

**Funciona na minha RX 570/590/5700?**
Só foi testado na RX 580 de 8 GB. Outras placas Polaris de 8 GB têm boa chance de funcionar. Placas mais novas (RDNA) são melhor atendidas pelo larp oficial ou por outros ports.

**Posso usar a versão de PC do jogo?**
Não. O larp roda a versão de Xbox Series, build 1.0.2.1.

**Onde ficam meus jogos salvos?**
Na pasta `data\` do pacote. Guarde essa pasta antes de apagar ou trocar de versão.

**Uma versão nova apaga meu progresso?**
Não, se você copiar a pasta `data\` para a nova. A pasta `cache\` também pode ser copiada, mas o larp pode refazer parte dela quando o código muda.

## Licenças e código-fonte

| Parte | Licença | Código |
|---|---|---|
| larp, com as mudanças para a RX 580 (`Scenova-Larp.exe`) | GPL-3.0-or-later | [larpcity/larp](https://github.com/larpcity/larp), commit `1c9c236d` + `codigo\larp-rx580.patch` |
| vkd3d-proton 3.2, modificado | LGPL-2.1-or-later | [HansKristian-Work/vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton), tag `v3.2` + `codigo\vkd3d-proton-rx580.patch` |
| DXVK 2.6.2 (`dxgi.dll`) | zlib | [doitsujin/dxvk](https://github.com/doitsujin/dxvk), sem mudanças |
| AMD FidelityFX SDK (pasta `fsr`) | MIT | |
| Microsoft Agility SDK (pasta `D3D12`) e runtime do Visual C++ | Licenças da Microsoft | |
| Lançador `LMScenova-Larp.exe` | GPL-3.0-or-later | `codigo\lancador\` |

Os textos das licenças estão na pasta `licencas` do zip. O arquivo `codigo\FONTE.txt` explica como compilar cada parte de novo.

Este projeto não tem relação com o LarpCity, com a AMD nem com a empresa dona do jogo. Todas as marcas pertencem aos seus donos.
