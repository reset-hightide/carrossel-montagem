# Playbook de Instagram (pt-BR)

Localização (não tradução) das skills `ig-carousel-planner`, `ig-caption-writer`, `ig-hashtag-strategist`,
`ig-humanizer`, `ig-hook-extractor` e `ig-content-planner` de github.com/sergebulaev/instagram-skills (MIT, Sergey Bulaev).
Exemplos recriados para marcas brasileiras. Ficou de fora a parte de publicar via Publora/Apify (serviços pagos de
terceiros): aqui a gente entrega no Canva e quem publica é o cliente.

Use junto com `meta-boas-praticas.md` (revisor ex-Meta) e a skill `copywriting-ptbr` (texto).

## 1. O que o algoritmo premia (2026)

| Sinal | Peso | Como provocar |
|---|---|---|
| **Envio** (manda no direct / reposta no story) | o mais forte | verdade com que a pessoa se identifica, mito desfeito, "manda pra quem…" |
| **Salvamento** | alto | lista, guia, comparação, resumo que serve de consulta |
| **Comentário** (com resposta da marca) | alto | pergunta real, específica, que a pessoa sabe responder |
| **Visita ao perfil → seguir** | alto | último slide que prova valor |
| Curtida | baixo | — |
| "Não tenho interesse", ocultar, denunciar | punição pesada | nada de isca, nada de exagero |

Pergunta-teste antes de aprovar: **alguém mandaria isso para uma pessoa específica, ou salvaria para usar depois?**

- **Primeira hora decide.** Marca responde os primeiros comentários rápido (avisar o cliente na entrega).
- **Isca de engajamento é rebaixada:** "comenta SIM", "marca 3 amigos", "curte se concorda".
- **Carrossel ganha segunda chance:** quem não deslizou pode ver o slide 2 depois. Por isso o slide 2 é a "segunda capa".
- Formato 4:5 (1080×1350). Até 10 slides pela API (20 no app). Não misturar foto e vídeo.

## 2. Formatos de carrossel (escolher pelo objetivo)

| Código | Formato | Objetivo | Quando usar |
|---|---|---|---|
| C1 | **Lista** | salvar | dicas numeradas, 1 por slide |
| C2 | **Antes e depois / transformação** | salvar, seguir | resultado + passos |
| C3 | **Mito x verdade / comparação** | enviar | corrigir crença do nicho (ex.: orgânico x convencional) |
| C4 | **Método da casa** | salvar | jeito próprio e repetível ("como a gente escolhe o que vai na cesta") |

### Espinha universal
| Slide | Papel | Texto na arte |
|---|---|---|
| 1 (capa) | promessa + curiosidade aberta | 1 ideia, até 8 palavras (regra da casa), número se couber |
| 2 | o melhor argumento, logo de cara | a "segunda capa" |
| 3 a N-1 | 1 ponto por slide | curto, se sustenta sozinho, lido em 2 segundos |
| N (último) | resumo que vale salvar + 1 pedido | salvar OU mandar OU seguir — um só |

- O valor cai a cada deslizada: **o melhor ponto vai no 2 ou 3, nunca no último**.
- **Nunca encher linguiça** para chegar a 10. Ideia de 5 pontos = 7 slides.
- Capa é promessa, não título: "O que muda quando você escolhe orgânico" > "Orgânicos".

### C3 — Mito x verdade / comparação (o mais compartilhável)
```
Capa: pergunta ou contraste que o público já se fez
2 a N-1: "O que se diz / O que acontece" ou "Orgânico / Convencional" — 1 diferença por slide
Último: a virada em 1 frase + "manda pra quem ainda acha que é tudo igual"
```

## 3. Ganchos de capa e de legenda

- **Capa:** promessa + lacuna. "3 diferenças que não aparecem no preço" abre a curiosidade.
- **Legenda:** os primeiros ~125 caracteres aparecem antes do "mais". Têm que funcionar sozinhos.
- **Um número específico** vale mais que adjetivo — mas só número REAL, com fonte e data. Sem fonte, sem número.
- "Como a gente faz" vence "como fazer": primeira pessoa da marca carrega prova (a fazenda, o produtor, a colheita).

Fórmulas de legenda (escolher pelo objetivo):
| Fórmula | Objetivo | Exemplo (molde, não copiar) |
|---|---|---|
| Número primeiro | salvar | "Desde 2016, nenhum agrotóxico entrou nesta terra. Olha o que mudou no solo." |
| Verdade contra a corrente | enviar | "Orgânico caro? Depende de onde você compra." |
| Cena do dia a dia | comentar | "Sabe aquela cenoura torta que o mercado não vende? Ela é a mais doce da cesta." |
| Mini-história | comentar, seguir | "Em 2016 a pergunta era simples: de onde vem o que a gente come?" |

## 4. Legenda — checklist

