# Data Platform Capstone: End-to-End Solution Workshop

**Session Time:** 120 minutes

---

## Table of Contents

1. Workshop Overview
2. Project Scoping & Planning
3. Architecture Design
4. Lab: Data Platform Capstone - End-to-End Solution
5. Evaluation & Production Readiness
6. Wrap-Up and Next Steps

---

## Learning Objectives

Upon completion of this session, participants will be able to:

* **Design** an end-to-end data platform by defining a real-world business problem, selecting appropriate architecture patterns, and outlining integration of tools from the course.
* **Implement** a production-ready data solution using Docker, Terraform, vector databases, feature stores, and RAG pipelines with proper orchestration.
* **Evaluate** the solution's performance, cost, reliability, and compliance using industry metrics, production readiness frameworks, and data governance standards.

---

## Session Breakdown

| Segment | Topic | Duration (minutes) |
| :--- | :--- | :--- |
| **Introduction** | Review of Course Concepts & Project Goals | 15 |
| **Planning** | Scoping the Problem & Selecting Architecture | 15 |
| **Practical Lab** | **Lab: Data Platform Capstone** (Implementation Phase) | 60 |
| **Evaluation** | Frameworks for Performance, Cost, and Production | 20 |
| **Conclusion** | Wrap-Up and Preparation for Final Presentation | 10 |
| **Total** | | **120 minutes** |

---

## 1. Workshop Overview

In this workshop, learners will review all content that has been covered and work on their capstone project. The capstone project is focused on designing and delivering an end-to-end data platform using the tools covered throughout the course.

This is not just a coding exercise; it is an integration challenge. You will combine the three pillars of this specialization:

1. **AI-Powered Data Products:** Vector databases for semantic search and RAG pipelines for intelligent Q&A.
2. **ML Infrastructure:** Feature stores for model serving with real-time and batch features.
3. **Production Engineering:** Containerization with Docker, infrastructure as code with Terraform, and observability with monitoring and security.

---

## 2. Project Scoping & Planning

**Learning objective:** Design an end-to-end data platform by defining a real-world business problem, selecting appropriate architecture patterns, and outlining integration of tools from the course.

Before writing code, we must define the "Why" and the "How."

### The "DataMart" Scenario

For this workshop, we will focus on a unified business case: **The DataMart Intelligent Platform**.

* **The Problem:** DataMart (e-commerce, 10M+ users) faces three critical challenges:
  1. Customer support is overwhelmed with 100K inquiries/day (80% repetitive questions)
  2. ML models take 3-5 days to deploy and suffer from training-serving skew
  3. Infrastructure is managed manually, causing inconsistencies and $2.4M/year in wasted resources

* **The Goal:** Build a production-grade data platform that provides:
  1. AI-powered support bot (RAG) to answer customer questions 24/7
  2. Real-time recommendation engine with feature store for consistent ML serving
  3. Automated infrastructure provisioning and comprehensive monitoring

### Tool Selection

We will utilize the stack we have built over the last 6 modules:

| Component | Task | Tool/Framework | Module |
| :--- | :--- | :--- | :--- |
| **Vector Search** | Semantic search for support docs | **ChromaDB** | 9 |
| **RAG** | Answer customer questions | **LangChain** | 10 |
| **Feature Store** | ML feature management | **Feast** | 11 |
| **Containers** | Package applications | **Docker** | 12 |
| **Infrastructure** | Provision cloud resources | **Terraform** | 13 |
| **Observability** | Monitor and secure | **Prometheus + Grafana** | 14 |

---

## 3. Architecture Design

A successful data platform requires a clear data flow and component interaction. We will build a system where multiple services work together seamlessly.

### The Workflow

