# Lorrayne Lash Studio

Site do estúdio de cílios e sobrancelha **Lorrayne Lash** (Rua Nossa Senhora da Glória, 107 – 1º de Maio, BH).
Feito no Lovable (TanStack Start + React + Tailwind v4). Só front-end por enquanto.

## Fluxo do site
1. Tela de entrada: nome + WhatsApp sobre vídeo em loop (salvo só no navegador).
2. Abertura com vídeo e saudação pelo nome.
3. História em 4 capítulos (scrolltelling, vídeo muda ao rolar).
4. Galeria "Trabalhos reais" que desliza de lado ao rolar.
5. Procedimentos & valores (abas Cílios / Sobrancelha & buço / Curso).
6. Regras (6 itens).
7. Mapa + horários + WhatsApp.
8. Agendamento em passos (serviço → dia → horário) com sinal de 30% simulado e tela de confirmação com chave PIX e botão de comprovante no WhatsApp.

## Rodar
```
bun install   # ou npm install
bun run dev
bun run test
```

## Mídias
- `src/assets/*.asset.json` apontam para os arquivos otimizados guardados no Lovable do projeto original
  (só carregam dentro do projeto Lovable `Lorrayne Lash Studio`).
- `media-originais/` tem TODAS as fotos e vídeos enviados (vídeos reduzidos para 720p, sem áudio),
  na ordem em que foram enviados, mais o print do catálogo de preços do WhatsApp.
- Se importar este código em outro Lovable, peça: "coloque os arquivos de media-originais em public/media
  e troque os imports de src/components/site/media.ts pelas fotos/vídeos certos".
  Nomes usados no código: lorrayne-studio (vídeo de entrada = video-14), parede-studio (abertura = video-10),
  parede-lash, parede-turquesa, cliente-deitada, ring-light, cliente-sorriso, olhar-pronto (vídeos);
  modelo-angel, cilios-egipcio, cilios-fox, cilios-marrom, cilios-luxo, cilios-volume-lateral, cilios-natural,
  olhar-volume, olhar-classico, cliente, sobrancelha-design, sobrancelha-henna, sobrancelha-cilios, buco (fotos).

## O que falta
- [ ] Testar no celular: menu móvel e sobra de largura lateral (overflow).
- [ ] WhatsApp real (hoje `(31) 9 0000-0000`) em `src/lib/booking.ts`.
- [ ] Horários reais (hoje ter–sex 9h–19h, sáb 8h–16h) e horários de agenda em `src/lib/booking.ts`.
- [ ] Chave PIX real (hoje `lorraynelash@pix.com`) em `src/components/site/Confirmation.tsx`.
- [ ] Regras reais da imagem "Cancelamentos" (as 6 atuais são provisórias) em `src/components/site/Rules.tsx`.
- [ ] Descrições e duração de cada procedimento.
- [ ] Preço do curso e da manutenção do Brasileiro Marrom.
- [ ] Back-end: banco de dados para clientes/agendamentos, bloqueio de horários ocupados e PIX real.
