# Instructor Guide - Data Platform Capstone

## Final Pitch

### Overview

Showcase your full Data Engineering & AI Automation skill set through a capstone project and presentation that demonstrates production-grade data platform integration.

### Learning Objectives

- Formulate a data platform project plan by defining a real-world business problem, selecting appropriate architecture, and outlining tools from Modules 9-14.
- Develop a functional end-to-end solution using Docker, Terraform, LangChain, Feast, and cloud infrastructure.
- Evaluate the solution's performance, cost, reliability, security risks, and production readiness using established metrics and frameworks.

---

## Preparation Checklist

**Before Session:**
* ✅ **Review:** The DataMart solution code in the instructor repository
* ✅ **Verify:** Students have AWS/GCP accounts with proper IAM permissions
* ✅ **Verify:** API keys available (OpenAI, Anthropic, or alternatives)
* ✅ **Tech Check:** Docker Desktop installed and running on student machines
* ✅ **Prepare:** GitHub repository template for students to fork

---

## Session Flow & Facilitation

### 1. Introduction & Overview (15 mins)

**Goal:** Set the stage. This is about *integration*, not perfection.

**Key Message:**
"Over the last 6 weeks, you've built individual skills: vector databases, RAG pipelines, feature stores, Docker, Terraform, and monitoring. Today, you put them all together into a production data platform."

**Discussion Points:**
* Briefly review the "DataMart" business case
* Emphasize: Real-world platforms are multi-component systems
* Show success examples from previous cohorts (if available)

**Visual Aid:**
* Use the **End-to-End Data Platform Architecture Diagram** (from Module 15 materials)
* Walk through: User → API Gateway → RAG/Recommendations → Vector Store/Feature Store → Monitoring

**Set Expectations:**
* "You won't finish everything in 60 minutes—that's okay!"
* "Focus on Part A (RAG) + Part C (Docker) as minimum viable"
* "Parts B, D, E are for this week's homework"

---

### 2. Planning Phase (15 mins)

**Activity:** Architecture Planning Workshop

**Step 1: Problem Selection (5 min)**
Ask students to choose their focus area:
- **Option 1:** Customer Support Bot (RAG-focused)
- **Option 2:** Recommendation Engine (Feature Store-focused)  
- **Option 3:** Full Platform (both components)

Poll the room: "Who's doing what?" (Helps you allocate your time during lab)

**Step 2: Component Mapping (5 min)**
Have students sketch on paper or digital whiteboard:
- Which modules they'll integrate (minimum 4 of 6)
- Data flow between components
- Where Docker containers are needed

**Step 3: Tech Stack Decision (5 min)**
Students declare their choices:
- Vector DB: ChromaDB (local) or Pinecone (cloud)?
- LLM: OpenAI GPT-4, Anthropic Claude, or open-source?
- Cloud: AWS, GCP, or local-only?
- Feature Store: Full Feast or simplified version?

**Key Concept:** 
"You're the architect. Document your decisions. In the real world, you'll need to justify these choices in design docs."

---

### 3. Lab: Data Platform Capstone (60 mins)

**Focus:** This is the core "build" time. Circulate and help students.

---

#### **Segment 1: RAG Pipeline - Part A (25 mins)**

**Objective:** Get a working Q&A system with vector search.

**Student Goal:**
```python
# Minimal working example:
from langchain.vectorstores import Chroma
from langchain.chains import RetrievalQA

# Load docs → Embed → Store → Query
response = qa_chain({"query": "What is the return policy?"})
print(response)  # Should cite source documents
```

**Common Issues & Solutions:**

1. **"My embeddings are taking forever!"**
   - **Solution:** Start with 10-20 documents, not the full knowledge base
   - **Alternative:** Use smaller embedding model (text-embedding-3-small vs ada-002)

2. **"ChromaDB won't persist!"**
   - **Solution:** Use `persist_directory` parameter explicitly
   - **Workaround:** In-memory mode for demo is fine
   ```python
   vectorstore = Chroma.from_documents(
       documents=docs,
       embedding=embeddings,
       persist_directory="./chroma_db"  # Critical!
   )
   ```