```
User Request (Web/Mobile/API)
    ↓
API Gateway (FastAPI)
    ↓
┌─────────────┬─────────────┬─────────────┐
│             │             │             │
│ Support Bot │ Recommend.  │ Analytics   │
│   (RAG)     │  (ML+Feast) │  Dashboard  │
│             │             │             │
└─────┬───────┴──────┬──────┴──────┬──────┘
      ↓              ↓             ↓
┌───────────┐  ┌──────────┐  ┌──────────┐
│ ChromaDB  │  │  Feast   │  │ Postgres │
│ (Vectors) │  │(Features)│  │(Analytics)│
└───────────┘  └──────────┘  └──────────┘
      │              │             │
      └──────────────┴─────────────┘
                    ↓
      ┌────────────────────────────┐
      │ Infrastructure (Terraform) │
      │ Containers (Docker)        │
      │ Monitoring (Prometheus)    │
      └────────────────────────────┘
```

**Component Interaction:**

1. **Support Bot (RAG):** User question → LangChain routes to ChromaDB → Retrieves relevant docs → LLM generates answer with sources
2. **Recommendations:** User request (user_id) → Feast retrieves features (real-time + batch) → ML model predicts → Returns top products
3. **Infrastructure:** All services run in Docker containers → Provisioned by Terraform → Monitored by Prometheus/Grafana

---

## 4. Lab: Data Platform Capstone – End-to-End Solution

**Learning objective:** Implement a production-ready data solution using Docker, Terraform, vector databases, feature stores, and RAG pipelines with proper orchestration.

In this lab, you will implement the core components of the DataMart Platform.

### Part A: RAG-Powered Support Bot (Modules 9-10)

We will begin by building the question-answering system using vector search and LangChain.

**Key Steps:**

1. **Prepare Knowledge Base:** Load support documents (return policy, shipping info, payment methods).
2. **Create Embeddings:** Use OpenAI/HuggingFace embeddings to vectorize documents.
3. **Store in ChromaDB:** Persist embeddings in vector database with metadata.
4. **Build RAG Chain:** Create LangChain RetrievalQA chain with custom prompts.
5. **Test System:** Query "What is your return policy?" and verify sources.

**Expected Output:**
```
Question: "What is your return policy?"
Answer: "DataMart accepts returns within 30 days of purchase for a full refund..."
Sources: [Document 1: Return Policy, Document 3: Refund Process]
Latency: 1.8 seconds
```

### Part B: Feature Store for ML (Module 11)

Once the RAG system is working, we add the recommendation engine powered by Feast.

**Key Steps:**

1. **Define Feature Repository:** Create Feast entities (user_id, product_id) and feature views.
2. **Register Features:** Define batch features (purchase_history) and real-time features (last_5_clicks).
3. **Materialize Features:** Load historical data into offline store and materialize to online store.
4. **Retrieve for Inference:** Get fresh features for user_id and pass to ML model.
5. **Validate Consistency:** Ensure training features match serving features.

**Expected Output:**
```
User ID: 12345
Features Retrieved:
  - purchase_count_7d: 3
  - avg_order_value: 45.67
  - last_product_viewed: "smartphone-case"
  - favorite_category: "electronics"

Recommendation: [Product A, Product B, Product C]
Freshness: 2 minutes
```

### Part C: Containerization (Module 12)

Now we package everything into Docker containers for consistent deployment.

**Key Steps:**

1. **Write Dockerfiles:** Create optimized Dockerfiles for RAG service and feature pipeline.
2. **Build Images:** Build with proper layer caching and security (non-root user).
3. **Create Docker Compose:** Define multi-container setup (API, ChromaDB, Redis, Postgres, Prometheus).
4. **Test Locally:** Start all services with `docker-compose up` and verify communication.
5. **Push to Registry:** Tag and push images to container registry (ECR/Docker Hub).

**Expected Output:**
```
$ docker-compose up -d
Creating network "datamart_default"
Creating datamart_postgres_1    ... done
Creating datamart_redis_1       ... done
Creating datamart_rag-service_1 ... done
Creating datamart_prometheus_1  ... done

$ curl http://localhost:8000/ask -d '{"question": "shipping time?"}'
{"answer": "Orders ship within 24 hours...", "sources": [...]}
```

### Part D: Infrastructure as Code (Module 13)

With containers ready, we provision the cloud infrastructure using Terraform.

