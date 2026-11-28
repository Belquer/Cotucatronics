# ppc/009 — classificador de toques e microSD na placa própria

> **Estado: PLANO, nada medido.** Escrito a 2026-11-28, a partir de uma conversa
> do dB sobre o Data Knot (Rodrigo Constanzo, Max/FluCoMa) e a pergunta
> *"é possível encaixar esse código num STM32 (Cotucatronics)?"*.
>
> **Duas decisões do dB, do mesmo dia, que este documento regista:**
>
> 1. **A direcção em vigor é a placa própria com STM32**, não Seed3 com
>    carrier. Isto **reabre o [ppc/008 §0](008-versao-nova-cerebro-e-silencio.md)**,
>    que dizia o contrário a 2026-09-29. O 008 continua a valer como pesquisa
>    (memória, erratas, ruído); só a decisão do §0 mudou.
> 2. **O microSD entra no planeamento** da placa nova.
>
> **Peça escolhida pelo dB a 2026-11-28: STM32H7R3** (o candidato do 008 §1).
> As três decisões estão no §7.

---

## §0 — O que se quer

Um classificador de ataques, no espírito do Data Knot mas **sem Max**: cada
toque de um instrumento (o primeiro caso é o **pandeiro**: grave, tapa, ponta
dos dedos, base da mão, platinela) é reconhecido e dispara um **conjunto
diferente** de coisas. No Cotucatronics, "coisas" são duas:

- **o que já existe:** cada classe escolhe faixas diferentes de randomização
  dos efeitos disparados por transiente. Não precisa de sampler nem de cartão.
- **o que é novo:** tocar um corpus de samples escolhido por descritores
  (corpus-matching). **Isto é o que pede o microSD.**

## §1 — A cadeia, e onde cada parte vive

```
treino (computador, Python)          performance (placa, C++)
---------------------------          ------------------------
gravações por classe                 detector de transiente (já existe)
  -> fatiar por ataque                 -> copia 256 amostras, levanta flag
  -> descritores (NÚCLEO)              -> descritores (O MESMO NÚCLEO)
  -> treina kNN ou MLP pequeno         -> classe
  -> exporta pesos + normalização      -> escolhe o conjunto de disparo
```

**A regra que não pode falhar: um núcleo de descritores só.** O mesmo código
C++ (onset, janela de 256, loudness, centroid, flatness, MFCC) é compilado para
o computador, chamado pelo Python no treino, e compilado para a placa. Treinar
com o MFCC de uma biblioteca e inferir com outro dá números que não batem, e o
classificador erra com tudo "certo" dos dois lados.

**Fora do callback de áudio.** No ataque, o callback só copia 256 amostras
para um buffer fixo e levanta uma flag; o laço principal calcula. Sem alocação,
sem FFT dentro do prazo do bloco.

**Latência:** a janela de 256 amostras são **5,3 ms a 48 kHz** entre o ataque e
a classe (256 / 48 000). É o preço de ter espectro; o Data Knot paga o mesmo.

## §2 — Cabe? O que é medido e o que é palpite

| | valor | procedência |
|---|---|---|
| CPU do firmware actual | 59,5 % média / 65,8 % pico, com shimmer | medido, citado no 008 §1 a partir do STATUS |
| RAM grande em uso | 2 035 216 de 67 108 864 bytes | medido, 008 §1 |
| app | 283 KB | battle_scars |
| leitor de cartão no firmware | **não há** | grep em src/ a 2026-11-28: nenhuma ocorrência de SDMMC ou FatFS |
| custo do classificador por ataque | **< 0,1 ms** | 🔴 **PALPITE**, não medido: uma FFT de 256, ~40 bandas mel, 13 coeficientes, MLP pequeno |
| código + tabelas do classificador | **~20–30 KB**, pesos < 2 KB | 🔴 **PALPITE** |

Os dois palpites são baratos de transformar em medida: ver §6, passo 1.

⚠️ O 008 §1 já mostrou que uma peça a 280 MHz (H7A3/H7B3/H7B0) fica no limite
ou rebenta com a carga actual pela conta de relógio. O classificador é pequeno,
mas **não é ele que decide a peça**; é a carga que já existe.

## §3 — microSD: hardware

