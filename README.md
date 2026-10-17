# Auto Omar OS

Sistema de gestão de ordens de serviço da Auto Omar (Nampula, Moçambique). Feito pela YFX a partir do WR OS.

O que tem: ordens de serviço, ficha de controlo com prazo, orçamentos com PDF e envio por WhatsApp, pagamentos, fotos, peças e estoque (incluindo acessórios), clientes, **histórico por viatura** (matrícula), **avisos de prazo** (entrega amanhã, hoje, atrasada e lembretes), painel do dono com PIN e relatório mensal em PDF. Funciona instalada como app (PWA) e sem internet.

## Ligar à nuvem (Firebase, conta YFX)
1. Em console.firebase.google.com, com a conta YFX, criar o projeto `auto-omar-os`.
2. Authentication > Sign-in method > ativar **Email/Password**. Em Users, criar a conta da oficina (ex.: oficina@autoomar.co.mz).
3. Firestore Database > criar (região europe-west). Em Rules, colar o conteúdo de `firestore.rules`.
4. Definições do projeto > Adicionar app Web > copiar a configuração para `firebase-config.js`.
5. Authentication > Settings > Authorized domains > juntar o domínio onde a app fica (ex.: `<utilizador>.github.io`).

Sem a configuração, a app funciona em modo local (dados só no aparelho) com dados de exemplo.

## Avisos de prazo
A app avisa quando uma viatura tem entrega amanhã ou hoje, quando está atrasada e quando um lembrete chega à hora. Os avisos aparecem no painel e, depois de ativados, como notificação no aparelho enquanto a app estiver aberta ou em segundo plano. Avisos com a app totalmente fechada precisam de Firebase Cloud Messaging com uma função no servidor (plano Blaze).
