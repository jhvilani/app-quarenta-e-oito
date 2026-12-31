# App Quarenta&Oito

**Sistema interno da agência Quarenta&Oito**: da prospecção de clientes no Google ao acompanhamento das campanhas, tudo em um só lugar.

> Esta é a vitrine do projeto. O código é privado. Nos prints, nomes, endereços e telefones de empresas foram trocados por dados fictícios.

![Análise de perfil no Google](screenshots/analise-perfil.png)

## O problema

Uma agência de marketing perde tempo repetindo o mesmo trabalho manual para cada empresa: procurar quem precisa de ajuda, analisar o perfil no Google, comparar com os concorrentes, montar um relatório e acompanhar o contato até virar cliente.

## A solução

O App junta esse fluxo inteiro e automatiza as partes repetitivas:

- **Captação no Google:** busca empresas por nicho e região e ordena cada uma por nota de oportunidade
- **Análise de perfil:** lê os dados públicos do Perfil da Empresa no Google, confere um checklist e dá uma nota de 0 a 100
- **Posição e concorrentes:** mostra em que lugar a empresa aparece na busca e quem está na frente dela
- **Sugestões automáticas:** lista o que está fraco no perfil, por ordem de prioridade
- **Relatório para o cliente:** uma página A4 em PDF, pronta para enviar
- **CRM:** funil de leads, follow-ups e indicadores, com a análise virando lead automaticamente
- **Serviços:** Social Media, com calendário de datas comemorativas por segmento, Google Meu Negócio e acompanhamento das campanhas da Meta, com semáforo de desempenho

## Telas

| Captação no Google | Posição e concorrentes |
|---|---|
| ![Captação GMN](screenshots/captacao-gmn.png) | ![Posição e concorrentes](screenshots/posicao-concorrentes.png) |

| Nota e prioridades | Calendário de datas |
|---|---|
| ![Nota e prioridades](screenshots/nota-e-prioridades.png) | ![Calendário de datas](screenshots/calendario-de-datas.png) |

### Relatório para o cliente

<img src="screenshots/relatorio-cliente.png" alt="Relatório para o cliente" width="520">

## Arquitetura, em visão geral

- Aplicação web em nuvem, com login e permissões por usuário e por menu
- Banco de dados e autenticação no Supabase, publicação na Vercel e versionamento no GitLab
- Integrações por API: dados públicos do Google e API oficial da Meta
- Segurança como princípio: dados de cada cliente separados e acessos por parceiro, sem guardar senhas de clientes

## Autor

**Jorge Henrique Vilani**: automação com IA, n8n, Make, Python e APIs

[LinkedIn](https://www.linkedin.com/in/jorgehvilani) · designerjovi@gmail.com