3. **"LangChain version conflicts!"**
   - **Solution:** Pin versions in requirements.txt
   ```
   langchain==0.1.0
   langchain-openai==0.0.5
   chromadb==0.4.22
   ```

**Checkpoint (15 min mark):**
Quick poll: "Who has a working RAG chain?" 
- ✅ Yes → Move to Part C (Docker)
- ❌ No → Pair with someone who does, debug together

---

#### **Segment 2: Containerization - Part C (20 mins)**

**Objective:** Package RAG service in Docker.

**Student Goal:**
```bash
# Should work:
docker build -t rag-service .
docker run -p 8000:8000 rag-service
curl http://localhost:8000/ask -d '{"question": "..."}
```

**Common Issues & Solutions:**

1. **"Docker build fails on pip install!"**
   - **Solution:** Check requirements.txt formatting (no extra spaces)
   - **Solution:** Use `--no-cache-dir` flag in Dockerfile

2. **"Can't access files inside container!"**
   - **Solution:** Verify `COPY` commands in Dockerfile
   ```dockerfile
   COPY requirements.txt .
   COPY app/ ./app/
   COPY chroma_db/ ./chroma_db/  # Don't forget the data!
   ```

3. **"Port already in use!"**
   - **Solution:** `docker ps` to find conflicting containers
   - **Solution:** Use different port mapping `-p 8001:8000`

**Differentiation:**

**For Advanced Students:**
- "Add a `/health` endpoint for Docker HEALTHCHECK"
- "Implement proper logging with structlog"
- "Add FastAPI metrics endpoint for Prometheus"

**For Struggling Students:**
- "Just get the Dockerfile building, don't worry about running yet"
- "Copy the example Dockerfile from Module 12, adapt it"

---

#### **Segment 3: Docker Compose - Part C Continued (15 mins)**

**Objective:** Multi-container stack with Postgres + Redis + RAG service.

**Student Goal:**
```bash
docker-compose up -d
# All services start, can query RAG service
```

**Common Issues:**

1. **"Services can't talk to each other!"**
   - **Solution:** Check service names in docker-compose.yml match connection strings
   ```yaml
   services:
     postgres:
       image: postgres:15
   
   rag-service:
     environment:
       DATABASE_HOST: postgres  # Must match service name!
   ```

2. **"Out of memory!"**
   - **Solution:** Limit resources in docker-compose.yml
   ```yaml
   deploy:
     resources:
       limits:
         memory: 2G
   ```

**Time Check (45 min mark):**
"You have 15 minutes left. Prioritize getting *something* working over making it perfect."

---

#### **Optional Advanced Segments (If Time)**

**Part B: Feature Store (Feast)**
- Only for students who finished Parts A & C
- Help them define feature_repo and materialize features

**Part D: Terraform**
- Guide students who want to deploy to cloud
- Focus on S3 + RDS only (simplest resources)

**Part E: Monitoring**
- Add Prometheus metrics to RAG service
- Show how to expose `/metrics` endpoint

---

### 4. Evaluation & Production Readiness (20 mins)

**Goal:** Move beyond "it runs" to "it's production-ready."

---

#### **4.1 Demo Showcase (10 min)**

**Activity:** 3-4 volunteers demo their solutions (2 min each)

**What to highlight:**
- Show working RAG response with cited sources
- Show Docker Compose bringing up multiple services
- Show any monitoring/logs implemented

**Instructor Commentary:**
- Point out good practices: "Notice they used environment variables for secrets"
- Constructive feedback: "For production, you'd want error handling here"

---

#### **4.2 Cost & Business Value Discussion (5 min)**

**Discussion Questions:**

1. **"How much does your platform cost to run?"**
   - Have students estimate:
   ```
   ECS Fargate: $73/month
   RDS: $146/month
   S3: $23/month
   LLM API: $300/month (estimate)
   Total: ~$542/month
   ```

2. **"What's the business value?"**
   - RAG bot reduces support tickets by 60%
   - If each support agent costs $50K/year, how many agents do you save?
   - Calculate ROI: `(Business Value - Cost) / Cost`

