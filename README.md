# LP de Growth Marketing da 2P

A landing page estática é publicada pelo GitHub Actions a cada push em `main`. [Abrir no GitHub Pages](https://doispalitosmkt.github.io/lp-growth-2p/).

## Como abrir

1. Abra o PowerShell nesta pasta.
2. Inicie um servidor local:

```powershell
python -m http.server 4173
```

3. Acesse `http://localhost:4173` no navegador.

Abrir o arquivo HTML diretamente não é recomendado porque alguns recursos do navegador e integrações futuras dependem de um servidor local.

## Arquivos principais

1. `index.html`: estrutura, conteúdo, formulário e pontos de integração.
2. `assets/css/landing.css`: layout e ajustes visuais da LP.
3. `assets/js/config.js` configura o WhatsApp, as avaliações do Google, o GTM, o modo de prévia e a integração opcional com o RD Station.
4. `assets/js/main.js`: validação, consentimento, tracking e controles das avaliações.
5. `assets/bit-system`: runtime, fontes, logo e ícones locais do Bit System.

## Imagens e cases

As imagens em `assets/img` são servidas pelo próprio GitHub Pages. As bandeiras, a foto do Aramis no BNI e os selos vêm do site da 2P. A seção de sites mostra o projeto da Expertise Group. As fotos dos cases vêm do portfólio da Miss Milú e da página da AKO Odonto.

No registro da Miss Milú de 26 de agosto de 2026, a Imagem 3 gerou 30 conversas a R$ 3,39 cada. Na Imagem 1 foram 6 conversas a R$ 6,52 cada. Com os custos exibidos em centavos, a diferença relativa entre os dois anúncios é de cerca de 48%. O carrossel gerou 63 conversas a R$ 2,55 cada.

Na reunião de 27 de agosto de 2026, a AKO relatou 61 agendamentos, com 27 comparecimentos, 24 faltas e 10 consultas ainda agendadas. A clínica também relatou possíveis lacunas no registro das 115 mensagens do WhatsApp.

## Formulário publicado

O formulário valida os campos e abre a conversa no WhatsApp com a mensagem preenchida para revisão e envio pelo visitante. A configuração publicada usa `previewMode: false` e `rdStation.form.enabled: false`. A página exibe um link de contato direto para quem acessa sem JavaScript.

## Integração do formulário RD Station

1. Crie no RD Station um formulário com os mesmos campos apresentados no formulário local, incluindo o campo obrigatório de WhatsApp.
2. Cole o código oficial gerado dentro de `#rd-form-mount`, no final da seção de diagnóstico em `index.html`.
3. Mantenha os scripts oficiais com carregamento assíncrono sempre que o snippet permitir.
4. Altere `rdStation.form.enabled` para `true` em `assets/js/config.js`.
5. No callback de sucesso fornecido pelo RD Station, chame:

```javascript
window.LPGrowth.rdFormSuccess();
```

6. Se houver callback de erro, chame:

```javascript
window.LPGrowth.rdFormError();
```

No envio do formulário nativo, a página abre o WhatsApp com a mensagem pronta enquanto o RD Station processa o lead. O evento `form_submit` somente nasce em `rdFormSuccess`. Isso evita registrar conversão quando houve apenas clique ou tentativa de envio.

Não adicione chave de API no navegador. Esta página foi preparada para usar o formulário nativo.

## WhatsApp gerado pelo formulário

O número comercial fica centralizado em `whatsapp.destinationPhone`, dentro de `assets/js/config.js`. O valor atual é `5511963563678`.

Depois que os campos obrigatórios são validados, a página monta um link `wa.me` com nome, email, WhatsApp, empresa, cargo, investimento mensal em mídia e desafio. O link abre em uma nova aba, com a mensagem pronta. O usuário ainda precisa confirmar o envio no WhatsApp.

Quando o formulário nativo do RD Station for adicionado, ajuste `whatsapp.fieldSelectors` em `assets/js/config.js` para os seletores reais gerados pelo RD. O evento `open_whatsapp_diagnostico` registra a abertura do WhatsApp. O callback `rdFormSuccess` confirma o recebimento do formulário pelo RD Station. O agendamento depende da confirmação de data e horário pela equipe comercial.

Se o navegador bloquear a nova aba, a mensagem de status exibirá um link manual com o mesmo conteúdo preenchido.

## Política de privacidade

Os links do formulário, rodapé e aviso de mensuração abrem a política em um modal dentro da própria LP. O modal fecha pelo botão superior, pelo botão final, por clique fora do conteúdo ou pela tecla `Escape`. Ao fechar, o foco retorna ao link que iniciou a abertura.

## Avaliações do Google

A seção reúne as 26 avaliações públicas consultadas em 5 de agosto de 2026. Os textos, atributos, autores e a data da consulta estão disponíveis no HTML.

Nota, quantidade, fonte e data de atualização ficam em `googleReviews`, dentro de `assets/js/config.js`. A atualização é manual. A página não usa API, chave ou carregamento remoto do Google.

## GTM e consentimento

O contêiner padrão é `GTM-KLSL6ZL`. Ele pode ser trocado em `assets/js/config.js`.

O GTM não é solicitado antes do aceite no aviso de mensuração. A escolha fica guardada no navegador pela chave `lp_growth_consent_v1`.

Para testar o aviso novamente, execute no console:

```javascript
localStorage.removeItem("lp_growth_consent_v1");
location.reload();
```

Eventos disponíveis no `dataLayer`:

1. `click_cta_diagnostico`
2. `form_start`
3. `form_submit`
4. `open_whatsapp_diagnostico`

Nenhum evento do `dataLayer` recebe nome, email, WhatsApp, empresa ou outro dado digitado no formulário. Esses dados aparecem somente no formulário do RD Station e na mensagem codificada no link do WhatsApp, conforme a ação solicitada pelo usuário.

## Verificação da publicação

O workflow `.github/workflows/pages.yml` publica os arquivos estáticos da branch `main`. Confira o resultado na aba Actions e abra a página publicada. Verifique os campos do formulário, o link do WhatsApp, o consentimento e o carrossel de avaliações em celular e desktop.
