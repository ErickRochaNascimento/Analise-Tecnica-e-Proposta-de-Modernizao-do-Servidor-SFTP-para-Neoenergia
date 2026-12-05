# Análise Técnica e Proposta de Modernização do Servidor SFTP para Neoenergia

Projeto de consultoria que analisa o servidor SFTP da Neoenergia e propõe sua modernização, com base na disciplina de Arquitetura de Computadores.

> **Contexto:** IFBA — disciplina Arquitetura de Computadores, projeto de consultoria para a Neoenergia, empresa privada do setor elétrico brasileiro

## Sobre

Este repositório documenta um projeto de consultoria realizado para a **Neoenergia**. O trabalho proporciona uma experiência prática de consultoria em tecnologia, abordando a análise, a avaliação e a proposta de modernização de um servidor utilizado para transferência segura de arquivos (SFTP).

## Objetivo

Proporcionar uma experiência prática de consultoria em tecnologia, abordando a análise, avaliação e proposta de modernização de um servidor utilizado para transferência segura de arquivos (SFTP), aplicando conhecimentos da disciplina de **Arquitetura de Computadores**.

## Equipe

- Erick Nascimento — https://github.com/ErickRochaNascimento
- Jose Raimundo da Hora — https://github.com/Raymond-slayer
- João Vitor Ferreira da Silva — https://github.com/v1t1nhobr
- Daniel Moreira — https://github.com/Daniel-mgs
- Raul Regis — https://github.com/Raul-Regis

## Entregáveis

- **Mapa Mental:** https://drive.google.com/drive/folders/1SJAlnDwK9ykZi01ZzDql2UsOSG0mSRMi?usp=drive_link
- **Podcast:** https://open.spotify.com/episode/7msh6v5PCn7zZob0YEfYlW?si=VitDowVXR5uCkNU70OOEEA
- **Quiz Interativo:** https://kahoot.it/solo/?quizId=7d04de89-ac9d-46d9-a6c8-289b5863d4e4

## Descritivo da consultoria

A consultoria teve como escopo a análise técnica do servidor `bmep967.neoenergia.net`, utilizado pela Neoenergia para operações críticas via **SFTP (Secure File Transfer Protocol)**.

### Especificações técnicas

- **Sistema Operacional:** UNIX
- **Processador:** Intel Xeon (x64)
- **Memória RAM:** 32GB DDR4
- **Armazenamento:** HD de 500GB (~468GB utilizáveis)

### Resultados da análise

**CPU:**
- Utilização média baixa (~30% em pico)
- Atividade mais intensa em horário comercial
- **Status:** Normal

**Memória:**
- Uso de ~90% das páginas de memória
- ~10% de memória real disponível para aplicações
- **Status:** Normal (com necessidade de monitoramento)

**Disco (HD):**
- Uso de 95,5% (~447GB usados)
- Apenas ~20,5GB (~4,5%) disponíveis
- **Status:** Em risco crítico

## Problema identificado

O **HD do servidor encontra-se em estado crítico de ocupação**, o que pode levar a falhas de upload, indisponibilidade do serviço SFTP, perda de logs e possíveis travamentos.

## Soluções propostas

### 1. Implementação de SSD NVME M.2 (1TB)

- Armazenamento rápido e confiável
- SSD para aplicação SFTP; HD mantido para o sistema
- Custo estimado: R$ 600 a R$ 900 (único)

### 2. Migração para armazenamento em nuvem

- Uso de Azure, Google Cloud ou AWS S3
- Alta escalabilidade, disponibilidade e automação
- Custo estimado mensal: R$ 1300 a R$ 1400

### 3. Modelo híbrido (local + nuvem)

- Dados recentes no HD/SSD local; backups na nuvem
- Ferramentas como Rclone ou S3FS para integração
- Custo estimado mensal: R$ 700 a R$ 1200

**Recomendação final:** adoção do **modelo híbrido**, combinando desempenho local com escalabilidade e segurança da nuvem.

## Feedback do cliente

> *Feedback pendente.*

## Como acessar

Este repositório documenta o trabalho de consultoria: o conteúdo está neste README e nos entregáveis listados acima (mapa mental, podcast e quiz interativo). Este README atende aos critérios da disciplina para a **Tarefa 1 – Repositório GitHub**, incluindo: objetivo, descrição técnica, entregáveis, equipe e proposta de solução com análise crítica.

## Autor

**Erick Rocha Luciano Nascimento** — Análise e Desenvolvimento de Sistemas (IFBA)
- GitHub: https://github.com/ErickRochaNascimento
- LinkedIn: https://www.linkedin.com/in/erickrochanascimento