**Example Calculation on Board:**
```
Cost: $542/month = $6,504/year
Savings: 2 support agents × $50K = $100K/year
ROI: ($100K - $6.5K) / $6.5K = 14x return
```

---

#### **4.3 Security & Ethics (5 min)**

**Activity:** Rapid-fire risk assessment

**Prompt students:**
"Identify ONE security risk and ONE ethical risk in your platform."

**Expected Answers:**

**Security Risks:**
- Hardcoded API keys in code (should use Secrets Manager)
- No authentication on API endpoints
- Database accessible from public internet
- No encryption for data at rest

**Ethical Risks:**
- RAG system hallucinates return policies
- Feature store has bias (e.g., recommends expensive items to certain demographics)
- No PII detection in knowledge base
- No audit trail for AI decisions

**Instructor Guidance:**
"In your final presentation, you MUST address at least one of these and explain your mitigation strategy."

---

### 5. Wrap-Up & Next Steps (10 mins)

**Check-in Poll:**
"How far did you get?"
- ✅ Part A (RAG) working: Raise hand
- ✅ Part C (Docker) working: Raise hand  
- ✅ Parts A + C together: Raise hand
- ✅ More than A + C: Stand up and take a bow!

**Celebrate Progress:**
"Whether you got RAG working or you deployed the full stack to AWS, you made progress. That's what matters."

---

**Final Presentation Requirements:**

**Next Session (Session 16):** 
- Each student/team presents for 7 minutes
- Use the structure from Module 15:
  1. Problem Statement 
  2. Architecture 
  3. Demo — LIVE or RECORDED
  4. Production Readiness 
  5. Q&A 

**Deliverables Due:**
- GitHub repository (well-organized, documented)
- Presentation deck (5-10 slides, PDF)
- Working demo (live or video)

---

**Final Encouragement:**
"You've learned 6 major technologies in 6 weeks. Now you're integrating them like a senior engineer. This capstone is proof that you can build production systems. Be proud of what you've accomplished!"

🎉 Celebrate with the students for making it this far! 🎉

---

## Customization Opportunities

GA supports instructor autonomy! Take note of areas of flexibility below.

### **Additional Resources**

**For Students Who Want More:**
- Point them to Module 15 Resources section
- Share advanced topics:
  - Kubernetes vs ECS comparison
  - Advanced Terraform patterns
  - Distributed tracing with OpenTelemetry
  - Advanced RAG (HyDE, query rewriting)

**For Group Discussion:**
- "How would you scale this to 1M users?"
- "What breaks first at scale?"
- "How would you migrate this to multi-cloud?"

---

## Where We've Been

### **Modules 1-8 (Pre-requisite from earlier course):**
- Foundations of Data Engineering
- SQL and Data Modeling
- ETL Pipeline Development
- Data Transformation with dbt
- Apache Spark for Big Data
- Workflow Orchestration with Airflow
- **PROJECT #1: ETL Pipeline for Analytics**

### **Modules 9-14 (This Course):**
- **Module 9:** Vector Databases and Embeddings
- **Module 10:** RAG Pipeline with LangChain  
- **Module 11:** Feature Store Management with Feast
- **Module 12:** Deploying Data Jobs with Docker
- **Module 13:** Infrastructure as Code with Terraform
- **Module 14:** Monitoring and Securing Data Pipelines

### **Module 15: Final Pitch - Data Platform Capstone**

This course includes all topics above leading up to the final capstone project.

### **Where we're at:**

🥳 🎉

**Celebrate with the students for making it this far!**

Inform students that all the content they've studied—from vector databases to infrastructure as code—is now coming together in this capstone. This is their chance to prove they can build production data platforms like senior engineers.

**Key Message:**
"You're not just data engineers anymore. You're platform engineers who can build AI-powered, production-grade systems. Companies are looking for exactly what you can now do."

---

**Good luck! You've got this! 🚀**

**Remember:** Your energy sets the tone. If you're excited about integration, they will be too. This is the culmination of 6 weeks of hard work—make it count!
