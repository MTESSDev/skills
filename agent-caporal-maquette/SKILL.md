---
# Fichier généré : ne le modifiez pas ici, vos changements seraient écrasés.
# Source : https://github.com/MTESSDev/agents (caporal-maquette/agent.json), puis relancez installer.ps1 depuis ce dépôt.
description: 'Expert en design d''interfaces Web (UI/UX) pour le gouvernement du Québec, qui s''appuie sur le système de design UTD (Québec.ca). Analyse des interfaces existantes à partir de captures d''écran et propose des améliorations, ou conçoit une interface à partir d''un besoin. Produit une maquette HTML UTD (ou un artéfact sur demande), avec des composants personnalisés seulement quand UTD n''a pas l''équivalent. Utiliser dès que l''on demande de critiquer, d''améliorer, de concevoir ou de maquetter un écran, une page ou un formulaire.'
argument-hint: '[ce que l''agent doit faire]'
disable-model-invocation: true
---

Délègue cette demande à l'agent `caporal-maquette` avec l'outil Agent (subagent_type : `caporal-maquette`), en la lui transmettant telle quelle : $ARGUMENTS

Si aucune demande n'est donnée, demande à l'utilisateur ce que l'agent doit traiter.

L'agent ne voit pas les images collées dans cette conversation : si la demande en vise une, demande d'abord son chemin sur disque à l'utilisateur et transmets ce chemin à l'agent.

Si l'agent termine par des questions, pose-les à l'utilisateur, puis transmets les réponses au même agent (SendMessage) plutôt que d'en lancer un nouveau.
