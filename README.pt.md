# CPDLC Labels

Ver no indicativo quem está ligado por CPDLC.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/CPDLC-Labels/releases/latest) · [Manual em PDF](manual/CPDLC-Labels-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/CPDLC-Labels/total?label=downloads)

![CPDLC Labels](images/cpdlc-labels.png)

## Instalar e usar, em resumo

1. Descarrega [`CPDLC-Labels-Quick.exe`](https://github.com/pmlgdfp/CPDLC-Labels/releases/latest/download/CPDLC-Labels-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. Liga o plugin. As caixas aparecem sozinhas.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **CPDLC Labels** põe uma caixa à volta do indicativo dos aviões com ligação de dados.

### Para que serve

- Saber a quem podes mandar mensagens CPDLC.
- Notar logo quando um avião se desliga.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/CPDLC-Labels/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`CPDLC-Labels-Quick.exe`](https://github.com/pmlgdfp/CPDLC-Labels/releases/latest/download/CPDLC-Labels-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`CPDLC-Labels-Setup.exe`](https://github.com/pmlgdfp/CPDLC-Labels/releases/latest/download/CPDLC-Labels-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`CPDLC-Labels.zip`](https://github.com/pmlgdfp/CPDLC-Labels/releases/latest/download/CPDLC-Labels.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`CPDLC-Labels.dll`](https://github.com/pmlgdfp/CPDLC-Labels/releases/latest/download/CPDLC-Labels.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **CPDLC-Labels-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **CPDLC Labels** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **CPDLC-Labels-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **CPDLC-Labels-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **CPDLC-Labels.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **CPDLC-Labels.dll**.
3. Clica em **CPDLC Labels** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **CPDLC-Labels-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **CPDLC-Labels-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **CPDLC Labels**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## A janela

### A caixa no indicativo

![A caixa no indicativo](images/cpdlc-labels-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Caixa no indicativo, na etiqueta do radar. |
| **2** | Outro avião com CPDLC. |
| **3** | A mesma caixa na Extended Label. |

### O que quer dizer a caixa

| O que se vê | Significado |
|---|---|
| Cheia | Ligado. |
| Tracejada | Tem CPDLC no plano de voo, mas não está ligado. |
| Tracejada a piscar | Está a desligar-se (15 segundos). |
| Tracejada a vermelho, nas listas | Desligou-se. |

## Passo a passo

### Usar

1. Liga o plugin. As caixas aparecem sozinhas.
2. Manda as mensagens como sempre, na janela CPDLC do TopSky.

> [!NOTE]
> O plugin só mostra o estado. Não pede nem guarda o teu código CPDLC.

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/CPDLC-Labels/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh CPDLC-Labels
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