**Key Steps:**

1. **Define Resources:** Create Terraform configs for S3 (data lake), RDS (analytics), ECS (containers).
2. **Configure State:** Set up remote state in S3 with DynamoDB locking.
3. **Create Modules:** Build reusable modules for data-lake, database, compute.
4. **Apply Infrastructure:** Run `terraform apply` to provision all resources.
5. **Output Endpoints:** Export database endpoints, S3 bucket names for application config.

**Expected Output:**
```
$ terraform apply
Plan: 15 to add, 0 to change, 0 to destroy

Outputs:
  data_lake_bucket = "datamart-data-lake-prod"
  rds_endpoint = "datamart-db.abc123.us-east-1.rds.amazonaws.com"
  ecs_cluster = "datamart-prod"

Infrastructure provisioned in 8 minutes.
```

### Part E: Monitoring & Security (Module 14)

Finally, we add observability and security controls to make the platform production-ready.

**Key Steps:**

1. **Instrument Code:** Add Prometheus metrics (request count, latency, error rate).
2. **Configure Prometheus:** Set up scraping of application metrics.
3. **Build Grafana Dashboards:** Create dashboards for RAG performance, feature freshness, infrastructure health.
4. **Set Up Alerts:** Configure CloudWatch/Prometheus alerts for high error rates, latency spikes.
5. **Implement Security:** Add IAM roles (least privilege), encrypt data (S3, RDS), enable audit logging.

**Expected Output:**
```
Grafana Dashboard shows:
  - RAG Request Rate: 150 req/min
  - RAG Latency p95: 1.9 seconds
  - Error Rate: 0.3%
  - Feature Freshness: 3 minutes
  - Container Health: 100%

CloudWatch Alarms:
  ✅ Error rate < 5%
  ✅ Latency < 3 seconds
  ⚠️  Feature lag > 10 minutes (warning)
```

---

## 5. Evaluation & Production Readiness

**Learning objective:** Evaluate the solution's performance, cost, reliability, and compliance using industry metrics, production readiness frameworks, and data governance standards.

Building the platform is only half the battle. You must now evaluate it for production deployment.

### Performance Metrics

**RAG Pipeline:**
* **Answer Relevance:** Does the answer address the question? (Target: 4.5/5 human rating)
* **Faithfulness:** Is the answer grounded in documents? (Target: >95% traceable)
* **Context Precision:** Are retrieved docs relevant? (Target: Precision@3 >80%)
* **Latency:** Response time (Target: p95 <2 seconds)

**Feature Store:**
* **Freshness:** How recent are features? (Target: <5 minutes for real-time)
* **Training-Serving Consistency:** Same features in training and serving? (Target: 100% match)

**Infrastructure:**
* **Uptime:** System availability (Target: 99.9% = 43 min/month downtime)
* **Container Health:** Healthy containers (Target: 100%)

### Cost Estimation

Calculate monthly operating costs for production:

| Resource | Specification | Monthly Cost |
| :--- | :--- | :--- |
| ECS Fargate (RAG) | 2 vCPU, 4GB RAM | $73 |
| ChromaDB (EC2) | t3.medium | $35 |
| Redis (ElastiCache) | cache.t3.small | $50 |
| RDS PostgreSQL | db.t3.medium | $146 |
| S3 Data Lake | 1 TB storage | $23 |
| OpenAI API | 100K tokens/day | $300 |
| Monitoring | CloudWatch + Prometheus | $20 |
| **Total** | | **~$650/month** |

**Business Value:**
* Support bot handles 60% of tickets = **$120K/year** savings
* Recommendations increase conversion 15% = **$500K/year** revenue
* **ROI: 77x** (monthly value $51K vs cost $650)

### Reliability Assessment

**Single Points of Failure:**
* RDS: ✅ Multi-AZ enabled
* Redis: ✅ Replication configured
* ChromaDB: ⚠️ Single instance (recommend clustering)
* ECS: ✅ Auto-scaling enabled

