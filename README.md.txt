## Azure Speech Studio e Language Studio — Análise de Sentimentos
Bootcamp Microsoft AI for Tech — Azure AI Language & Speech
DESCRIÇÃO

Este projeto demonstra como utilizar o Azure Speech Studio e o Azure Language Studio para criar uma solução completa de análise de sentimentos a partir de gravações de áudio, passando por transcrição e processamento de linguagem natural (NLP).

A proposta consiste em aplicar os conceitos apresentados no laboratório, documentar o processo e estruturar um repositório que registre a prática realizada, servindo como material de apoio para estudos e implementações futuras.

A solução utiliza dois serviços principais

Azure Speech Studio, responsável por converter áudio em texto (Speech-to-Text).

Azure Language Studio, responsável por analisar o sentimento do texto transcrito e extrair informações relevantes.

Com essa integração, é possível identificar automaticamente padrões emocionais, classificar sentimentos e extrair insights de gravações, como chamadas de atendimento, relatos ou entrevistas.

## OBJETIVOS DO PROJETO

Aplicar conceitos de IA generativa e NLP dentro do ecossistema Azure.

Praticar o uso das ferramentas Speech Studio e Language Studio.

Analisar sentimentos e opiniões com base em texto real (transcrito).

Criar documentação técnica clara e organizada utilizando GitHub.

Registrar aprendizado em formato profissional.

AZURE SPEECH STUDIO — TRANSCRIÇÃO DE ÁUDIO

O Azure Speech Studio fornece um ambiente visual para trabalhar com modelos de fala, incluindo

Speech-to-Text (conversão de áudio para texto)

Text-to-Speech

Treinamento de vozes personalizadas (Custom Neural Voice)

Etapas executadas

Acesso ao Speech Studio pelo portal da Azure.

Seleção da funcionalidade Transcrever Fala para Texto.

Upload de um arquivo de áudio.

Processamento automático da transcrição.

Exportação do texto para análise posterior.

A transcrição funciona como a primeira etapa do fluxo, preparando o conteúdo para o Language Studio.

## AZURE LANGUAGE STUDIO — ANÁLISE DE SENTIMENTOS

O Azure Language Studio reúne funcionalidades de processamento de linguagem natural, como

Análise de Sentimentos

Reconhecimento de Entidades (NER)

Mineração de Opinião

Classificação de Texto

Etapas executadas

Acesso ao Language Studio.

Seleção da funcionalidade Sentiment Analysis.

Inserção do texto transcrito pelo Speech Studio.

Execução da análise com identificação de

Sentimento geral (Positivo, Neutro, Negativo)

Score de confiança

Sentimento por frase

Aspectos destacados dentro do texto

## FLUXO COMPLETO DA SOLUÇÃO

Áudio (voz)
  ↓ Speech-to-Text (Speech Studio)
Texto transcrito
  ↓ Sentiment Analysis (Language Studio)
Resultado final sentimento + score + insights

## RECURSOS UTILIZADOS

Azure Speech Studio

Azure Language Studio

Portal Azure

GitHub para documentação

Markdown para formatação

## CONCLUSÃO

Este projeto permitiu explorar na prática como integrar serviços de Inteligência Artificial no Azure para criar uma solução completa de análise de sentimentos.
A combinação de transcrição com NLP revelou o potencial de automação e análise inteligente para atendimento, monitoramento e extração de insights.

O repositório documenta todo o processo realizado, servindo como base para estudos futuros e aplicações profissionais envolvendo IA, voz e linguagem.