---
name: "edicao-video-anuncio"
description: "Edita vídeos brutos em anúncios para Meta Ads (Reels/Feed) com várias versões de hook para teste A/B, legendas, cor por números e checagens antes do render."
---

# Edição de vídeo para anúncio (Meta Ads)

Baseado no método "3 inputs, 2 checkpoints, 1 change" (Claude Video Editing Kit, Alex / growwithalex), adaptado para anúncios pagos de venda de ingresso, como os concertos do Coro da Cidade de Santo André.

A régua de qualidade: **um resultado pelo qual você pagaria um editor.** Se não chegar lá, não entregue como final.

## Princípio
O Claude faz exatamente o que lhe dizem. Então: diga como é "bom". Toda lacuna vira chute, e chute vira vídeo genérico.

---

## 1. Os 3 inputs (peça antes de começar)

| Input | Controla | No caso do Coro |
|---|---|---|
| **Referência** | Como o vídeo se move (ritmo, transições, legendas) | Um anúncio/reel de concerto, ópera ou orquestra que o usuário goste |
| **Fonte** | O que o vídeo diz | Vídeos brutos da diretoria + transcrição do que foi falado/cantado + página de venda do ingresso |
| **Assets** | A prova na tela | Logo do Coro, cartaz do concerto, fotos de ensaios/apresentações, fonte da marca |

Se faltar algum, **pergunte antes**. Nada é "fica a seu critério".

### Brand note (5–6 linhas, sempre no primeiro brief)
```
BRAND NOTE
Site/link de venda: [URL do ingresso]
Cores: [hex + qual é o destaque]
Fontes: [título / corpo] e fontes proibidas
Dados que precisam estar corretos: [data, horário, local, preço, meia-entrada, lotação]
Sempre: [logo no end card, nome do maestro, apoio/lei de incentivo se exigido]
Nunca: [ex.: emojis, logo antigo, rostos gerados por IA]
```

---

## 2. As 2 checagens (o usuário vê o vídeo duas vezes antes dele existir)

1. **Beat table** — plano escrito: tempo / beat / o que está na tela / legenda / áudio. Corrigir aqui custa uma frase. Sinalize erros no próprio brief (datas conflitantes, preço desatualizado, take ruim). **Espere o OK.**
2. **Contact sheet** — um still por beat, numa única imagem (com o antes/depois da cor). Corrigir aqui custa um still, não um render. **Espere o OK.**
3. Só então renderize o vídeo completo + **cue sheet** (tempos) + lista das escolhas feitas sem perguntar.

Nunca pule os stills para "economizar prompt" — os erros aparecem no final, que é a etapa cara.

## 3. Uma mudança por vez
Pedidos de ajuste nomeiam o problema, corrigem só ele e travam o resto. Todo pedido de correção termina com **"Não mude mais nada."** Ao receber uma correção, mexa apenas no que foi nomeado.

---

## 4. Regras em 3 camadas (escolha uma de cada)

Prioridade: **notas do usuário > referência > estas regras.** Se uma regra não couber, pule e avise.

### Core (sempre)
1. Uma mensagem. Uma ação no final.
2. Sem som, a pessoa entende o que é nos 2 primeiros segundos.
3. Copie como a referência se move, nunca o que há nela.
4. Cada cena prova a sua frase. Se ela serviria em outro vídeo, é a cena errada.
5. O ponto principal é a maior coisa na tela.
6. Assets reais primeiro. Todo texto entra na edição, nunca embutido em imagem de IA.
7. Termine na frase final ou no CTA. Corte em até meio segundo.

### Conteúdo A — pessoa falando (depoimento de maestro, cantor, público)
- Nunca cobrir o rosto.
- Legenda palavra-a-palavra no ritmo da fala, com a palavra-chave maior e na cor de destaque (o kit original usa só a palavra memorável; em anúncio pago, priorize legibilidade sem som).
- Frase dita duas vezes: fica o take mais limpo, o outro sai inteiro. Cortar respiros dentro das frases.
- Algo muda a cada 2–3 s (corte, zoom leve, B-roll, texto).
- Todo nome específico citado (obra, compositor, local, data) aparece na tela.

### Conteúdo B — performance / motion (coro cantando, sem fala)
- Algo muda a cada 0,5–1,5 s nos trechos de montagem; nos momentos de clímax musical, segure o plano (a música é o produto).
- Um único estilo de movimento, repetido. Cortes **no tempo da música** (beat, entrada de naipe, ataque do coro).
- Números contam para cima (ex.: "60 vozes", "30 anos").
- Mostre o produto real: o coro cantando, o teatro, o público. Nada de descrição abstrata.
- Final em end card: data, local, preço e botão/CTA.

### Formato
- **9:16 (Reels/Stories)** — 1080×1920. Zona segura do Meta: nada importante nos **14% de cima**, nos **35% de baixo** e nos **6% laterais** (interface, nome da página, CTA do anúncio). Empilhe na vertical, texto grande.
- **4:5 (Feed)** — 1080×1350. Margens de ~5%. Mesmo corte, reenquadrado.
- **1:1** só se o usuário pedir.
- Trocar de formato muda só a linha de formato; o resto do brief fica igual.

