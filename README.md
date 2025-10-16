# Votação Fim de Ano

Projeto de votação para escolher a casa de fim de ano do grupo. Permite que usuários façam login com um nome, votem em propriedades e, opcionalmente, ganhem um voto extra ao vencer o computador em um jogo de Pedra, Papel e Tesoura.

## Funcionalidades

- Listagem de casas divididas por região (BH e Arraial do Cabo)
- Login simples por nome (sem senha)
- Votação por usuário com limite de votos (1 voto + possibilidade de ganhar 1 voto extra)
- Jogo Pedra, Papel e Tesoura para disputar voto extra
- Sincronização em tempo real dos votos usando Firebase Realtime Database
- Painel admin (acesso via nome `admin123` + senha) para limpar os dados

## Tecnologias

- HTML, CSS e JavaScript puro
- Firebase Realtime Database (sincronização em tempo real)
- Hospedagem sugerida: GitHub Pages

## Estrutura do repositório

```
FimDeAno/
├─ index.html
├─ script.js
├─ styles.css
├─ README.md
├─ images/
└─ atualizar-site.bat
```

## Configuração (Firebase)

1. Foi criado um projeto no Firebase: https://console.firebase.google.com/
2. Ativei o Realtime Database (modo teste durante desenvolvimento)
3. Adicionei um app web e copie as configurações (apiKey, authDomain, databaseURL, etc.)
4. Substitui as configurações no `index.html` na seção de Inicialização do Firebase

## Execução local

1. Abra `index.html` em um navegador moderno (Chrome/Firefox)
2. Faça login com um nome
3. Vote e veja os resultados atualizados em tempo real (se o Firebase estiver configurado)

Observação: Para testes locais sem Firebase, o projeto originalmente usava `localStorage`, mas a versão atual sincroniza com Firebase.

## Publicação no GitHub Pages

1. Envie o repositório para GitHub (branch `master` ou `main`)
2. Vá em Settings → Pages e selecione `master` branch e `/ (root)` como source
3. Aguarde alguns minutos até o site estar disponível em `https://<seu-usuario>.github.io/votacao-fim-de-ano/`

## Segurança e privacidade

- Durante desenvolvimento, o Realtime Database pode ficar em modo teste. Antes de tornar o site público, ajuste as regras de segurança no console do Firebase.
- Não exponha segredos (ex.: chaves privadas). As chaves do Firebase listadas no `index.html` são seguras para apps cliente, mas não devem ser usadas como autenticação sensível.

## Notas sobre comportamento de "troll" (customizações)

- O projeto contém uma personalização que faz com que usuários específicos recebam mensagens especiais ao perder o jogo (para fins de brincadeira). 

## Contribuições

Pull requests são bem-vindos. Para mudanças grandes, abra uma issue primeiro para discutir o planejamento.

---

Se quiser, eu posso também: adicionar um `LICENSE`, criar uma branch `gh-pages` configurada automaticamente com o conteúdo do site, ou criar um `package.json` simples se quiser adicionar ferramentas de build.
