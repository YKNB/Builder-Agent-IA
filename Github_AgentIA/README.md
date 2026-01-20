# 🤖  AI Agent in n8n (Ollama + Redis + HTTP Tools)

## 📌 Objectif du projet

Ce projet a pour objectif de **construire un véritable agent IA autonome dans n8n**, capable de :

- Comprendre une demande utilisateur  
- Décider quand utiliser un outil externe  
- Appeler une API HTTP (GitHub)  
- Traiter la réponse  
- Restituer une réponse fiable et factuelle  
- Mémoriser les échanges grâce à une mémoire persistante (Redis)

👉 Le tout **en local**, sans dépendance à une API cloud propriétaire.

---

## 🧠 Architecture globale

Utilisateur (Chat)  
↓  
When Chat Message Received  
↓  
Agent (Tools Agent)  
• Ollama Chat Model (LLM local)  
• Redis Chat Memory (mémoire persistante)  
• HTTP Request Tool (API GitHub)  
↓  
Réponse finale à l’utilisateur

---

## 🧩 Composants utilisés

### 1️⃣ n8n
Plateforme d’automatisation low-code utilisée ici comme **orchestrateur d’agent IA**.

Rôles :
- Orchestration LLM + tools  
- Gestion de la mémoire  
- Visualisation des logs  

---

### 2️⃣ When Chat Message Received
Point d’entrée du workflow.

Fournit :
- sessionId  
- chatInput  
- action  

---

### 3️⃣ Agent (Tools Agent)
Cerveau décisionnel.

Rôles :
- Analyse de l’intention utilisateur  
- Décision d’usage d’outils  
- Synthèse de la réponse finale  

Règles :
- ❌ Pas d’hallucination  
- ✅ Tool obligatoire pour GitHub  
- ❌ Pas de réponse depuis la connaissance interne  

---

### 4️⃣ Ollama Chat Model
LLM local utilisé pour le raisonnement.

Avantages :
- 100 % local  
- Rapide  
- Contrôlable  

---

### 5️⃣ HTTP Request Tool
Appel API GitHub :

https://api.github.com/repos/n8n-io/n8n

Utilisé pour :
- Récupérer des données réelles  
- Éviter toute hallucination  

---

### 6️⃣ Redis Chat Memory
Mémoire persistante des conversations.

Fonctions :
- Historique par session  
- Contexte conversationnel  
- Scalabilité  

---

## 🐳 Infrastructure Agent IA

![first_Agent_IA.PNG](https://www.dropbox.com/scl/fi/7ef7wowriuswxrh1lw5o8/first_Agent_IA.PNG?rlkey=03aj96s8ksp2syfv8suffd4la&dl=0&raw=1)
