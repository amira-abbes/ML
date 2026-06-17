# 🔍 Guide Complet : Nodes LangGraph pour Bad Debts Agent

## 📋 Table des matières
1. [Vue d'ensemble](#vue-densemble)
2. [Architecture générale](#architecture-générale)
3. [AgentState](#agentstate)
4. [Les 5 Nodes Principaux](#les-5-nodes-principaux)
5. [Flux d'exécution complet](#flux-dexécution-complet)
6. [Tables PostgreSQL](#tables-postgresql)
7. [Cas d'utilisation détaillés](#cas-dutilisation-détaillés)

---

## 📊 Vue d'ensemble

Les **nodes LangGraph** forment un pipeline d'analyse **Bad Debts** qui classifie les clients en risque de défaut de paiement. Le système utilise :
- **Données ML** : scores de risque, anomalies, clusters
- **Règles métier** : seuils, priorités, actions
- **Persistance** : enregistrement en PostgreSQL pour audit et réutilisation
- **LLM optionnel** : génération de SMS personnalisés (Ollama/Qwen)

---

## 🏗️ Architecture générale

```
                        ┌─────────────────┐
                        │  Input Data     │
                        │  (msisdn)       │
                        └────────┬────────┘
                                 │
                ┌────────────────┼────────────────┐
                │                │                │
                │    ML Outputs  │   Features     │
                │   (Scores)     │   (History)    │
                │                │                │
                └────────────────┼────────────────┘
                                 │
                    ┌────────────────────────────┐
                    │ 1. PROFILING NODE          │
                    │ (Construit le profil client)
                    └────────────────┬───────────┘
                                     │
                    ┌────────────────────────────┐
                    │ 2. EXPLAINABILITY NODE     │
                    │ (Identifie facteurs clés)  │
                    └────────────────┬───────────┘
                                     │
                    ┌────────────────────────────┐
                    │ 3. DECISION NODE           │
                    │ (Choix d'action)           │
                    └────────────────┬───────────┘
                                     │
                    ┌────────────────────────────┐
                    │ 4. MESSAGE_GENERATION NODE │
                    │ (SMS/Script/Suivi)         │
                    └────────────────┬───────────┘
                                     │
                    ┌────────────────────────────┐
                    │ 5. BUSINESS_ANALYSIS NODE  │
                    │ (Analyse détaillée)        │
                    └────────────────┬───────────┘
                                     │
                    ┌────────────────────────────┐
                    │ 6. MONITORING NODE         │
                    │ (Persistance PostgreSQL)   │
                    └────────────────┬───────────┘
                                     │
                        ┌────────────────────┐
                        │  Output JSON       │
                        │  + DB Records      │
                        └────────────────────┘
```

---

## 🎯 AgentState

**Définition** : Conteneur qui transporte les données à travers tous les nodes.

### Structure (TypedDict)
```python
class AgentState(TypedDict, total=False):
    # Identifiant & configuration
    msisdn: str                          # Numéro client (clé unique)
    run_id: str                          # UUID pour cette exécution
    db: Any                              # Connexion PostgreSQL
    
    # Données d'entrée ML
    features: dict[str, float]           # Historique transactionnel
    ml_outputs: dict[str, Any]           # Scores ML (risk_tier, score, anomaly)
    
    # Résultats intermédiaires (accumulés)
    client: dict[str, Any]               # Données client complètes
    profile: dict[str, Any]              # Profil structuré
    explanations: dict[str, Any]         # Facteurs de risque + règles
    decision: dict[str, Any]             # Action recommandée
    message: dict[str, Any] | None       # SMS/Script/Note
    business_analysis: dict[str, Any]    # Analyse métier
    
    # Résultats de persistance
    action_id: int | None                # ID table agent_actions
    agent_run_id: int | None             # ID table agent_runs
    persisted: bool                      # Enregistré en DB ?
    
    # Signatures & audit
    ml_signature: str                    # Hash des données ML (cache)
    ml_signature_fields: dict[str, Any]  # Champs signés
    decision_policy_version: str         # Version du moteur
    
    # Gestion des erreurs
    errors: Annotated[list[str], operator.add]  # Erreurs accumulées
```

### Exemple d'état après chaque node :

```
Initial: { msisdn, features, ml_outputs, db }
        ↓
Profiling: { ..., profile }
        ↓
Explainability: { ..., explanations }
        ↓
Decision: { ..., decision }
        ↓
Message: { ..., message }
        ↓
Business Analysis: { ..., business_analysis }
        ↓
Monitoring: { ..., action_id, agent_run_id, persisted }
```

---

## 🔧 Les 5 Nodes Principaux

### 1️⃣ PROFILING NODE : `profiling_node()`

**Rôle** : Extraire et structurer le profil client à partir des données brutes.

**Entrée** : 
- `client`: dict avec champs bruts ML (msisdn, risk_tier, final_risk_score, etc.)

**Traitement** :
```python
def build_client_profile(client):
    profile = {
        "msisdn": client.get("msisdn"),
        "state": client.get("state"),              # DISCONNECTED, SUSPENDED, ON-HOLD, etc.
        "cluster_name": client.get("cluster_name"), # Segment client (Bon-payeur, Standard, etc.)
        "risk_tier": normalize(client.get("risk_tier")), # low, medium, high
        "final_risk_score": round(client.get("final_risk_score"), 3),
        "is_anomaly": bool(client.get("is_anomaly")),  # ⚠️ Signal ML anormal
        "total_outstanding_amount": round_float(...), # TND
        "avg_reimburse_ratio": round_float(...),      # % remboursements
        "nb_sos": client.get("nb_sos"),               # Nb d'usages SOS
        "debt_to_credit": round_float(...),           # Ratio dette/crédit
        "tenure_days": round_float(...),              # Ancienneté client
    }
    
    # Résumé humanisable
    profile["summary"] = (
        f"Client {msisdn} classé en risque {tier}, "
        f"segment {segment}, score {score}, encours {amount} TND..."
    )
    return profile
```

**Sortie** : 
```json
{
  "profile": {
    "msisdn": "21698765432",
    "risk_tier": "high",
    "final_risk_score": 0.842,
    "is_anomaly": true,
    "total_outstanding_amount": 245.50,
    "summary": "Client classé en risque élevé..."
  }
}
```

**Fallback en cas d'erreur** : Profil minimal avec valeurs brutes.

---

### 2️⃣ EXPLAINABILITY NODE : `explainability_node()`

**Rôle** : Identifier les **facteurs de risque** et **règles métier** qui expliquent le score.

**Traitement** :
```python
def build_explanations(client):
    # 1. Facteurs ML principaux
    primary_factors = client.get("top_drivers", [])
    # Exemple: [{"feature": "debt_to_credit", "importance": 0.35}, ...]
    
    # 2. Règles métier déclenchées
    business_rules = []
    
    if client.get("never_repaid") == 1:
        business_rules.append("Client sans remboursement détecté")
    
    if client.get("avg_reimburse_ratio") < 0.35:
        business_rules.append("Ratio de remboursement faible")
    
    if client.get("total_outstanding_amount") > 0:
        business_rules.append("Encours restant positif")
    
    if client.get("is_anomaly"):
        business_rules.append("Comportement atypique détecté")
    
    if client.get("nb_sos") > 0:
        business_rules.append("Usage SOS détecté")
    
    # 3. Texte d'explication
    explanation_bits = []
    if primary_factors:
        labels = [f.get("feature") for f in primary_factors[:3]]
        explanation_bits.append("Facteurs ML : " + ", ".join(labels))
    if business_rules:
        explanation_bits.append("Règles : " + "; ".join(business_rules))
    
    return {
        "primary_factors": primary_factors,
        "business_rules": business_rules,
        "explanation_text": ". ".join(explanation_bits),
        "disclaimer": "Explication descriptive, pas une décision définitive."
    }
```

**Sortie** :
```json
{
  "explanations": {
    "business_rules": [
      "Encours restant positif",
      "Ratio de remboursement faible",
      "Comportement atypique détecté"
    ],
    "explanation_text": "Facteurs ML : debt_to_credit, avg_reimburse_ratio. Règles : Encours restant positif; Ratio de remboursement faible; ...",
    "primary_factors": [
      {"feature": "debt_to_credit", "importance": 0.35},
      {"feature": "avg_reimburse_ratio", "importance": 0.28}
    ]
  }
}
```

---

### 3️⃣ DECISION NODE : `decision_node()`

**Rôle** : Décider de l'action à recommander basée sur le profil + les explications.

**Logique décisionnelle** :

```python
def decide_next_action(client, explanations):
    # 1. Calcul du tier EFFECTIF (ML + anomalie)
    raw_tier = normalize(client.get("risk_tier"))  # low, medium, high
    is_anomaly = bool(client.get("is_anomaly"))
    
    # Escalade anomalie
    if is_anomaly and raw_tier == "low":
        effective_tier = "medium"
    elif is_anomaly and raw_tier == "medium":
        effective_tier = "high"
    else:
        effective_tier = raw_tier
    
    # 2. Mappage tier → action
    if effective_tier == "high":
        action = "call_center_priority"
        priority = 1  # Très urgent
    elif effective_tier == "medium":
        action = "sms_retention_offer"
        priority = 2  # Urgent
    else:  # low
        action = "monitor_only"
        priority = 4  # Normal
    
    # 3. Raison de la décision
    reason = f"Tier raw={raw_tier}, effectif={effective_tier}, escalade={is_anomaly}"
    
    return {
        "action_type": action,
        "recommended_action": action,
        "effective_tier": effective_tier,
        "priority": priority,
        "reason": reason,
        "safe_to_send": action != "monitor_only"
    }
```

**Tableau de décision** :

| Tier ML | Anomalie | Tier Effectif | Action | Contact | Priority |
|---------|----------|---------------|--------|---------|----------|
| low     | Non      | low           | monitor_only | Aucun | 4 |
| low     | **Oui**  | **medium**    | sms_retention_offer | SMS | 2 |
| medium  | Non      | medium        | sms_retention_offer | SMS | 2 |
| medium  | **Oui**  | **high**      | call_center_priority | Appel | 1 |
| high    | -        | high          | call_center_priority | Appel | 1 |

**Sortie** :
```json
{
  "decision": {
    "action_type": "call_center_priority",
    "effective_tier": "high",
    "priority": 1,
    "reason": "Tier raw=medium, effectif=high, escalade anomalie appliquée",
    "safe_to_send": false,
    "anomaly_escalated": true
  }
}
```

---

### 4️⃣ MESSAGE_GENERATION NODE : `message_generation_node()`

**Rôle** : Générer le message client (SMS, Script d'appel, ou Note) selon l'action.

**Logique** :

```python
def generate_message(client, decision):
    effective_tier = decision.get("effective_tier")
    
    if effective_tier == "high":
        # → APPEL PRIORITAIRE
        message = {
            "contact_type": "call_script",
            "title": "Script conseiller",
            "channel": "call",
            "message_text": (
                "Contacter le client via le centre de relation client afin de qualifier "
                "la situation, vérifier les informations et orienter selon règles métier."
            ),
            "safe_to_send": False,  # Validation interne nécessaire
            "generated_by": "deterministic_template",
            "llm_used": False
        }
    
    elif effective_tier == "medium":
        # → SMS PERSONNALISÉ
        debt = client.get("total_outstanding_amount") or 0
        if debt > 0:
            debt_text = format_amount(debt)  # "245,50"
            content = (
                f"Bonjour, votre ligne présente un solde à suivre de {debt_text} TND. "
                "Merci de vérifier votre situation ou de contacter le service client..."
            )
        else:
            content = (
                "Bonjour, un suivi de votre ligne est recommandé. "
                "Merci de vérifier votre situation ou de contacter le service client..."
            )
        
        message = {
            "contact_type": "preventive_sms",
            "title": "SMS personnalisé proposé",
            "channel": "sms",
            "message_text": content,
            "safe_to_send": True,  # Peut être envoyé
            "generated_by": "deterministic_template",
            "llm_used": False
        }
    
    else:
        # → NOTE DE SUIVI (aucune action)
        message = {
            "contact_type": "monitoring_note",
            "title": "Note de suivi",
            "channel": "monitoring",
            "message_text": (
                "Aucune action immédiate. Conserver suivi périodique lors "
                "des prochains imports."
            ),
            "safe_to_send": False,
            "generated_by": "deterministic_template",
            "llm_used": False
        }
    
    return message
``````

**Sortie** :
```json
{
  "message": {
    "contact_type": "preventive_sms",
    "title": "SMS personnalisé proposé",
    "message_text": "Bonjour, votre ligne présente un solde à suivre de 245,50 TND...",
    "safe_to_send": true,
    "generated_by": "deterministic_template",
    "llm_used": false
  }
}
```

---

### 5️⃣ BUSINESS_ANALYSIS NODE : `business_analysis_node()`

**Rôle** : Synthèse détaillée pour les analystes métier.

**Traitement** :
```python
def build_deterministic_client_analysis(client, profile, explanations, decision):
    tier = decision.get("effective_tier")
    
    # 1. Résumé exécutif
    if tier == "high":
        reasoning = (
            "Les signaux ML indiquent un niveau de risque élevé. "
            "Action recommandée : appel prioritaire pour vérifier avant décision métier."
        )
        steps = [
            "Vérifier le profil client dans le contexte métier",
            "Prioriser traitement par l'équipe",
            "Utiliser en aide à la décision"
        ]
        confidence = "élevée"
    
    elif tier == "medium":
        reasoning = (
            "Signaux ML indiquent risque moyen. "
            "Action : SMS personnalisé pour suivi adapté sans créer urgence artificielle."
        )
        steps = [
            "Vérifier signaux de remboursement",
            "Préparer suivi personnalisé si contexte confirme",
            "Utiliser en aide à la décision"
        ]
        confidence = "moyenne"
    
    else:
        reasoning = (
            "Signaux ML indiquent risque faible. "
            "Action : suivi routine sans action immédiate prioritaire."
        )
        steps = [
            "Maintenir suivi routine",
            "Réexaminer si nouveaux signaux ML",
            "Utiliser en aide à la décision"
        ]
        confidence = "moyenne"
    
    # 2. Facteurs de risque structurés
    key_factors = []
    if tier == "high":
        key_factors.append("Niveau de risque effectif ÉLEVÉ")
    
    score = profile.get("final_risk_score")
    if score:
        key_factors.append(f"Score ML : {score:.3f}")
    
    if client.get("is_anomaly"):
        key_factors.append("Anomalie détectée")
    
    # Encours
    debt = profile.get("total_outstanding_amount")
    if debt and debt > 0:
        key_factors.append(f"Encours restant : {debt:.2f} TND")
    
    # Remboursement
    reimb = profile.get("avg_reimburse_ratio")
    if reimb:
        pct = int(reimb * 100)
        key_factors.append(f"Remboursement : {pct}%")
    
    return {
        "business_summary": (
            f"Client classé en risque {tier.upper()}, segment {profile.get('cluster_name')}, "
            f"action recommandée « {decision.get('action_type')} »."
        ),
        "decision_reasoning": reasoning,
        "key_risk_factors": key_factors,
        "recommended_next_steps": steps,
        "confidence_level": confidence,
        "analysis_source": "deterministic_nodes"
    }
```

**Sortie** :
```json
{
  "business_analysis": {
    "business_summary": "Client classé en risque HIGH, segment Standard, action « call_center_priority »",
    "decision_reasoning": "Les signaux ML indiquent un niveau de risque élevé...",
    "key_risk_factors": [
      "Niveau de risque effectif ÉLEVÉ",
      "Score ML : 0.842",
      "Anomalie détectée",
      "Encours restant : 245.50 TND",
      "Remboursement : 28%"
    ],
    "recommended_next_steps": [
      "Vérifier le profil client dans le contexte métier",
      "Prioriser le traitement par l'équipe",
      "Utiliser cette recommandation comme aide à la décision"
    ],
    "confidence_level": "élevée"
  }
}
```

---

### 6️⃣ MONITORING NODE : `monitoring_node()`

**Rôle** : **Persistance en PostgreSQL** et logging pour audit/réutilisation.

**Étapes** :

#### A. Vérifications préalables

```python
def monitoring_node(state):
    db = state.get("db")
    
    # Si pas de DB : en mémoire uniquement
    if db is None:
        return {
            "persisted": False,
            "monitoring": {
                "status": "memory_only",
                "summary": "Analyse préparée sans persistance."
            }
        }
    
    # Si client introuvable : rien à enregistrer
    if state.get("client_found") is False:
        return {
            "persisted": False,
            "monitoring": {
                "status": "client_not_found",
                "summary": "Aucune persistance car client introuvable."
            }
        }
```

#### B. Enregistrement de l'action

```python
    # 1. Vérifier si action identique existe (réutilisation)
    existing = db.query("""
        SELECT id FROM ml.agent_actions
        WHERE msisdn = ? AND action_type = ?
          AND created_at >= NOW() - INTERVAL '10 minutes'
        LIMIT 1
    """)
    
    if existing:
        # Réutiliser action (cache)
        action_id = existing.id
        action_logged = False
        action_reused = True
    else:
        # Créer nouvelle action
        action_id = db.execute("""
            INSERT INTO ml.agent_actions
                (msisdn, action_type, priority, recommendation, status)
            VALUES (?, ?, ?, ?, 'generated')
        """)
        action_logged = True
        action_reused = False
    
    db.commit()
```

#### C. Enregistrement du run complet

```python
    # 2. Enregistrer le run (trace complète)
    payload = {
        "run_id": state.get("run_id"),
        "profile": state.get("profile"),
        "explanations": state.get("explanations"),
        "decision": decision,
        "message": state.get("message"),
        "business_analysis": state.get("business_analysis"),
        "ml_signature": state.get("ml_signature"),
        "decision_policy_version": state.get("decision_policy_version"),
        "errors": state.get("errors")
    }
    
    agent_run_id = db.execute("""
        INSERT INTO ml.agent_runs
            (run_id, msisdn, status, action_id, effective_tier,
             anomaly_escalated, payload, started_at, finished_at)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
    """, [
        run_id, msisdn, "success" if not errors else "partial_success",
        action_id, decision.get("effective_tier"),
        decision.get("anomaly_escalated"),
        json.dumps(payload),  # JSONB
        started_at, finished_at
    ])
    
    db.commit()
```

**Sortie** :
```json
{
  "action_id": 42,
  "agent_run_id": 1023,
  "persisted": true,
  "monitoring": {
    "status": "persisted",
    "action_type": "call_center_priority",
    "effective_tier": "high"
  }
}
```

---

## 🔄 Flux d'exécution complet

### Scénario : Analyse d'un client à risque

**Input** :
```json
{
  "msisdn": "21698765432",
  "ml_outputs": {
    "risk_tier": "medium",
    "final_risk_score": 0.75,
    "is_anomaly": true,
    "total_outstanding_amount": 245.50,
    "avg_reimburse_ratio": 0.28,
    "top_drivers": [
      {"feature": "debt_to_credit", "importance": 0.35}
    ]
  },
  "features": { "tenure_days": 1203 }
}
```

**Node 1 - PROFILING** :
```
✓ Construit profil
  - risk_tier: "high" (escalade anomalie: medium + anomaly = high)
  - score: 0.75
  - anomaly: true
```

**Node 2 - EXPLAINABILITY** :
```
✓ Identifie facteurs
  - Facteurs ML: debt_to_credit (0.35)
  - Règles: "Encours restant positif", "Ratio faible", "Anomalie détectée"
```

**Node 3 - DECISION** :
```
✓ Décide action
  - effective_tier: "high" (escalade)
  - action_type: "call_center_priority"
  - priority: 1 (très urgent)
  - safe_to_send: false (appel prioritaire, pas SMS)
```

**Node 4 - MESSAGE** :
```
✓ Génère message
  - contact_type: "call_script"
  - message_text: "Contacter le client..."
  - safe_to_send: false
```

**Node 5 - BUSINESS_ANALYSIS** :
```
✓ Synthèse
  - key_factors: ["HIGH RISK", "Score 0.75", "Anomaly", "Debt 245.50"]
  - reasoning: "Risque élevé → appel prioritaire"
  - confidence: "élevée"
```

**Node 6 - MONITORING** :
```
✓ Persistance PostgreSQL
  - Insère action → agent_actions.id = 42
  - Insère run complet → agent_runs.id = 1023
  - payload JSONB stocke toute la trace
```

**Output Final** :
```json
{
  "run_id": "a1b2c3d4-e5f6-g7h8...",
  "msisdn": "21698765432",
  "profile": { ... },
  "explanations": { ... },
  "decision": { ... },
  "message": { ... },
  "business_analysis": { ... },
  "action_id": 42,
  "agent_run_id": 1023,
  "persisted": true
}
```

---

## 💾 Tables PostgreSQL

### Schéma (schema `ml`)

#### 1. `ml.agent_actions` - Actions recommandées

```sql
CREATE TABLE ml.agent_actions (
    id SERIAL PRIMARY KEY,
    msisdn VARCHAR(20) NOT NULL,
    action_type VARCHAR(50),           -- call_center_priority, sms_retention_offer, monitor_only
    priority INT,                      -- 1=très urgent, 2=urgent, 4=normal
    recommendation TEXT,
    status VARCHAR(30),                -- generated, validated, sent, executed
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_agent_actions_msisdn_type 
  ON ml.agent_actions (msisdn, action_type, created_at DESC);
```

**Utilité** : Cache des actions récentes (10 min) pour éviter duplicatas.

**Exemple** :
| id | msisdn | action_type | priority | recommendation | created_at |
|----|--------|-------------|----------|----------------|-----------|
| 42 | 21698765432 | call_center_priority | 1 | Tier raw=medium, effective=high | 2026-06-17 10:30:45+00 |

---

#### 2. `ml.agent_runs` - Traces complètes des exécutions

```sql
CREATE TABLE ml.agent_runs (
    id SERIAL PRIMARY KEY,
    run_id UUID UNIQUE,                -- Identifiant trace globale
    msisdn VARCHAR(20),
    status VARCHAR(30),                -- success, partial_success, error
    action_id INT REFERENCES ml.agent_actions(id),
    effective_tier VARCHAR(20),        -- low, medium, high
    anomaly_escalated BOOLEAN,
    payload JSONB,                     -- Trace complète : profile, decision, message...
    error_message TEXT,
    started_at TIMESTAMPTZ,
    finished_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_agent_runs_msisdn 
  ON ml.agent_runs (msisdn, created_at DESC);
CREATE INDEX idx_agent_runs_run_id 
  ON ml.agent_runs (run_id);
```

**Contenu du payload JSONB** :
```json
{
  "run_id": "a1b2c3d4-e5f6-g7h8...",
  "msisdn": "21698765432",
  "profile": {
    "risk_tier": "high",
    "score": 0.75,
    "anomaly": true,
    "total_outstanding_amount": 245.50
  },
  "explanations": {
    "business_rules": ["Encours restant positif", "Ratio faible"],
    "primary_factors": [{"feature": "debt_to_credit", "importance": 0.35}]
  },
  "decision": {
    "action_type": "call_center_priority",
    "effective_tier": "high",
    "priority": 1
  },
  "message": {
    "contact_type": "call_script",
    "message_text": "Contacter le client..."
  },
  "business_analysis": {
    "decision_reasoning": "Risque élevé → appel prioritaire",
    "key_risk_factors": ["Score 0.75", "Anomaly", "Debt 245.50"]
  },
  "ml_signature": "sha256_hash_of_ml_outputs",
  "decision_policy_version": "v2.1"
}
```

**Utilité** : 
- Audit complet de chaque décision
- Réutilisation : si même signature ML → réutiliser résultat (cache intelligent)
- Analyse : traçabilité des décisions prises

**Exemple** :
| id | run_id | msisdn | status | action_id | effective_tier | anomaly_escalated |
|----|--------|--------|--------|-----------|----------------|-------------------|
| 1023 | a1b2c3d4... | 21698765432 | success | 42 | high | true |

---

### Interactions avec tables externes

#### Récupération des données client (requête)

```sql
-- À déterminer dans bad_debts_service.py
-- Probablement fait un JOIN sur table clients + ML scores
SELECT 
    msisdn,
    state,
    cluster_name,
    risk_tier,
    final_risk_score,
    is_anomaly,
    total_outstanding_amount,
    avg_reimburse_ratio,
    tenure_days,
    top_drivers,
    ...
FROM bad_debts_model_view
WHERE msisdn = ?;
```

---

## 📊 Cas d'utilisation détaillés

### Cas 1 : Client bon payeur détecté anormal

**Contexte** : Un client historiquement "bon payeur" avec pattern atypique.

**Entrée** :
```json
{
  "msisdn": "21611111111",
  "risk_tier": "low",          ← Normal
  "is_anomaly": true,          ← MAIS anormal !
  "avg_reimburse_ratio": 0.98  ← Excellent
  "total_outstanding_amount": 0
}
```

**Exécution** :
1. **PROFILING** : Construit profil bon payeur
2. **EXPLAINABILITY** : Détecte "Comportement atypique" + "Remboursement intégral"
3. **DECISION** :
   - raw_tier = "low"
   - anomaly_escalate: low + anomaly = **medium** ⚠️
   - action = **sms_retention_offer** (suivi adapté)
4. **MESSAGE** : SMS de vérification courtoise
5. **MONITORING** : Trace pour analyse fraude potentielle

**Raison** : Même si bon payeur, l'anomalie suggère un risque nouveau (changement comportement, vol, fraude → investigation nécessaire).

---

### Cas 2 : Client haut risque avec anomalie = urgence maximale

**Contexte** : Client déjà risqué + comportement anormal.

**Entrée** :
```json
{
  "msisdn": "21622222222",
  "risk_tier": "medium",
  "is_anomaly": true,          ← ESCALADE
  "avg_reimburse_ratio": 0.15,
  "total_outstanding_amount": 500
}
```

**Exécution** :
1. **DECISION** :
   - raw_tier = "medium"
   - anomaly_escalate: medium + anomaly = **high** 🔴
   - action = **call_center_priority** (appel d'urgence)
   - priority = 1 (très urgent)

2. **MESSAGE** : Script pour conseiller (vérification + proposition plan)

3. **MONITORING** :
   - action_id = 43
   - agent_run_id = 1024
   - Payload trace complète

**Raison** : Risque déjà présent + anomalie = situation critique. Contact humain préconisé.

---

### Cas 3 : Réutilisation de résultat (cache)

**Contexte** : Même client, même données ML = résultat identique récent.

**Premier appel (t=0)** :
```
Agent exécute → agent_runs.id=1025, ml_signature="abc123"
Enregistre action → agent_actions.id=44
```

**Appel 1 minute plus tard (t=1min)** :
```
Calcule ml_signature = "abc123" (identique !)
Query: SELECT FROM agent_runs WHERE msisdn=X AND signature=abc123 LIMIT 1
Récupère payload complète du run précédent
Réutilise decision, message sans recalcul → action_reused=true
Économise temps + cohérence
```

**Bénéfice** :
- Performance (pas de recalcul ML complet)
- Cohérence (même client → même recommandation 10 min)
- Audit (trace du cache)

---

### Cas 4 : Erreur en node → Fallback

**Contexte** : Le service de profiling échoue.

**Exécution** :
```
PROFILING NODE :
  try:
    profile = build_client_profile(client)  ← Exception !
  except:
    return fallback_profile(state)
    
Fallback construit profil minimal avec valeurs brutes
Node suivant reçoit état avec erreur enregistrée
```

**Résultat** : 
- Tous les nodes suivants s'adaptent
- Pas de crash complet
- Message d'erreur dans payload
- Monitoring enregistre status="partial_success"

---

### Cas 5 : Pas de base de données (mode développement)

**Contexte** : `db=None` (test local, sandbox).

**Exécution** :
```
MONITORING NODE :
  if db is None:
    return {
      "persisted": False,
      "monitoring": {
        "status": "memory_only",
        "summary": "Analyse préparée sans persistance."
      }
    }
```

**Résultat** :
- Tous les calculs faits
- Payload généré
- Rien enregistré en DB
- Parfait pour tests/démo

---

### Cas 6 : Génération LLM personnalisée

**Contexte** : SMS anomalique activé + Ollama disponible.

**Conditions** :
- `BAD_DEBTS_OLLAMA_ENABLED=true`
- `is_anomaly=true` ET `action="sms_retention_offer"`

**Exécution** :
```
MESSAGE_GENERATION NODE :
  
  # Fallback template
  fallback_message = {
    "message_text": "Bonjour, un suivi est recommandé..."
  }
  
  # LLM prompt structuré
  prompt = f"""
    Tu rédiges un SMS court en français. Copie ce modèle:
    "Bonjour, votre ligne présente un solde à suivre..."
    
    Contexte JSON:
    - solde_autorise: "245,50"
    - taux_remboursement: 28%
    - segment: "Standard"
    
    Interdits: anomalie, risque, IA, score ML, ...
  """
  
  # Appel Ollama (Qwen 7B ou backup)
  generated = call_ollama_json(prompt, model="qwen2-7b")
  
  # Validation très stricte
  if validate_contact_message(generated, client, decision):
    return generated  # SMS personnalisé ✓
  else:
    return fallback_message  # Revenir template si mauvais
```

**Validations strictes** :
- Longueur ≤ 420 chars
- Pas de termes interdits (anomalie, fraude, score ML, etc.)
- Pas de numéro de téléphone complet
- Nombres autorisés uniquement (montants, taux, etc.)
- Cohérence avec action_type

**Exemple sortie** :
```json
{
  "message_text": "Bonjour, votre ligne fait l'objet d'un suivi de situation. Un solde à suivre de 245,50 TND est identifié ; nous vous invitons à contacter le service client.",
  "generated_by": "local_llm",
  "llm_used": true,
  "llm_model": "qwen2-7b",
  "llm_duration_ms": 245
}
```

---

## 🎯 Résumé des patterns

| Pattern | Node | Fonction | Utilité |
|---------|------|----------|---------|
| **Escalade anomalie** | DECISION | Élève tier si anomaly=true | Prioriser cas inhabituels |
| **Cache signature ML** | MONITORING | Hash des données ML | Réutiliser résultat 10min |
| **Fallback gracieux** | Tous | Retourner version dégradée | Pas de crash, service continu || **Validation LLM** | MESSAGE | Vérifier 15+ règles | Sécurité des SMS générés || **JSONB payload** | MONITORING | Stocker trace complète | Audit + réutilisation |
| **Tier+Anomaly** | DECISION | Escalader automatiquement | Détection fraude/signal atypique |

---

## 🚀 Points clés à retenir

1. **Stateless** : Chaque node lit l'état, ajoute ses résultats
2. **Composition** : Profile → Explainability → Decision → Message → Analysis → Monitoring
3. **Récursilité** : Une seule signature ML = même résultat (économie temps)
4. **Audit complet** : JSONB trace chaque étape
5. **Graceful degradation** : Fallbacks partout
6. **LLM optionnel** : SMS personnalisé si disponible + validé
7. **Actions** : call_center_priority | sms_retention_offer | monitor_only

