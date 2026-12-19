# AutoCare — PWA (Android)

Pacote pronto para publicar e instalar o **AutoCare** no Android como um aplicativo (PWA).

## Arquivos incluídos
- `index.html` — Aplicativo completo
- `manifest.json` — Metadados de instalação (nome, cores, ícones)
- `sw.js` — Service Worker para funcionar offline e atualizar versões
- `icon-192.png` / `icon-512.png` — Ícones do app

## Como publicar grátis (em 2 minutos)
1. Crie um repositório no **GitHub** e envie todos os arquivos desta pasta.
2. Vá em **Settings → Pages → Branch: main → Save**.
3. Em poucos segundos, o GitHub gera um link `https://seu-usuario.github.io/nome-do-repo/`.

## Como instalar no Android
1. Abra o link gerado no **Google Chrome** do celular.
2. Toque no menu (⋮) → **Instalar app** ou **Adicionar à tela inicial**.
3. O AutoCare aparecerá na sua tela de apps em tela cheia, com ícone próprio.

## Como fazer melhorias e atualizar no celular
1. Edite o `index.html` (sozinho ou me pedindo as mudanças aqui).
2. **Importante:** troque o número do cache em `sw.js`, por exemplo de `autocare-v1` para `autocare-v2`.
3. Suba os arquivos atualizados para o GitHub.
4. Na próxima vez que você abrir o app no celular (com internet), ele baixa a versão nova automaticamente e mantém seus dados salvos no navegador.

> Dica: antes de grandes mudanças, clique em **Backup JSON** na aba **Histórico** para guardar uma cópia de segurança dos seus dados.