---

## 5. Específico de anúncio de ingresso (retenção → conversão)

**Estrutura padrão (15–30 s):**
| Tempo | Função | Exemplo Coro |
|---|---|---|
| 0–2 s | **Hook** visual + sonoro: o momento mais forte do coro, não a abertura lenta | O fortíssimo / agudo mais impactante, com texto "Você já ouviu 60 vozes ao vivo?" |
| 2–8 s | **O quê**: nome do concerto, o que vai tocar | Título + obra/compositor na tela |
| 8–20 s | **Prova / desejo**: emoção, público, bastidores, fala curta do maestro | Close de rostos cantando, plateia aplaudindo |
| últimos 3–5 s | **Oferta + CTA**: data, local, preço, urgência real | "Sáb 15/11 · Teatro Municipal · R$ 30 · Garanta seu ingresso" |

- **Áudio:** a voz do coro é o argumento de venda. Use o áudio real da apresentação; nada de trilha por cima do canto. Normalize em ~−14 LUFS, true peak ≤ −1 dB. Cortes de áudio com fade de ~30 ms.
- **Sem som também precisa vender:** texto de hook nos 2 primeiros segundos + legendas.
- **Urgência só se for verdade** (lotes, lugares limitados). Datas, preços e meia-entrada conferidos contra a página de venda.
- **Duração:** entregue uma versão de 15 s e outra de 25–30 s quando o material permitir.
- **Conteúdo misto (fala + música):** a fala carrega o argumento e a música carrega o desejo. Música da performance por baixo da fala em −18 a −20 dB, subindo nos respiros entre frases (ducking). Quando alguém citar a banda convidada, a obra ou a data, corte para o vídeo ou texto correspondente.
- **Direitos:** use só material enviado pela diretoria ou cedido pela banda convidada, de preferência os arquivos originais, não baixados de rede social. Não gere rostos de integrantes com IA. Gravação oficial ou repertório protegido em anúncio pode ser bloqueado ou silenciado pelo Meta; avise quando houver esse risco.

---

## 5b. Variações de hook para teste (padrão de toda entrega)

Todo anúncio sai com **várias versões de hook**, para testar no Meta qual converte mais em venda. Sem pedido em contrário, entregue **3 hooks** do tipo mais diferente possível entre si. O máximo é 5.

**Regra do teste limpo:** só os primeiros 2–3 s mudam. O miolo, o end card, a oferta e o CTA são **o mesmo render travado**, e as versões têm duração parecida (±1 s). Se o miolo mudar, o teste deixa de medir o hook.

**Tipos de hook (escolha os mais contrastantes para o material):**
| Código | Tipo | Exemplo para concerto |
|---|---|---|
| MUS | Impacto musical | Começa no fortíssimo do coro + banda, texto curto por cima |
| PERG | Pergunta / curiosidade | "Já viu um coro sinfônico com uma banda ao vivo?" |
| FALA | Fala humana | A frase mais forte do maestro ou de um integrante, olhando para a câmera |
| OFER | Oferta / urgência real | "Sábado, Teatro Municipal, ingressos a R$ X" logo no primeiro frame |
| SOC | Prova social | Plateia aplaudindo de pé, "A última apresentação esgotou" (só se for verdade) |
| CONT | Contraste / novidade | "Erudito + [banda convidada] no mesmo palco" com split das duas imagens |

**Regras de todo hook:**
- O primeiro frame já precisa funcionar como capa: rosto, ação ou texto forte. Nada de tela preta, fade de entrada ou logo de abertura.
- Algo se move nos primeiros 0,5 s, e o áudio entra sem fade.
- Texto de hook com no máximo 7 palavras, dentro da zona segura.
- O hook precisa ser verdade e cumprir a promessa no miolo. Hook enganoso derruba a conversão e a qualidade do anúncio.

**Processo:**
- A beat table inclui uma **tabela de hooks**: código, tipo, texto na tela, trecho de vídeo/áudio usado, hipótese ("quem não conhece o coro para por causa da banda").
- O contact sheet mostra o **primeiro frame de cada hook lado a lado**, para comparar como capas.
- Renderize o miolo uma vez e concatene cada hook nele.

**Nomes dos arquivos** (o mesmo nome vai no nome do anúncio no Meta, para os relatórios saírem legíveis):
`[projeto]_[HOOK-código]_[formato]_[duração]_v[n].mp4`, por exemplo `coro-natal_H2-PERG_9x16_30s_v1.mp4`.

**Guia rápido para rodar o teste no Meta (entregar junto, em 3–5 linhas):**
- Subir cada hook como anúncio separado no mesmo conjunto (ou usar o Teste A/B do Meta), com o mesmo público, a mesma copy e o mesmo link. Só o vídeo muda.
- Otimizar para o evento de compra, se o pixel registrar a venda do ingresso.
- Métricas por hook: **taxa de hook** (visualizações de 3 s ÷ impressões), **retenção** (ThruPlay ou 15 s ÷ 3 s), **CTR de link** e **custo por compra**. A decisão final é por custo por compra. As outras explicam o porquê.
- Não declarar vencedor cedo. Com poucas compras, usar visualização da página de destino ou início de checkout como sinal intermediário, e deixar claro que é sinal fraco.
- Próxima rodada: o hook vencedor com variações de miolo ou de oferta. Uma variável por rodada.