**Disaster Recovery:**
* RDS backup: 7-day retention ✅
* S3 versioning: Enabled ✅
* RTO (Recovery Time Objective): 4 hours
* RPO (Recovery Point Objective): 24 hours

### Security & Compliance

**Security Controls:**
* Authentication: ✅ API key for RAG service
* Authorization: ✅ IAM roles with least privilege
* Encryption at rest: ✅ S3, RDS encrypted
* Encryption in transit: ✅ TLS everywhere
* Secrets management: ✅ AWS Secrets Manager
* Network isolation: ✅ Private subnets, security groups
* Audit logging: ✅ CloudTrail enabled

**Compliance Gaps:**
* ⚠️ PII detection not implemented
* ⚠️ GDPR data retention policies undefined
* ⚠️ Pen testing not conducted

### Ethical & Responsible AI

**Discussion:**
Review your DataMart Platform. Identify one potential **security risk** (e.g., prompt injection in RAG) and one **ethical risk** (e.g., bias in recommendations). How would you mitigate these in a production environment?

**Common Risks:**
1. **Hallucination:** RAG bot invents policies that don't exist
   * *Mitigation:* Faithfulness scoring, always cite sources
2. **Prompt Injection:** User tricks bot into ignoring knowledge base
   * *Mitigation:* Input sanitization, content filtering
3. **Bias:** Model recommends expensive products only to high-income users
   * *Mitigation:* Fairness metrics, diversity in recommendations
4. **Data Leakage:** Model trained on PII, leaks in responses
   * *Mitigation:* PII detection/masking, differential privacy

---

## 6. Wrap-Up and Next Steps

**Instructor Notes:**
1. Review the requirements for the final presentation.
2. Ensure every student has a working GitHub repository for their capstone.
3. Confirm all services are containerized and can run via Docker Compose.

**Next Steps:**
* Finalize your implementation (RAG + Feature Store + Infrastructure).
* Test end-to-end in Docker Compose locally.
* (Optional but impressive) Deploy to cloud using Terraform.
* Prepare your slide deck explaining the problem, architecture, implementation, and results.
* **Final Presentation:** You will demo your solution in the next session (20 minutes)!

### Final Presentation Requirements

Your presentation should cover:

1. **Problem Statement** (3 min): Business problem, users, pain points
2. **Architecture** (5 min): High-level diagram, component breakdown, technology choices
3. **Implementation** (7 min): Live demo or video (RAG answering questions, feature retrieval, monitoring dashboard)
4. **Production Readiness** (3 min): Performance metrics, cost analysis, security considerations
5. **Q&A** (2 min)

### Deliverables

Submit before final presentation:

1. **GitHub Repository:** Code, Docker Compose, Terraform configs, README
2. **Documentation:** Architecture diagram, API docs, deployment guide, runbook
3. **Presentation Deck:** 10-15 slides (PDF format)

### Evaluation Criteria

| Criteria | Weight | Description |
| :--- | :--- | :--- |
| **Technical Integration** | 20% | Successfully integrates 4+ modules |
| **Production Quality** | 20% | Containerized, monitored, secure |
| **Business Value** | 20% | Solves real problem, quantified impact |
| **Documentation** | 20% | Clear README, architecture, runbook |
| **Presentation** | 20% | Clear communication, engaging demo |

---

## Resources
* [LangChain RAG Tutorial](https://python.langchain.com/docs/use_cases/question_answering/)
* [Feast Quick Start](https://docs.feast.dev/getting-started/quickstart)
* [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
* [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
* [RAG with LangChain + ChromaDB](https://github.com/langchain-ai/langchain/tree/master/templates/rag-chroma)
* [Feast Feature Store Examples](https://github.com/feast-dev/feast-workshop)
* [Terraform Data Platform](https://github.com/terraform-aws-modules/terraform-aws-data-lake)
* [AWS Security Best Practices](https://docs.aws.amazon.com/security/)
* [OWASP Top 10 for LLMs](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
* [Google SRE Book - Production Readiness](https://sre.google/sre-book/evolving-sre-engagement-model/)
* [12 Factor App](https://12factor.net/)
