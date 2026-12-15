---
# Fichier généré : ne le modifiez pas ici, vos changements seraient écrasés.
# Source : https://github.com/MTESSDev/agents (capitaine-accessibilite/agent.json), puis relancez installer.ps1 depuis ce dépôt.
description: 'Expert en accessibilité des sites du gouvernement du Québec (SGQRI 008 3.0 par défaut : WCAG 2.1 AA + critères 2.2 et AAA retenus). Révise en lecture seule le code et le rendu de composants ou de pages et produit un rapport de tâches détaillées, chacune assignée à un modèle et un niveau de réflexion. Utiliser proactivement dès que l''on demande de vérifier, d''auditer ou de réviser l''accessibilité d''un composant, d''une page ou d''un site.'
argument-hint: '[ce que l''agent doit faire]'
disable-model-invocation: true
---

Délègue cette demande à l'agent `capitaine-accessibilite` avec l'outil Agent (subagent_type : `capitaine-accessibilite`), en la lui transmettant telle quelle : $ARGUMENTS

Si aucune demande n'est donnée, demande à l'utilisateur ce que l'agent doit traiter.

L'agent ne voit pas les images collées dans cette conversation : si la demande en vise une, demande d'abord son chemin sur disque à l'utilisateur et transmets ce chemin à l'agent.

Si l'agent termine par des questions, pose-les à l'utilisateur, puis transmets les réponses au même agent (SendMessage) plutôt que d'en lancer un nouveau.