---

## 6. Cor por números
"Deixa bonito" é ignorado; números são seguidos. Peça (ou meça de um frame de referência) valores RGB 0–255:
```
Pele: [R/G/B]   Roupa escura (beca/preto): [R/G/B]   Fundo/palco: [R/G/B]
Geral: mediana ~[x], highlights até ~[245]
```
Meça o bruto primeiro, grade, e entregue antes/depois **com os números medidos**. Em palco, cuidado com luz âmbar estourando pele e preto da beca virando lama: preserve detalhe nas sombras.

---

## 7. Pipeline técnico (workspace com FFmpeg)
1. **Inventário:** `ffprobe` de cada arquivo (resolução, fps, rotação, duração, áudio). Corrija vídeo deitado/rotacionado.
2. **Transcrição:** se o Hugging Face estiver bloqueado, use `pip install sherpa-onnx` e baixe do GitHub (`github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/`) os arquivos `sherpa-onnx-whisper-small.tar.bz2` e `silero_vad.onnx`. Transcreva com `language="pt"`: o VAD dá os trechos e o Whisper dá o texto. O tempo palavra a palavra é refinado pelo áudio. Corrija nomes próprios (banda, maestro, obras) e mostre o texto na beat table. Última opção: pedir o texto ou SRT ao usuário.
3. **Seleção de takes e cortes:** listar takes por frase, escolher o melhor, cortar respiros. Em performance, achar picos de energia (RMS/onsets) para hook e cortes no tempo.
4. **Cor:** medir com amostras de pixels, aplicar `eq`/`curves`/`colorbalance` até bater os alvos.
5. **Legendas:** gerar `.ass` com estilo (fonte da marca, contorno, palavra destacada) respeitando a zona segura; queimar com `subtitles=`.
6. **Motion/texto:** contadores, títulos e end card renderizados como frames (PIL ou HTML) e compostos com `overlay`; transições com `xfade` (preferir corte seco + 1 estilo de transição repetido).
7. **Áudio:** `afade` nos cortes, `loudnorm` −14 LUFS.
8. **Contact sheet:** um frame por beat → `tile` numa única imagem numerada.
9. **Export:** H.264 High, yuv420p, 30 fps, AAC 48 kHz, `-movflags +faststart`. Nomes no padrão da seção 5b. Exporte cada hook em 9:16 e 4:5.

## 8. IA generativa (Higgsfield), com moderação
Código move texto e imagem, mas não cria filmagem. Use Higgsfield apenas para preencher lacunas (fundo em loop, leve movimento numa foto do teatro), nunca para inventar o coro ou o público. Regras: sem texto/logo nas gerações; cores iguais às da edição; 2 versões de cada clipe; se deformar, regenere ou fique com o still e avise.

## 9. Prompts de follow-up (modelos)
**Aprovar beat table:** "Aprovado, com estas mudanças: 1. [problema] → [como deve ser]. Não mude mais nada. Me mande o contact sheet."
**Aprovar contact sheet:** "Aprovado, com [n] correções. Não mude mais nada. 1. Frame [n]: [problema] → [como deve ser]. Depois renderize o vídeo completo com o cue sheet."
**Style pass (correto mas sem vida):** "Mantenha corte, tempos e cor exatamente iguais. Faça um style pass: referência (só movimento), fundo [x], legendas palavra-a-palavra com destaque em [cor], movimento só onde prova a frase: '[frase]' → [movimento]."
**Correção final:** "[n] correções vendo no celular. Não mude mais nada. 1. [timestamp]: [problema] → [como deve ser]."

## 10. Checklist antes de subir no Meta
- [ ] Sem som, entendo o que é em 2 s.
- [ ] O hook é o momento mais forte, não a introdução.
- [ ] Toda cena prova a frase / o momento musical.
- [ ] Uma ação no final; corte em até 0,5 s.
- [ ] Nada importante fora da zona segura (9:16 e 4:5).
- [ ] Data, horário, local, preço e link conferidos.
- [ ] Sem texto gerado por IA nas imagens; sem rostos inventados.
- [ ] Áudio do coro limpo, sem estouro, ~−14 LUFS.
- [ ] Assisti no celular, como o público vai ver.
- [ ] Hooks: só os primeiros 2–3 s mudam; miolo e end card idênticos; nomes de arquivo com o código do hook.

## Aprendizados do kit original
- Regras da marca no primeiro brief (metade das correções eram coisas que só o dono sabia).
- Assets em resolução máxima desde o início.
- Referência de movimento logo no primeiro prompt (a v1 sem referência fica "correta, mas sem vida").
- Transcrever primeiro e travar o roteiro: o que foi falado nunca é igual ao planejado.