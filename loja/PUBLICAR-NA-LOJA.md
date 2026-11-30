# Como acabar com o aviso do Bloqueador automático (Samsung)

## Por que o aviso aparece
O Bloqueador automático da Samsung só deixa instalar apps vindos da **Play Store** ou da **Galaxy Store**.
Qualquer APK instalado por arquivo é bloqueado, não importa o quão seguro. **Nenhuma mudança de código ou assinatura
resolve isso**; só a instalação por uma loja. A boa notícia: para uso pessoal/família você não precisa tornar o app público.

## Caminho recomendado: Play Store com "Teste interno" (sem revisão pública, sem espera)
Custo: taxa única de US$ 25 da conta de desenvolvedor Google. O teste interno aceita até 100 pessoas, o app é
instalado e atualizado **pela Play Store** (some o aviso do Bloqueador e do Play Protect) e não exige os 12 testadores/14 dias
(essa regra vale só para publicação aberta ao público).

1. Crie a conta em play.google.com/console (identidade verificada, taxa de US$ 25).
2. **Criar app** → nome "Dosari", idioma Português (Brasil), app (não jogo), gratuito.
3. **Chave de envio (upload key)**: gere uma NOVA, secreta, fora do repositório:
   `keytool -genkeypair -v -keystore upload.keystore -alias upload -keyalg RSA -keysize 2048 -validity 10000`
   Guarde o arquivo e as senhas em local seguro (gerenciador de senhas + cópia offline).
4. No GitHub: Settings → Secrets → crie `DOSARI_KEYSTORE_B64` (`base64 -w0 upload.keystore`),
   `DOSARI_KEYSTORE_PASSWORD` e `DOSARI_KEY_PASSWORD`. **Atenção:** o alias deve ser `dosari`; use `-alias dosari` no passo 3
   (ou me peça para trocar o alias no build.gradle).
5. Actions → *Gerar APK e AAB do Dosari* → Run workflow → baixe **Dosari-AAB** (`app-release.aab`).
6. Play Console → **Testes → Teste interno → Criar versão** → envie o `.aab`. Aceite o **Play App Signing**
   (o Google guarda a chave definitiva; a sua é só de envio).
7. **Testadores**: crie uma lista com os e-mails Google (o seu e o da sua esposa) e copie o link de adesão.
8. Preencha o que o Console pedir (use `textos-da-loja.md`): política de privacidade, segurança dos dados, classificação,
   público-alvo, anúncios.
9. Abra o link de adesão no celular → **Instalar pela Play Store**.

### Política de privacidade (URL obrigatória)
Crie um repositório **público** só para a página (ex.: `dosari-privacidade`), envie `politica-de-privacidade.html` como `index.html`,
ative Settings → Pages → Deploy from branch → main. A URL será `https://SEU-USUARIO.github.io/dosari-privacidade/`.
Troque `SEU-EMAIL@exemplo.com` no arquivo pelo seu e-mail antes de publicar.

## ATENÇÃO — a primeira instalação pela loja é uma troca de chave
O app da loja é assinado pela chave do Google, diferente da do APK atual. O Android não instala por cima:
1. No app atual: **Ajustes → Backup e restauração → Exportar backup** (guarde o `.json` fora do app).
2. Desinstale o Dosari antigo.
3. Instale pela Play Store e use **Restaurar backup**.
Depois disso, **todas as atualizações chegam sozinhas pela Play Store**, sem desativar o Bloqueador.

## Alternativa: Galaxy Store
Exige cadastro de vendedor na Samsung (Seller Office) e revisão do app. Serve só para aparelhos Samsung; a Play Store cobre mais.

## Verificação de desenvolvedor do Google (2026)
O Google passou a exigir que desenvolvedores registrem seus apps para instalação em aparelhos certificados (começando por
alguns países em 30/09/2026; o comunicado do Google cita o Brasil). Quem publica na Play já é verificado no processo.
Quem continuar distribuindo por APK pode usar a conta gratuita de "distribuição limitada" (até 20 aparelhos), mas
isso **não remove** o Bloqueador automático da Samsung.

## O que já foi endurecido no projeto (2.16.1)
- Sem permissão de INTERNET (app 100% offline; removida inclusive de bibliotecas).
- Backup automático do Android desligado (`allowBackup=false`) e tráfego sem criptografia bloqueado.
- Depuração remota do WebView desligada; conteúdo misto bloqueado.
- Build gera `.aab` além do `.apk`.
- Tela "Privacidade e segurança" em Ajustes › Sobre.
Se, depois de instalado, algo que dependia de internet falhar, é este o ponto a rever (não deve existir: o app é offline).
