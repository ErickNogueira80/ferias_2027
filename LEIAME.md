# Alemanha 27 (Roteiro de Férias 2027)

App da viagem da família (Mônica, Milena e Erick) para Berlim, Copenhague e Wroclaw, de 25/01 a
14/02/2027. Tem calendário, endereços, checklist de bagagem, voos, tradutor e cronograma.

- **Área:** pessoal
- **Pasta:** `D:\Erick\EFKSolutions\Projetos\ferias_2027`
- **Repositório:** https://github.com/ErickNogueira80/ferias_2027 (público)
- **Onde roda:** GitHub Pages, em https://ericknogueira80.github.io/ferias_2027/ (publica sozinho a cada push na `main`)
- **App Android (casca):** `D:\Erick\EFKSolutions\Projetos\RoteiroFerias2027`. Abre este mesmo site, então não
  precisa gerar APK novo quando o site muda.

## Como instalar no celular (PWA)

1. No Chrome do Android, abra https://ericknogueira80.github.io/ferias_2027/
2. Menu ⋮ → **Instalar app** (ou "Adicionar à tela inicial").
3. O ícone "Alemanha 27" aparece na tela inicial e abre em tela cheia, como app.

No iPhone: Safari → Compartilhar → "Adicionar à Tela de Início". O "compartilhar link para o app"
só funciona no Android.

## O que a família faz sem depender do Erick

- **Checklist:** marcar itens e adicionar novos (aba 🎒 Checklist).
- **Links da Família:** em cada cidade há o card "🔗 Links da Família". Dá pra adicionar um link pelo
  botão ou, no Android, pelo Instagram: **Compartilhar → Alemanha 27**. O app abre com o link
  preenchido; é só escolher cidade, categoria e quem indicou. O × remove o link para todos.
- **Queremos fazer / ver (aba ⭐ Queremos):** todos os Links da Família num lugar só, separados por
  cidade, com filtro e o botão "➕ Adicionar link". Tem a opção de cidade "🌍 Geral" para o que não é de
  uma cidade específica. O ✓ marca "já fizemos" (chave `feito-l<d>`) e joga o item para o fim da lista.
- **Cronograma:** cada dia tem um botão ✓ para marcar o que já foi feito (fica riscado também no
  calendário). "➕ Adicionar atividade" (no topo ou em cada dia) pede dia, horário opcional e
  atividade; ela aparece no dia do cronograma (cria o card se o dia não tinha) e como etiqueta roxa
  "Família" no Calendário. Cada atividade tem seu próprio ✓ e o × para remover.

Tudo isso é salvo na nuvem e aparece para todos em até 10 segundos.

## Tradutor (aba 🗣️ Alemão)

- Dois sentidos: Português → Alemão e Alemão → Português (botão ⇄ inverte e reaproveita a tradução).
  Usa a API gratuita MyMemory com `pt-BR` (sai "trem", não "comboio").
- Tradução em letra grande, com A− / A+ (o tamanho fica guardado no aparelho) e **⛶ Mostrar grande**:
  tela preta com a maior letra que cabe sem quebrar palavra, para mostrar a quem está longe ou a
  pessoas mais idosas. 🔊 lê em alemão ou português conforme o sentido.
- **🎤 Falar:** reconhecimento de voz do Chrome (Web Speech API) no idioma de origem. O texto aparece
  enquanto a pessoa fala, e a tradução sai sozinha quando ela termina. Na primeira vez o Chrome pede
  permissão do microfone. Só funciona no Chrome e no PWA instalado por ele: a WebView do APK não tem
  reconhecimento de voz, então lá o botão some e aparece a dica de usar o 🎤 do teclado.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O app inteiro (HTML, CSS e JS num arquivo só) |
| `manifest.webmanifest` | Nome, ícones, tela cheia e o "compartilhar para o app" (`share_target`) |
| `sw.js` | Service worker: busca a versão nova sempre e usa a cópia guardada quando está sem internet |
| `icons/` | Ícones (bandeira com avião, o mesmo desenho do app Android) |
| `index_watch.html` | Conceito de mostrador de relógio (separado, não faz parte do app) |

## Como alterar

Editar `index.html`, testar localmente (`python -m http.server` na pasta e abrir
http://localhost:8000), fazer commit e push na `main`. Em cerca de 1 minuto o GitHub Pages publica, e
os celulares pegam a versão nova na próxima abertura. Se mudar a lista de arquivos guardados
offline, troque a versão do `CACHE` no `sw.js`.

## Histórico de mudanças de voo

O app mostra só o horário em vigor. O histórico fica aqui e nos e-mails da LATAM (marcador "Ferias" no
Gmail pessoal do Erick).

| Aviso | Voo | Antes | Agora | Situação |
|---|---|---|---|---|
| 16/12/2026, LATAM (compra LA9576993SREV) | 13/02 · LA8701 / Lufthansa 193 BER→FRA | 17:40 → 18:50 | 14:40 → 15:50 | App atualizado em 20/12. Pedido ao consultor da CVC (Dalton) para remarcar mais perto das 17h–18h ou confirmar. Espera em FRA passou de 2h para ~5h (o TAM 8071 das 20:50 não mudou). |

## Decisões

- **2026-11-06 · PWA no lugar de mandar APK a cada mudança.** O site no GitHub Pages é a fonte única.
  O APK passou a carregar o site.
- **Nuvem = Google Apps Script** (`API_URL` no `index.html`; planilha na conta Google do Erick).
  O script **só guarda verdadeiro/falso por chave**: textos enviados viram `false`. Por isso:
  - os itens novos do checklist aparecem com o nome tirado da chave (cortado em 25 caracteres);
  - cada link da família é gravado com os dados **dentro da chave**:
    `link-` + base64url(JSON `{c: cidade, k: categoria, t: título, u: url, p: quem, d: data}`).
    Valor `true` = visível, `false` = removido. Assim não foi preciso mexer no Apps Script.
  - cada atividade do cronograma segue o mesmo esquema: `ativ-` + base64url(JSON
    `{dt: 'AAAA-MM-DD', h: 'HH:MM', t: atividade, p: quem, d: criado em}`);
  - "feito" é uma chave por item: `feito-d-27-01` (dia fixo do cronograma) ou `feito-a<d>` (atividade
    adicionada, `d` = momento em que foi criada).
- **2026-11-06 · Rodapé "Criado por Adora…" retirado** a pedido do Erick.
- **Site público:** o conteúdo (endereços das hospedagens, localizador do voo) fica visível para quem
  tiver o link. O repositório já era público antes desta mudança.
- Os links de Instagram que já estavam no HTML (Comida, Supermercado etc.) continuam fixos; só os novos
  entram pelos "Links da Família".