**Interface: SDMMC de 4 bits, não SPI.** Seis sinais (CLK, CMD, D0–D3) mais a
detecção de cartão. A página de produto da ST para o STM32H7R3Z8 lista
*"2x SD/SDIO/MMC interfaces"*, 600 MHz e 620 KB de SRAM
([st.com](https://www.st.com/en/microcontrollers-microprocessors/stm32h7r3z8.html)).

> ⚠️ **Procedência:** li isto num trecho da página devolvido por uma busca a
> 2026-11-28, **não na ficha aberta**. Pela regra do 008 §7, confirmar na ficha
> antes de tratar como facto.

**Só 3,3 V.** Sem a troca para 1,8 V dos modos UHS: menos uma alimentação
comutada e menos um transitório. O modo High Speed (50 MHz) tem tecto de
25 MB/s pela norma; uma voz estéreo a 48 kHz / 16 bits consome **192 kB/s**
(48 000 × 2 × 2). Sobra duas ordens de grandeza.

**No esquema** (valores típicos, a confirmar contra a nota de aplicação da ST
para SDMMC antes de irem para a folha):

- resistor série no CLK, junto ao MCU (22–33 Ω);
- pull-ups em CMD e D0–D3;
- protecção ESD nas linhas: **o cartão é tocado pelo utilizador**;
- desacoplamento no soquete;
- soquete push-push com chave de detecção.

**Peças: nenhuma escolhida.** Soquete e ESD passam pelo `/bom` (ficha lida,
aplicação conferida) antes de entrarem na BOM. Não cito MPN de memória.

### 🔴 Ruído: o cartão é da mesma família do refresh da PSRAM

O 008 §1 marca a corrente de refresh da PSRAM como *"um transitório periódico
ao lado do analógico"*. Uma rajada de leitura de cartão é a mesma espécie de
coisa, e maior. Duas consequências de desenho:

1. **Trilho filtrado próprio** para o soquete (ferrite + capacitor), e o
   soquete **longe do pré-amp**.
2. **Arquitectura que cala o cartão** enquanto se toca: ver §4.

### Mecânica primeiro (ppc/007)

A fenda do cartão é uma abertura da caixa. **Decide-se a posição da fenda
antes do layout**, com o cartão acessível de caixa fechada, e a placa obedece.

### 🔴 O que NÃO verifiquei

- **Conflito de pinos** no H7R3 entre SDMMC, XSPI (memória externa) e SAI
  (codec). Não abri o mapa de funções alternativas. Sai do CubeMX em minutos e
  decide qual das duas SDMMC se usa. **Antes de desenhar cobre.**
- **Contenção de barramento.** O 008 §1 cita uma queda de 178 para 54 MB/s na
  HyperRAM quando um DMA disputou o AXI, e lembra que o DMA do SAI corre
  sempre. O SDMMC é mais um mestre. Mede-se no primeiro protótipo.

## §4 — microSD: firmware

**Carregar para a RAM na troca de preset; não fazer streaming enquanto se
toca.** O cartão fica parado durante a performance. Isto resolve de uma vez o
ruído (§3) e a contenção com o SAI.

**O custo é o tamanho do corpus, e quem manda é a RAM:**

| RAM disponível | mono, 16 bits, 48 kHz |
|---|---|
| 620 KB internos (H7R3) | ~6 s: não serve para corpus |
| 8 MB externos | ~87 s |
| 32 MB externos | ~5,8 min |

(96 000 bytes por segundo.) Ou seja: **o corpus-matching obriga a memória
externa**, e junta-se à discussão do 008 §1 sobre qual (x16 XSPI ou HyperRAM,
não a APS6404L). Streaming só se justifica para corpus maior do que a RAM, e
aí precisa de ser medido contra o ruído.

**Sistema de ficheiros:** FatFs, FAT32. Leitura **só no laço principal**.

**Estrutura do cartão** (proposta; o script de treino gera-a directamente):

```
/corpus/<nome>/        os WAV + um índice binário com os descritores
/classes/              um ficheiro por instrumento (normalização + pesos)
/presets/
```

De borla, com o cartão lá: actualização de firmware, cópia de presets e
despejo da caixa-preta.

## §5 — O que isto NÃO muda

- O classificador a disparar **efeitos** não precisa de cartão nem de memória
  nova. Pode existir antes da placa.
- A decisão de peça continua a ser a do 008 §1: memória e CPU da carga actual.

## §6 — Ordem proposta

1. **Medir o classificador no hardware actual**, com pesos compilados num
   header e sem cartão. Um voo, uma variável: tempo por ataque no laço
   principal e efeito no pico do callback. Transforma os dois palpites do §2 em
   números.
2. **Protótipo de treino em Python** com as gravações de pandeiro (pedidas a
   2026-11-27; ainda não chegaram). Saída: matriz de confusão. Diz se as cinco
   classes se separam com aquela captação **antes** de se escrever firmware.
3. **Mapa de pinos no CubeMX** para a peça escolhida: SDMMC + XSPI + SAI.
4. **Bancada de cartão.** 🔴 Na rev B **não dá**: o
   [PINOS.md](../operacao/PINOS.md) dá o D5 (PD2) ao RST do OLED e o D6 (PC12)
   ao DC, e esses são o CMD e o CLK da SDMMC1 na Daisy; D1–D4 estão com o
   encoder. Uma **Daisy avulsa** com um breakout de microSD valida o FatFs e o
   formato dos ficheiros sem tocar na bancada.
   > ⚠️ D5 e D6 conferi no PINOS.md. Que D1–D4 sejam as linhas de dados da
   > SDMMC1 é da pinagem da Daisy **de memória**: conferir na ficha da Seed.
5. **Só depois:** soquete e ESD pelo `/bom`, fenda na caixa, cobre.

## §7 — Decisões do dB (2026-11-28)

As três estavam em aberto na primeira versão deste documento; o dB fechou-as
no mesmo dia.

| decisão | escolha | o que isso obriga |
|---|---|---|
| **Qual STM32** | **STM32H7R3** | memória externa (só 620 KB internos); mapa de pinos SDMMC + XSPI + SAI no CubeMX (§3) |
| **Corpus** | **carregado na RAM** na troca de preset, sem streaming | o tamanho do corpus é o da memória externa (§4); o cartão fica parado enquanto se toca |
| **Fenda do cartão** | **traseira, junto aos jacks** | o soquete vai para a borda traseira da placa; entra na montagem 3D como abertura da caixa (ppc/007) |

⚠️ **Continua por verificar** tudo o que o §3 marca: a peça está escolhida, o
mapa de pinos e a ficha da ST ainda não foram abertos. E a fenda na traseira
põe o soquete ao pé dos jacks: **conferir a distância ao pré-amp e às entradas
de alta impedância** antes de fixar a posição (§3, ruído).
