# AnyDesk Code Sender — suporte remoto com consentimento

> **Uso responsável:** esta é uma ferramenta de **suporte técnico com o consentimento do cliente**. O cliente executa o script sabendo o que ele faz — baixar/iniciar o AnyDesk e enviar o código de acesso ao técnico — e pode encerrar a sessão a qualquer momento, fechando o AnyDesk. Nunca use esta ferramenta para acessar o computador de outra pessoa sem a autorização expressa dela.

💻 Hacker Chat Host - AnyDesk ID via P2P

Este projeto é uma interface web estilizada no estilo hacker (verde-neon em fundo preto) que utiliza PeerJS para criar uma comunicação direta peer-to-peer (P2P) entre dois navegadores. O objetivo principal é permitir que, ao executar um script .bat gerado, o cliente envie automaticamente o código do AnyDesk para o host.

## 🚀 Funcionalidades

- Interface terminal hacker (monoespaçada, verde-neon).
- Gera e permite o download de um arquivo .bat a partir de um template .cdfb.
- Substitui automaticamente o placeholder `seuidaqui` pelo ID do host gerado pelo PeerJS.
- Envia o conteúdo via conexão P2P diretamente para o navegador do host.
- Caixa de mensagens para comunicação bidirecional em tempo real.
- `cliente.html`: página do cliente que recebe o código de sessão do técnico e o ID do AnyDesk (por parâmetros na URL ou preenchimento manual) e envia o ID ao técnico via PeerJS, somente após o cliente clicar em enviar.

## 🧪 Tecnologias Usadas

HTML5, CSS3 e JavaScript puro, PeerJS (WebRTC) e script Batch/PowerShell para Windows.

## 🔒 Segurança e privacidade

- O código do AnyDesk é enviado diretamente ao navegador do técnico pela conexão P2P, sem servidor próprio de armazenamento.
- O cliente só envia o código ao executar o script / clicar em enviar, com conhecimento do que está fazendo.
- A sessão de suporte pode ser encerrada pelo cliente a qualquer momento.
