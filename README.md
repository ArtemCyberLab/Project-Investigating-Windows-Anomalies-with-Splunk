Overview

In this project, I conducted a hands-on investigation of suspicious activity on Windows hosts using Splunk. The goal was to simulate a SOC analyst workflow: collecting, analyzing, and correlating log data to detect anomalous behavior and potential backdoor activity. This project allowed me to practice practical log analysis, event correlation, and PowerShell forensic investigation in a controlled lab environment.

Project Description

During the investigation, I deployed the TryHackMe lab machine and ingested all the provided Windows logs into Splunk under the main index. Once the data was available, I began analyzing the events to uncover suspicious patterns.

One of the first observations was the creation of a backdoor user on one of the hosts. Using Splunk filters and specific Event IDs, I was able to trace the account creation, identify the exact username (A1berto), and locate the registry keys modified to support this unauthorized access. This process reinforced the importance of correlating Event ID 4720 (user creation) with registry modifications (Event ID 12) to understand attacker persistence.

Further analysis revealed that the attacker attempted to impersonate an existing user (Alberto) by slightly modifying the username. Examining command execution logs (Event ID 4688) allowed me to identify the exact command used for remote user creation via WMIC, highlighting how attackers leverage legitimate administrative tools for malicious purposes. Interestingly, there were no successful login attempts by the backdoor user, which suggested that the adversary created the account primarily for lateral movement or future access.

In parallel, I focused on PowerShell activity on another host (James.browne). PowerShell logging was enabled, which provided visibility into 79 suspicious events. By decoding Base64-encoded commands, I was able to uncover an HTTP request to a suspicious endpoint (hxxp://10.10.10.5/news.php), demonstrating how attackers often encode payloads to evade detection. Tools like CyberChef proved invaluable for decoding and analyzing these payloads efficiently.

Throughout this project, I practiced:

Using Splunk to filter by Event ID, hostname, and user fields

Correlating logs to understand the sequence of attacker actions

Decoding obfuscated PowerShell commands to reveal C2 activity

Identifying indicators of compromise (IoCs) and anomalous behavior

Key Takeaways

This project emphasized the value of centralized log analysis and proactive monitoring:

Event correlation is critical: Individual log entries rarely tell the full story. Connecting user creation events, registry modifications, and command execution helped reconstruct attacker behavior.

PowerShell logging is essential: Advanced attacks often leverage built-in tools. Monitoring PowerShell execution can uncover hidden attacks.

Data decoding skills are crucial: Techniques like Base64 decoding are frequently needed to interpret attacker payloads.

Overall, this project improved my skills in threat hunting, incident response, and forensic log analysis. It also reinforced how attackers can manipulate legitimate administrative tools to maintain stealthy access, and how proper logging and monitoring can uncover these tactics.


Investigando Anomalias no Windows com Splunk
Visão Geral

Neste projeto, conduzi uma investigação prática sobre atividades suspeitas em hosts Windows utilizando o Splunk. O objetivo foi simular o fluxo de trabalho de um analista SOC: coletar, analisar e correlacionar dados de logs para identificar comportamentos anômalos e possíveis backdoors. O projeto me permitiu aplicar na prática análise de logs, correlação de eventos e investigação forense de PowerShell em um ambiente controlado de laboratório.

Descrição do Projeto

Durante a investigação, iniciei o ambiente de laboratório do TryHackMe e ingeri todos os logs de Windows fornecidos no índice main do Splunk. Com os dados disponíveis, comecei a analisar os eventos em busca de padrões suspeitos.

Uma das primeiras descobertas foi a criação de um usuário backdoor em um dos hosts. Utilizando filtros do Splunk e IDs de eventos específicos, consegui rastrear a criação da conta, identificar o nome de usuário exato (A1berto) e localizar as chaves de registro modificadas para manter o acesso não autorizado. Esse processo reforçou a importância de correlacionar o Event ID 4720 (criação de usuário) com modificações de registro (Event ID 12) para entender a persistência do invasor.

Além disso, notei que o atacante tentou se passar por um usuário legítimo (Alberto), alterando levemente o nome de usuário. Ao examinar os logs de execução de comandos (Event ID 4688), identifiquei o comando exato usado para criar o usuário remotamente via WMIC, mostrando como invasores utilizam ferramentas administrativas legítimas para fins maliciosos. Curiosamente, não houve nenhuma tentativa de login bem-sucedida pelo usuário backdoor, sugerindo que a conta foi criada para movimentação lateral ou acesso futuro.

Em paralelo, concentrei-me na atividade de PowerShell em outro host (James.browne). A ativação do log de PowerShell proporcionou visibilidade sobre 79 eventos suspeitos. Ao decodificar comandos em Base64, descobri uma requisição HTTP para um endpoint suspeito (hxxp://10.10.10.5/news.php), demonstrando como invasores frequentemente codificam payloads para evitar detecção. Ferramentas como o CyberChef foram essenciais para decodificação e análise rápida dos comandos.

Durante este projeto, pratiquei:

Uso do Splunk para filtrar por Event ID, hostname e usuário

Correlação de logs para entender a sequência de ações do invasor

Decodificação de comandos PowerShell ofuscados para revelar atividades de C2

Identificação de indicadores de comprometimento (IoCs) e comportamentos anômalos

Principais Aprendizados

Este projeto destacou a importância da análise centralizada de logs e do monitoramento proativo:

Correlação de eventos é fundamental: Entradas de logs isoladas raramente mostram o quadro completo. Conectar eventos de criação de usuário, modificações de registro e execução de comandos ajudou a reconstruir o comportamento do invasor.

Logging de PowerShell é essencial: Ataques avançados frequentemente exploram ferramentas nativas. Monitorar execuções de PowerShell ajuda a revelar ataques ocultos.

Habilidades de decodificação são cruciais: Técnicas como decodificação Base64 são frequentemente necessárias para interpretar payloads de atacantes.

No geral, este projeto aprimorou minhas habilidades em caça a ameaças, resposta a incidentes e análise forense de logs, reforçando como invasores podem manipular ferramentas administrativas legítimas para manter acesso furtivo e como o monitoramento adequado pode detectar essas técnicas.



