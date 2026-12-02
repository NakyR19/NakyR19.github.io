# NakyR Solutions — site público

Site estático de suporte e privacidade, com política em português e inglês, hospedado no GitHub Pages. HTML e CSS, sem dependências, JavaScript, backend, analytics ou formulários.

Responsável: **NakyR Solutions**. Contato público: **nakyr.solutions@gmail.com**.

## Páginas e URLs

| Uso | URL após a publicação |
| --- | --- |
| Site do desenvolvedor no Google Play | https://nakyr19.github.io/ |
| Política de privacidade do Folga à Vista | https://nakyr19.github.io/apps/calendario-escalas/privacidade/ |
| Suporte do Folga à Vista | https://nakyr19.github.io/apps/calendario-escalas/suporte/ |

O Folga à Vista está em desenvolvimento e usa anúncios de teste. As páginas descrevem essa versão; não anunciam disponibilidade na loja. A inclusão dos links dentro do app Flutter será feita separadamente antes do lançamento.

## Conferir localmente

Na raiz do repositório, execute:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Abra http://127.0.0.1:8000/ no navegador. Acesse também as duas páginas do app. Encerre com `Ctrl+C`. Não abra apenas o HTML pelo protocolo `file://`: os caminhos partem da raiz do site.

Antes de publicar, confira:

- Links, contato por e-mail e carregamento do CSS nas três páginas.
- Layout em tela estreita, zoom de 200%, foco visível e acesso pelo teclado, incluindo “Pular para o conteúdo”.
- Ausência de rascunhos, identificadores fictícios e segredos nos arquivos enviados.
- Correspondência da política e do suporte com o código e os SDKs da versão descrita.

## Publicar no GitHub Pages

O repositório deve continuar público e se chamar `NakyR19.github.io`. Não é necessário domínio próprio, pacote de hospedagem ou workflow personalizado.

1. Envie os arquivos para a branch `main`. Para a primeira publicação via Git local:

   ```sh
   git add .gitignore .nojekyll README.md index.html assets/style.css apps/calendario-escalas/privacidade/index.html apps/calendario-escalas/suporte/index.html
   git diff --cached --check
   git diff --cached --stat
   git commit -m "Adiciona site público da NakyR Solutions"
   git push -u origin main
   ```

   Se os arquivos já estiverem no GitHub, pule os comandos. Se houver falha de autenticação, configure o acesso ao GitHub no seu ambiente; não coloque tokens no repositório nem em mensagens de suporte.

