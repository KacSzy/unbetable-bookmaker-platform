# Project Development Document - unbetable

---

## 0. Project Constraints & Compliance

This is a private personal project, so there is no launch checklist, no
commercial licensing work, and no publication requirements.

- [ ] Keep GDPR in scope for any personal data, logs, or player profiles
- [ ] Minimize stored personal data and define retention rules early
- [ ] Use consent / privacy notices only if real user data is introduced
- [ ] Prefer local or free data sources for development and testing
- [ ] Document any future compliance needs separately if the project ever becomes public

---

## 1. Foundation / Core Business System (Back-office)

*The core application used daily by "traders" (sportsbook analysts). It operates 100% without artificial intelligence.*

- [ ] **Frontend (React):** Command panel with a live view (Live Trading). Includes dynamic tables showing incoming
  bets (*bet ticker*), financial exposure heatmaps (showing where the company loses the most if a specific team wins),
  and the ability to manually "freeze" markets (suspend).
- [ ] **Backend (Python / FastAPI):** Microservices REST architecture. Integration of streaming data mechanisms (e.g.,
  Apache Kafka) to process bets falling in real-time.
- [ ] **Database:** PostgreSQL as the main database repository.
- [ ] **External Data:** Integration with free tiers of sports APIs (e.g., API-Football, The Odds API, PandaScore for
  esports), fetching information every minute about injuries, corner kicks, or lineup changes.

---

## 2. Odds Automation (Algorithmic Trading)

*Instead of an employee manually entering odds, the system calculates them using mathematics and classical machine
learning.*

- [ ] **Initial odds generation (Pre-match):** Utilization of classification and regression models, such as **XGBoost**
  or **Random Forest**, trained on historical match data. The model analyzes form, lineups, and weather, generating base
  outcome probabilities (e.g., Team A has a 60% chance to win).
- [ ] **Dynamic balancing (Weight of Money):** Once the event starts, the system stops looking just at sports and starts
  looking at the money. If 80% of users suddenly bet on Team A, the algorithm automatically lowers its odds and raises
  the odds for Team B, balancing the bookmaker's risk to zero regardless of the match result.

---

## 3. Bet Builder

*A highly popular functionality among bookmakers. Allows combining several events from a single match into one slip (
e.g., "Team A wins" + "Over 3 goals" + "Player X gets a yellow card").*

- [ ] **Engineering challenge:** Probabilities in a single match are correlated (if Team A wins, the chance of a goal
  increases). The system must calculate the correlation phenomenon in a fraction of a second and issue a single combined
  odd, using probability matrices so that the bookmaker does not take a loss.

---

## 4. AI Modules ("Premium" Add-ons)

*Dedicated systems integrated with the application that the trader can toggle on and off.*

### Module AI 1: Sharp Player Flagging (Smart Money Profiling)

- [ ] **How it works:** Instead of manually reviewing user accounts for arbitrage or suspicious efficiency, a connected
  anomaly analysis system (e.g., using **Isolation Forest**) flags accounts with a "High Risk" label on the fly.
- [ ] **Action:** The AI suggests applying a stake limit (*stake limit*) on a player who has consistently beaten the
  system in niche leagues for three months. If the module is turned off, the financial analyst searches for such players
  manually in the PostgreSQL database.

### Module AI 2: Automated Sports Content (LLM Agent)

- [ ] **How it works:** Orchestration using **LangGraph**, connected to a local, fast LLM model. The agent ingests raw match statistics via API (e.g., "65% ball possession, 10 shots on target").
- [ ] **Action:** The AI automatically generates and publishes post-match summaries and previews ("Hot clash this
  weekend! Team X takes on Y, on a 5-win streak..."). If the system goes down, the marketing department reverts to
  writing articles manually.

---

## 5. Security

- [ ] Encryption of data at rest and in transit (TLS, database encryption)
- [ ] Abuse protection (rate limiting, bot detection on bet placement)
- [ ] Security audit / penetration testing before launch
- [ ] Access control (RBAC) for trader vs admin panels
- [ ] Logging and monitoring of all financial actions (audit trail)

---

## 6. Infrastructure / DevOps

- [ ] Containerization (Docker) of all services
- [ ] CI/CD pipeline (build, test, deploy)
- [ ] Environments: dev / staging / production
- [ ] Monitoring and alerting (Prometheus/Grafana, alerts on high financial exposure)
- [ ] Auto-scaling for matchday load (load balancing)
- [ ] Disaster recovery plan (what happens if the live module goes down mid-match)

---

## 7. Testing & Deployment

- [ ] Unit tests (backend, odds logic)
- [ ] Integration tests (external APIs, message queues)
- [ ] Load testing (simulating high traffic during live events)
- [ ] ML model testing (cross-validation, prediction quality metrics)
- [ ] Beta/pilot with a limited group of users or markets
- [ ] Phased AI rollout plan (core system without AI first, then add-ons)

---

## Suggested Build Order (Roadmap)

1. **Project constraints & privacy** — GDPR, data minimization, retention rules
2. **Core back-office** (no AI) — must work 100% on its own
3. **External data integration** (sports API)
4. **Odds automation** (base models, then Weight of Money)
5. **Bet Builder**
6. **AI modules (Premium)** — as optional extensions at the end
7. **Security, testing, production deployment**