**Gancho:** primeira linha entrega tensão/benefício sozinha; não é título seco.
**Corpo:** 1 ideia; frases curtas com respiro; ≤ 2.200 caracteres; cumpre o que o gancho prometeu.
**Tamanho (regra do usuário, 09/12/2026):** alvo de 600 a 1.100 caracteres; 2.200 é o teto do Instagram, não a meta.
Se passar de 1.200, cortar. A legenda resume o carrossel em 1 linha por dica, sem repetir o texto dos slides.
**Links:** link na legenda NÃO é clicável no Instagram. Nunca listar URLs na legenda (nem encurtadas, nem
"[LINK QUANDO...]"). Os links vão para os stories (figurinha de link), para o link da bio ou para o direct;
a legenda só aponta: "os modelos estão no link da bio e nos stories". Produtos: marcar no post (tag de produto).
**Créditos e fontes:** 1 linha cada, no fim, antes das hashtags. Conferir a contagem com `len()` antes de entregar.
**CTA:** um só, com motivo ("salva pra lembrar na feira", "manda pra quem acha que é tudo igual"). Nunca "o que vocês acham?".
**Hashtags:** ver seção 5. **Emojis:** 0 a 3, com intenção, só se a marca usa.
**Fontes:** no fim da legenda, quando houver dado.

## 5. Hashtags (Brasil)

3 a 5, por **tamanho**, não volume. No fim da legenda ou no 1º comentário. Trocar o conjunto a cada tema.

| Faixa | Posts | Quantas | Exemplos (orgânicos) |
|---|---|---|---|
| Nicho | < 50 mil | 2-3 | #cestaorganica #csabrasil #agriculturaregenerativabr #organicosemsp |
| Média | 50 mil–500 mil | 1-2 | #alimentosorganicos #comidadeverdade #produtororganico |
| Ampla | > 500 mil | 0-1 | #organicos |

Conferir o tamanho real na busca do Instagram antes de fechar. Hashtag da marca conta como nicho.
Nunca: #sigoDeVolta, #curtir, pacotes de 30, tag fora do assunto.

## 6. Humanizador pt-BR (texto da arte e legenda)

Regras aplicadas por **densidade**: 1 marca isolada pode; 3+ no mesmo parágrafo/slide = reescrever o trecho.

- **Travessão (—):** no máximo 1 por slide e ~1 a cada 100 palavras na legenda. O excesso vira vírgula, dois-pontos,
  parênteses ou quebra de linha — **nunca ponto** (cria frase picotada, que é pior).
- **Vocabulário de IA em português:** "vale ressaltar", "é importante destacar", "crucial", "fundamental",
  "potencializar", "jornada", "mergulhar", "desbloquear", "elevar", "no cenário atual", "em um mundo cada vez mais",
  "robusto", "abrangente", "insights", "alavancar", "de forma significativa", "em suma".
- **Ponte de revelação:** "O resultado?", "E sabe o que é melhor?", "Vamos falar sobre…", "A verdade é que…",
  "Spoiler:". Apague a ponte e deixe a frase seguinte.
- **Paralelismo negativo:** "Não é só X, é Y" / "Não é sobre X, é sobre Y". Reescreva afirmando direto.
  (Atenção: "O convencional não." do roteiro do cliente é contraste legítimo, não esse vício.)
- **Regra de três:** no máximo 1 trio natural, com itens concretos. Nada de trio oco ("prático, rápido e eficiente").
- **Picotado dramático:** "Simples. Rápido. Feito." / "Sem X. Sem Y. Só Z." — evitar; no máximo 2 frases soltas por legenda.
- **Sinceridade anunciada:** "sendo bem sincero", "real oficial", "vou ser honesto" — cortar.
- **Fecho morto:** "E aí, o que acham?", "Pensa nisso.", "Fica a reflexão." — trocar por pedido específico.
- **Preserve** a voz da marca e do cliente: expressões, minúsculas, o travessão que trabalha, o emoji que já usam.

## 7. Engenharia reversa de referência

Quando o usuário mandar um post que ama: anotar (1) tipo de gancho da capa, (2) formato C1–C4, (3) papel de cada
slide, (4) CTA, (5) o que faz alguém ENVIAR. Copiar a estrutura, nunca o texto. Registrar em `design/estilo.md`.

## 8. Pilares de conteúdo (para sugerir próximos posts ao cliente)

| Pilar | Fatia | Objetivo |
|---|---|---|
| Educativo | ~40% | salvar |
| História (gente, bastidor, origem) | ~30% | seguir, comentar |
| Conversa (identificação, perguntas, enquete no story) | ~20% | comentar, enviar |
| Venda | ~10% | converter |

## 9. Pré-entrega (somar ao checklist da seção 4 do SKILL.md)
- [ ] Capa promete e abre curiosidade; slide 2 entrega o melhor argumento.
- [ ] Último slide: resumo salvável + 1 pedido só.
- [ ] Legenda: 125 primeiros caracteres funcionam sozinhos; 1 CTA; 3-5 hashtags por tamanho; fontes no fim.
- [ ] Humanizador pt-BR passado em cada slide e na legenda.
- [ ] Nenhuma isca de engajamento. Objetivo principal definido (salvar OU enviar OU comentar OU seguir).
- [ ] Alt text por slide.
- [ ] Recado para o cliente: responder os comentários na primeira hora.
