# NOIRIS / LOOPS — diário da investigação

Registro de um ARG da LoopGarden. Atualizado em 7 de dezembro de 2026. As fichas se referem ao catálogo do Noiris Collective.

![Colagem da investigação e do perfil do Spotify](assets/story.png)

## NOIRIS — envelope E-01

- O perfil do Spotify dizia “Have you been paying attention?”. O binário legível no print, `01101100 01101111 01101111 01110000 01100111 01100001 01110010 01100100 01100101 01101110 00101110`, decodifica para `loopgarden.`. A imagem não mostra o restante.
- Carta de Ashcroft (**CO-001**): o hexadecimal anuncia nove dígitos nas músicas. As faixas **What She Feels Like** (`298`), **Iris’ Secret** (`724`) e **Case Closed** (`892`) dão [298724892.zip](https://loopgarden.io/298724892.zip).
- Os prefixos `00110001`, `00110010` e `00110011` são ASCII para `1`, `2` e `3`.
- **PH-001 — Are You Afraid of the Dark?**: o QR da imagem aparece ao aumentar o contraste e leva ao [dossiê de Iris](https://loopgarden.io/Iris_Lang_515.jpg), catalogado como **DO-002**.
- **SR-001 — Phase III**: a comunidade encontrou `24` no espectrograma e uma instrução para olhar o áudio na fala invertida. [Notas da comunidade](https://github.com/be-ska/loopgarden-noiris/tree/main/298724892)
- **JN-001 — Diário de Arthur**: a entrada de 28 de setembro usa Vigenère com a chave `TERMINATOR`. A entrada aponta para a Lua crescente. As quatro formas do diário correspondem às posições 1, 9, 2 e 9 na [capa de NOIRIS](https://noiris.org/img/noiris-cover.jpg).
- *Silhouettes* esconde a frase “Are You Afraid of the Dark?” no espectrograma. *Red Herring* esconde um peixe. *Reflection* mostra o emblema e a palavra **UMBRA**, por volta de 1:48. [Espectrograma de Reflection](assets/reflection.png)

## Projeto Eclipse — envelope E-02

- `Project_Eclipse.zip` abriu com **`10241929`**, senha publicada pela comunidade e verificada no ZIP original. A comparação dos crescentes sustenta o sufixo `1929`. A derivação completa da senha permanece em aberto.
- **DO-001 — Memorando Umbra**: o arquivo danificado cita Astraea, a Keystone, as gravações de Arthur e o identificador parcial `245444`. A consulta desse número no campo *Accession number* foi rejeitada. [Ficha DO-001](https://noiris.org/archive/drawer/do#DO-001)
- **Carta A**: pede que a carta chegue a Iris e menciona o lugar onde a lanterna ficou acesa. O balcão reconheceu o PDF e informou que ele não era endereçado ao arquivo. O PDF original foi enviado para Iris, sem resposta conhecida ao último acompanhamento.
- O site de Arthur dá os intervalos terça menor, trítono e oitava (3, 6, 12 semitons). A busca pelas notas predominantes nas edições integrais de NOIRIS e LOOPS não confirmou a sequência. No trecho legível da carta encontrou-se Lá₂ → Dó₃ → Sol₂ (3 semitons acima, seguidos de 5 abaixo). A sobreposição dos acordes limita a leitura. [Pauta circular aberta](assets/pauta.png)

## LOOPS — resultados reproduzíveis

| Faixa | Evidência |
|---|---|
| Call to Memory | DTMF de aproximadamente 2:22 a 2:27: `12543510237`, formatado como `+1 (254) 351-0237`. O balcão rejeitou o relato só com os dígitos. |
| ROOMS | Pulsos perto de 640 Hz entre 2:04 e 2:06. `. / -.-. / ---` dá **ECO**, confirmado na ficha **TR-008**. O arquivo não indica desdobramento. |
| Sonsonate | Um cubo vazado aparece no espectrograma por volta de 3:54. O relato descritivo foi rejeitado. A caneca MONAD usa uma onda como logotipo; não foi confirmada uma ligação com o cubo. [Imagem](assets/sonsonate.png) |

As dez faixas integrais foram analisadas a partir da [playlist oficial](https://www.youtube.com/playlist?list=OLAK5uy_li1gK5MwQaIEfPxVXLkxSf9SWoZVK2k9k). O [tópico do Reddit](https://www.reddit.com/r/MYSTERYSOLVERSATWORK/comments/1lgrofd/loopgarden/) apontou o DTMF e o Morse. O [canal de investigação no Discord](https://discord.com/channels/1088441625136599112/1330858120741785662) forneceu as leituras dos telefonemas.

## Registros confirmados no Archive Desk

| Fichas | Material |
|---|---|
| CO-001, JN-001, PH-001, SR-001, DO-001, DO-002 | Carta de Ashcroft, diário, imagem escura, áudio Phase III, memorando e dossiê de Iris |
| [TR-008](https://noiris.org/archive/drawer/tr#TR-008) | ROOMS → ECO |
| [SR-003](https://noiris.org/archive/drawer/sr#SR-003) | Secretária de Call to Memory. Reportar `Distant Memory` / `what can be shown, cannot be said` funcionou. A ficha atribui o número à TR-002, que ainda não foi registrada neste armário. |
| [SR-004](https://noiris.org/archive/drawer/sr#SR-004) | Recalibração GLM. Reportar `Monad` / `GLM recalibration` funcionou. Linha da Monad +1 (775) 312-9022, opção 1. |
| [SR-005](https://noiris.org/archive/drawer/sr#SR-005) | Mensagem de M. Lindeman, de P&D, para A.L. Reportar `Lindeman` / `reduce the amplitude` funcionou. Mesma linha, opção 2, caixa 7419. |

O cartão foi restaurado no Chrome. As palavras de recuperação e o link de acesso não fazem parte deste repositório. O Story é uma colagem estilizada, não uma cópia técnica das evidências.

## Próxima etapa

1. Localizar **DO-003**, o documento que, segundo SR-004, traz impresso o número da Monad.
2. Revisar a transcrição **TR-002** e procurar a partitura **SC-001**. Investigadores no Discord associam SC-001 ao arquivo `sheet_music_scan.png` do Lang Archive; ainda não confirmamos com o original.
3. Investigar o encarte de LOOPS e o sentido do cubo de Sonsonate. As fotografias públicas do vinil que vimos não mostram um encarte legível.
4. Manter em aberto a lanterna, a Keystone e o identificador `245444`. A frase da secretária é de [Wittgenstein, proposição 4.1212](https://www.wittgensteinnachlass.com/en/w-tlp/), mas o catálogo rejeitou sua numeração como código.

[Noiris Collective](https://noiris.org/) · [Archive Desk](https://noiris.org/archive) · [Site de Arthur Lang](https://arthur-lang.com/) · [Catálogo](https://noiris.org/archive/shelf)