2. Abra [Settings → Pages](https://github.com/NakyR19/NakyR19.github.io/settings/pages).
3. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
4. Em **Branch**, selecione **main**, pasta **/(root)**, e clique em **Save**.
5. Acompanhe a execução **pages build and deployment** na aba [Actions](https://github.com/NakyR19/NakyR19.github.io/actions). A primeira publicação pode levar alguns minutos.
6. Retorne a Pages, confira **Enforce HTTPS** e abra https://nakyr19.github.io/.
7. Abra as três URLs acima em janela anônima, sem login. Confira também os links e o contato em celular. Se houver erro 404, aguarde a execução terminar e confirme `main` e `/(root)` nas configurações.
8. No Play Console, use a raiz do site como **site do desenvolvedor**, a URL específica de privacidade no campo **Política de privacidade** e `nakyr.solutions@gmail.com` como e-mail de suporte. A página de suporte fica disponível para ajuda aos usuários.

A seleção de Pages e o preenchimento do Play Console exigem acesso às respectivas contas. Não considere o site publicado apenas porque o envio de arquivos terminou: confirme as páginas por HTTPS.

Referências: [fonte de publicação do GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) e [HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https).

### Se o envio pelo terminal estiver bloqueado

Uma conexão que permite ler o repositório pode não ter permissão de escrita. O erro `Resource not accessible by integration` exige revisar as permissões da integração no GitHub. Não compartilhe tokens pelo chat.

Você também pode publicar os arquivos pela interface do GitHub:

1. Extraia o pacote ZIP do site, se estiver usando o pacote fornecido na entrega. Não envie o ZIP como um único arquivo: o GitHub Pages precisa dos arquivos extraídos.
2. Abra [o repositório](https://github.com/NakyR19/NakyR19.github.io). Se estiver vazio, clique em **uploading an existing file**; se já houver arquivos, use **Add file → Upload files**.
3. Envie `index.html`, `README.md`, `.gitignore`, `.nojekyll` e as pastas `assets` e `apps`, preservando a estrutura. Mostre arquivos ocultos no gerenciador de arquivos para selecionar os nomes que começam com ponto. O `index.html` deve ficar diretamente na raiz, sem uma pasta extra envolvendo o site. Não envie `.git/` ou `.codegraph/`.
4. Confirme o envio com **Commit changes** na branch `main`.
5. Siga os passos 2 a 8 da seção de publicação: configurar Pages, acompanhar Actions, conferir HTTPS e cadastrar as URLs no Play Console.

## Atualizar o conteúdo

Edite o HTML da página correspondente; o estilo compartilhado está em `assets/style.css`. Atualize a data de revisão quando houver mudança no conteúdo. Após conferir, crie um commit e envie para `main`: com Pages configurado, novas publicações são automáticas.

A política foi adaptada dos rascunhos do projeto Flutter e conferida com as integrações atuais em 18/11/2026. Inclui armazenamento local, compartilhamento, Google Mobile Ads/UMP, compra única pelo Google Play e contato de suporte. Não presume ausência de tratamento de dados por usar anúncios de teste.

Antes do lançamento ou de uma mudança em recursos/SDKs:

- Confira os dados acessados, coletados, compartilhados e retidos pelo app e por cada SDK efetivamente distribuído.
- Revise consentimento, compras, backup, exclusão, suporte e a declaração de Segurança dos dados do Google Play.
- Atualize as páginas e os links no app e no Play Console. A política atual descreve desenvolvimento; não deve ser reutilizada sem revisão para anúncios reais.

Fontes: [dados do usuário no Google Play](https://support.google.com/googleplay/android-developer/answer/10144311?hl=pt-BR), [dados do Google Mobile Ads](https://developers.google.com/admob/android/privacy/play-data-disclosure), [consentimento UMP para Flutter](https://developers.google.com/admob/flutter/privacy) e [Política de Privacidade do Google](https://policies.google.com/privacy?hl=pt-BR). A documentação de coleta pode descrever uma versão mais recente do SDK; compare com a versão resolvida no build do app.

## Adicionar app-ads.txt quando houver AdMob real

Este repositório não publica um `app-ads.txt` vazio ou de exemplo. Os identificadores de teste do Google não são um publisher ID da NakyR Solutions.

1. Obtenha no AdMob o snippet personalizado da sua conta, com o publisher ID real.
2. Crie `app-ads.txt` na raiz do repositório e copie exatamente o snippet fornecido pelo AdMob, sem inventar identificadores.
3. Envie a alteração para `main` e confirme que https://nakyr19.github.io/app-ads.txt retorna o texto, sem login.
4. Informe https://nakyr19.github.io/ como site do desenvolvedor na ficha do app no Google Play.
5. Solicite a verificação no AdMob e acompanhe o resultado do rastreamento. A disponibilidade do arquivo não confirma sozinha a verificação da conta.

Siga as [instruções oficiais do AdMob](https://support.google.com/admob/answer/9363762?hl=pt-BR). Revise também a política e a Segurança dos dados antes de distribuir anúncios reais.

## Próximos aplicativos

Quando os recursos e as práticas de dados estiverem definidos, acrescente páginas próprias de suporte e privacidade em `apps/comparador-precos/` e `apps/planejador-ceia/`. Só então inclua links na página inicial. Não publique políticas genéricas ou páginas incompletas antecipadamente.

## Atualização 1.3.0 — 02/12/2026

Política completa em português e inglês, com links entre idiomas. A URL em inglês é https://nakyr19.github.io/apps/calendario-escalas/privacy/. As páginas distinguem a versão 1.2.2 dos novos recursos da 1.3.0 enquanto a atualização está em teste. Backup por arquivo, lembretes, widgets e registro local de tentativas de avaliação estão documentados. Compras seguem desativadas e anúncios são de teste.
