# System Design Document: Sarkari Saathi

**Version:** 1.0 | **Date:** February 15, 2026 | **Status:** Design Review

---

## 1. Executive Summary

AI-powered conversational assistant helping Indian citizens discover government welfare schemes using Amazon Bedrock (Claude), supporting 7 regional languages via WhatsApp, web, and mobile channels.

**Design Principles:** Serverless-first, privacy-by-design, mobile-first, event-driven, multi-language

---

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│              USER INTERFACE LAYER                            │
│  WhatsApp Bot | Web PWA | Mobile App | Voice IVR            │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│              API GATEWAY LAYER                               │
│  Amazon API Gateway (REST + WebSocket)                      │
│  Auth | Rate Limiting | Request Transformation             │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│           APPLICATION LOGIC LAYER (Lambda)                   │
│  Conversation Manager | Eligibility Engine                  │
│  Language Processor | Voice Processor                       │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                 AI/ML LAYER                                  │
│  Bedrock (Claude) | Translate | Polly | Transcribe          │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                  DATA LAYER                                  │
│  DynamoDB | S3 | ElastiCache | EventBridge                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Component Design

### 3.1 User Interface Layer

#### WhatsApp Bot (Primary Channel)
- **Tech:** WhatsApp Business API + Twilio
- **Features:** Text/voice messages, interactive buttons, media sharing
- **Endpoint:** `/api/v1/whatsapp/webhook`
- **Session:** 24-hour timeout

#### Progressive Web App
- **Tech:** React.js + AWS Amplify
- **Features:** Offline mode, push notifications, responsive (320px+)
- **Pages:** Chat, Search, Details, Bookmarks, Settings

#### Mobile Apps
- **Tech:** React Native + AWS Amplify
- **Native:** Voice recording, push notifications, biometric auth, deep linking

#### Voice IVR
- **Tech:** Amazon Connect + Lambda
- **Flow:** Language selection → Voice input → AI processing → Voice response

### 3.2 API Gateway

**REST Endpoints:**
```
POST   /api/v1/chat/message
GET    /api/v1/chat/history
POST   /api/v1/schemes/search
GET    /api/v1/schemes/{id}
POST   /api/v1/bookmarks
GET    /api/v1/bookmarks
DELETE /api/v1/bookmarks/{id}
POST   /api/v1/feedback
POST   /api/v1/whatsapp/webhook
POST   /api/v1/voice/transcribe
POST   /api/v1/voice/synthesize
```

**WebSocket:** `wss://api.sarkari-saathi.gov.in/chat`

**Security:** CORS, API keys, IAM auth, rate limiting (100 req/min)

### 3.3 Application Logic Layer

#### Conversation Manager Lambda
- **Runtime:** Python 3.11 | **Memory:** 512 MB | **Timeout:** 30s
- **Responsibilities:**
  - Session management (create, retrieve, update)
  - Route requests to services
  - Maintain conversation context
  - Integrate with Bedrock for NLU

**Session Structure:**
```json
{
  "session_id": "uuid",
  "language": "hi",
  "user_profile": {
    "age": 35, "gender": "female", "state": "Maharashtra",
    "income": 150000, "occupation": "farmer"
  },
  "conversation_history": [
    {"role": "user", "content": "मुझे योजना चाहिए"},
    {"role": "assistant", "content": "आपकी उम्र क्या है?"}
  ]
}
```

#### Eligibility Engine Lambda
- **Runtime:** Python 3.11 | **Memory:** 1024 MB | **Timeout:** 15s
- **Algorithm:**
  1. Query active schemes from DynamoDB
  2. Filter by mandatory criteria
  3. Calculate relevance score (benefit 30%, urgency 20%, popularity 10%, match 40%)
  4. Rank and return top 10

**Eligibility Criteria Schema:**
```json
{
  "scheme_id": "PM-KISAN-2024",
  "eligibility_criteria": {
    "mandatory": [
      {"field": "occupation", "operator": "equals", "value": "farmer"},
      {"field": "land_holding", "operator": "less_than", "value": 2}
    ],
    "exclusions": [
      {"field": "income", "operator": "greater_than", "value": 200000}
    ]
  }
}
```

#### Language Processor Lambda
- **Runtime:** Python 3.11 | **Memory:** 512 MB | **Timeout:** 10s
- **Operations:** Language detection, Amazon Translate integration, caching
- **Languages:** en, hi, ta, te, mr, bn, gu

#### Voice Processor Lambda
- **Runtime:** Python 3.11 | **Memory:** 1024 MB | **Timeout:** 60s
- **Speech-to-Text:** Amazon Transcribe with audio optimization
- **Text-to-Speech:** Amazon Polly (neural voices) with S3 storage

---

## 4. AI/ML Layer

### 4.1 Amazon Bedrock (Claude 3 Sonnet)

**Model ID:** `anthropic.claude-3-sonnet-20240229-v1:0`

**Why Claude 3 Sonnet?**
- Superior multi-language understanding
- 200K token context window
- Function calling support
- Cost-effective with low latency (<2s)

### 4.2 Prompt Engineering

**System Prompt:**
```
You are Sarkari Saathi, an AI assistant helping Indian citizens discover 
government welfare schemes.

Role: Ask clarifying questions to understand user's situation
Extract: age, gender, income, location, occupation, family status
Guidelines: Ask ONE question at a time, use simple language, be empathetic

Current context: {context}
User profile: {user_profile}
Language: {language}
```

**Function Calling:**
```json
{
  "name": "extract_user_profile",
  "parameters": {
    "age": "integer",
    "gender": "enum[male,female,other]",
    "income": "integer",
    "state": "string",
    "occupation": "string",
    "caste_category": "enum[General,OBC,SC,ST]"
  }
}
```

### 4.3 RAG Implementation

```python
def generate_response_with_rag(user_query, user_profile):
    # 1. Retrieve relevant schemes
    schemes = eligibility_engine.match_schemes(user_profile)
    
    # 2. Format for LLM context
    scheme_context = format_schemes(schemes[:5])
    
    # 3. Build prompt with RAG
    prompt = f"""
    User Query: {user_query}
    User Profile: {user_profile}
    Relevant Schemes: {scheme_context}
    
    Explain which schemes they're eligible for and why.
    """
    
    # 4. Call Bedrock
    return bedrock_client.invoke_model(prompt)
```

---

## 5. Data Layer

### 5.1 DynamoDB Tables

#### Schemes Table
- **PK:** `scheme_id` | **GSI:** `state-index`
```json
{
  "scheme_id": "PM-KISAN-2024",
  "name": {"en": "PM-KISAN", "hi": "पीएम-किसान"},
  "category": "agriculture",
  "level": "central",
  "state": "ALL",
  "eligibility_criteria": {...},
  "benefits": {"amount": 6000, "frequency": "annual"},
  "documents_required": ["aadhaar", "land_records"],
  "application_process": {"online_url": "...", "steps": [...]},
  "status": "active"
}
```

#### Sessions Table
- **PK:** `session_id` | **TTL:** 24 hours
```json
{
  "session_id": "uuid",
  "user_profile": {...},
  "conversation_history": [...],
  "language": "hi",
  "created_at": "timestamp",
  "ttl": "timestamp+24h"
}
```

#### Bookmarks Table
- **PK:** `user_id` | **SK:** `scheme_id`
```json
{
  "user_id": "anonymous-uuid",
  "scheme_id": "PM-KISAN-2024",
  "status": "applied",
  "reminder_date": "2024-12-15",
  "created_at": "timestamp"
}
```

#### Feedback Table
- **PK:** `feedback_id`
```json
{
  "feedback_id": "uuid",
  "session_id": "uuid",
  "rating": 5,
  "comments": "Very helpful",
  "language": "hi",
  "created_at": "timestamp"
}
```

### 5.2 Amazon S3 Buckets

**sarkari-saathi-documents:**
- Scheme PDFs, application forms
- Lifecycle: Transition to IA after 90 days

**sarkari-saathi-audio:**
- Voice recordings, TTS audio files
- Lifecycle: Delete after 7 days

**sarkari-saathi-static:**
- Web app assets, images
- CloudFront distribution

### 5.3 ElastiCache (Redis)

**Use Cases:**
- Session caching (TTL: 30 min)
- Frequently accessed schemes (TTL: 1 hour)
- Translation cache (TTL: 24 hours)
- API response cache (TTL: 5 min)

**Configuration:**
- Node type: cache.t3.medium
- Cluster mode: Enabled (3 shards)
- Replicas: 2 per shard

---

## 6. Detailed Workflows

### 6.1 WhatsApp Voice Query Flow

```
┌─────┐                                                    ┌──────────┐
│User │                                                    │WhatsApp  │
└──┬──┘                                                    └────┬─────┘
   │ 1. Send voice: "मुझे सरकारी योजना चाहिए"                 │
   │────────────────────────────────────────────────────────>│
   │                                                          │
   │                                          ┌───────────────▼────┐
   │                                          │API Gateway         │
   │                                          │/whatsapp/webhook   │
   │                                          └───────┬────────────┘
   │                                                  │
   │                                          ┌───────▼────────────┐
   │                                          │Voice Processor     │
   │                                          │- Download audio    │
   │                                          │- Transcribe (Hindi)│
   │                                          └───────┬────────────┘
   │                                                  │
   │                                          ┌───────▼────────────┐
   │                                          │Conversation Manager│
   │                                          │- Get/create session│
   │                                          │- Call Bedrock      │
   │                                          └───────┬────────────┘
   │                                                  │
   │                                          ┌───────▼────────────┐
   │                                          │Bedrock (Claude)    │
   │                                          │Intent: scheme_query│
   │                                          │Action: ask_details │
   │                                          └───────┬────────────┘
   │                                                  │
   │                                          ┌───────▼────────────┐
   │                                          │Language Processor  │
   │                                          │Generate Hindi resp │
   │                                          └───────┬────────────┘
   │                                                  │
   │                                          ┌───────▼────────────┐
   │                                          │Voice Processor     │
   │                                          │- Polly TTS         │
   │                                          │- Upload to S3      │
   │                                          └───────┬────────────┘
   │                                                  │
   │ 2. Receive voice: "आपकी उम्र क्या है?"          │
   │<────────────────────────────────────────────────┤
   │                                                  │
   │ 3. Reply: "35 साल"                              │
   │─────────────────────────────────────────────────>│
   │                                                  │
   │                                          [Repeat cycle]
   │                                                  │
   │ 4. Final response with scheme recommendations   │
   │<────────────────────────────────────────────────┤
```

### 6.2 Web Chat Scheme Discovery Flow

```
User → Web App → API Gateway → Conversation Manager
                                       ↓
                              Bedrock (extract profile)
                                       ↓
                              Eligibility Engine
                                       ↓
                              DynamoDB (query schemes)
                                       ↓
                              Bedrock (generate explanation)
                                       ↓
                              Language Processor (translate)
                                       ↓
User ← Web App ← API Gateway ← Response with schemes
```

**Step-by-Step:**
1. User types: "నేను విధవరాలు, నాకు ఏమి సహాయం లభిస్తుంది?" (Telugu)
2. API Gateway routes to Conversation Manager
3. Bedrock identifies: user is widow, needs scheme info
4. Asks follow-up: state, age, children, income
5. User provides: Andhra Pradesh, 45, 2 children, ₹50,000/year
6. Eligibility Engine queries DynamoDB with criteria
7. Returns: Widow Pension, PM Cares for Children, Housing schemes
8. Bedrock generates personalized explanation in Telugu
9. Response includes: scheme names, benefits, eligibility match, application steps
10. User can click for full details, documents, bookmark

---

## 7. Technical Design Decisions

### 7.1 Why Amazon Bedrock (Claude)?
- **Multi-language:** Superior understanding of Indian languages
- **Context:** 200K tokens for long conversations
- **Reasoning:** Explains complex eligibility simply
- **Function calling:** Structured data extraction
- **Cost:** $3/M input tokens, $15/M output tokens

### 7.2 Why DynamoDB?
- **Performance:** Single-digit ms latency
- **Scalability:** Auto-scales to millions of requests
- **Flexibility:** Schema-less for varied scheme structures
- **Cost:** Pay-per-request pricing
- **Global:** Multi-region replication

### 7.3 Why Serverless (Lambda)?
- **Cost:** Pay only for execution time
- **Scalability:** Auto-scales 0 to 10,000+ concurrent
- **Maintenance:** No server management
- **Integration:** Native AWS service integration
- **Cold start:** <1s with provisioned concurrency

### 7.4 Why WhatsApp Primary?
- **Reach:** 500M+ users in India
- **Accessibility:** Works on 2G/3G networks
- **Familiarity:** No app install required
- **Voice:** Native voice message support
- **Trust:** Widely used and trusted platform

---

## 8. Security & Privacy

### 8.1 Data Handling
- **No PII storage:** User data deleted after 24 hours
- **Encryption in transit:** TLS 1.3
- **Encryption at rest:** AES-256 (DynamoDB, S3)
- **Session isolation:** Unique session IDs, no cross-session data
- **Anonymous usage:** No registration required

### 8.2 Access Control
- **API Gateway:** AWS IAM authentication
- **Rate limiting:** 100 req/min per IP, 1000 req/hour per session
- **DDoS protection:** AWS Shield Standard
- **WAF rules:** SQL injection, XSS protection
- **Secrets:** AWS Secrets Manager for API keys

### 8.3 Compliance
- **IT Act 2000:** Data protection compliance
- **DPDP Act 2023:** Digital Personal Data Protection
- **WCAG 2.1 AA:** Accessibility standards
- **Audit logging:** CloudWatch Logs (90-day retention)

### 8.4 Privacy Architecture

```
User Input → Anonymization → Processing → Response
                ↓
         Session ID only
         (no PII stored)
                ↓
         Auto-delete 24h
```

---

## 9. Scalability Design

### 9.1 Auto-Scaling Configuration

**Lambda:**
- Reserved concurrency: 100 per function
- Provisioned concurrency: 10 (warm instances)
- Max concurrency: 1000 per function

**DynamoDB:**
- On-demand capacity mode
- Auto-scales to workload
- Burst capacity: 3000 RCU/WCU

**ElastiCache:**
- 3 shards with 2 replicas each
- Auto-failover enabled
- Scale up to 6 shards if needed

**API Gateway:**
- Default limit: 10,000 req/s
- Burst: 5,000 req
- Request throttling per client

### 9.2 Load Distribution

**CloudFront:**
- Edge locations: 400+ globally
- Cache static assets (TTL: 24 hours)
- Compress responses (gzip, brotli)

**Multi-Region:**
- Primary: ap-south-1 (Mumbai)
- Secondary: ap-southeast-1 (Singapore)
- Route 53 latency-based routing

### 9.3 Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| API response time | <500ms (p95) | CloudWatch |
| Scheme query | <3s | X-Ray |
| Voice transcription | <2s | Custom metric |
| Page load (3G) | <2s | RUM |
| Concurrent users | 10,000+ | Load test |
| Uptime | 99.5% | CloudWatch |

---

## 10. Monitoring & Observability

### 10.1 CloudWatch Dashboards

**Operational Dashboard:**
- API request count and latency
- Lambda invocations and errors
- DynamoDB throttles and consumed capacity
- Bedrock token usage and costs
- Error rates by service

**Business Dashboard:**
- Active sessions
- Schemes searched
- Language distribution
- User satisfaction ratings
- Conversion funnel (search → bookmark → apply)

### 10.2 Alarms

**Critical:**
- API error rate >1% (5 min)
- Lambda errors >10 (1 min)
- DynamoDB throttles >0 (1 min)
- Bedrock latency >5s (5 min)

**Warning:**
- API latency >1s (10 min)
- Cost exceeds budget (daily)
- Cache hit rate <80% (30 min)

### 10.3 Distributed Tracing

**AWS X-Ray:**
- Trace all API requests end-to-end
- Identify bottlenecks
- Service map visualization
- Latency analysis by component

**Custom Segments:**
- Bedrock API calls
- DynamoDB queries
- External API calls (WhatsApp, Translate)

### 10.4 Logging Strategy

**CloudWatch Logs:**
- API Gateway: All requests (7-day retention)
- Lambda: Error logs (30-day retention)
- Application: Structured JSON logs (90-day retention)

**Log Insights Queries:**
```sql
-- Top error messages
fields @timestamp, @message
| filter @message like /ERROR/
| stats count() by @message
| sort count desc

-- Slow API calls
fields @timestamp, duration, endpoint
| filter duration > 3000
| sort duration desc
```

---

## 11. Deployment Architecture

### 11.1 CI/CD Pipeline

```
GitHub → CodePipeline → CodeBuild → Deploy
  ↓
  └─> Trigger on: main branch push, PR merge
      ↓
      └─> Build: Run tests, lint, security scan
          ↓
          └─> Deploy: Dev → Staging → Production
```

**Stages:**
1. **Source:** GitHub webhook trigger
2. **Build:** CodeBuild (run tests, build artifacts)
3. **Deploy Dev:** Auto-deploy to dev environment
4. **Test:** Integration tests, smoke tests
5. **Deploy Staging:** Manual approval
6. **Deploy Prod:** Manual approval + blue/green deployment

### 11.2 Infrastructure as Code

**AWS CDK (TypeScript):**
```typescript
// Stack structure
- NetworkStack (VPC, subnets)
- DataStack (DynamoDB, S3, ElastiCache)
- ComputeStack (Lambda functions)
- APIStack (API Gateway, routes)
- AIStack (Bedrock, Translate, Polly)
- MonitoringStack (CloudWatch, X-Ray)
```

**Environments:**
- **Dev:** Single region, minimal resources
- **Staging:** Production-like, reduced capacity
- **Production:** Multi-region, full capacity

### 11.3 Deployment Strategy

**Blue/Green Deployment:**
1. Deploy new version (green)
2. Run smoke tests
3. Route 10% traffic to green
4. Monitor for 30 minutes
5. Route 50% traffic
6. Monitor for 30 minutes
7. Route 100% traffic
8. Keep blue for 24 hours (rollback capability)

**Rollback Plan:**
- Automated rollback if error rate >2%
- Manual rollback via CodePipeline
- Database migrations: backward compatible

---

## 12. Cost Estimation

### 12.1 Monthly Cost Breakdown (10,000 DAU)

**Compute:**
- Lambda: 50M invocations × $0.20/M = $10
- Lambda duration: 100K GB-seconds × $0.0000166667 = $1.67

**AI/ML:**
- Bedrock: 100M tokens × $3/M input + 20M × $15/M output = $600
- Translate: 10M characters × $15/M = $150
- Polly: 5M characters × $4/M = $20
- Transcribe: 10K minutes × $0.024/min = $240

**Data:**
- DynamoDB: 100M reads × $0.25/M + 20M writes × $1.25/M = $50
- S3: 100 GB storage × $0.023/GB + 1M requests × $0.0004/K = $2.70
- ElastiCache: 1 × cache.t3.medium × $0.068/hour × 730 = $50

**Network:**
- API Gateway: 50M requests × $3.50/M = $175
- CloudFront: 500 GB transfer × $0.085/GB = $42.50
- Data transfer: 200 GB × $0.09/GB = $18

**Total: ~$1,360/month** (10K DAU) or **$0.0045/user/day**

### 12.2 Cost Optimization

- Cache frequently accessed schemes (reduce DynamoDB reads by 60%)
- Compress API responses (reduce data transfer by 70%)
- Use Bedrock batch processing (reduce token costs by 20%)
- Reserved capacity for Lambda (save 30% on compute)
- S3 Intelligent-Tiering (save 40% on storage)

**Optimized: ~$900/month**

---

## 13. Testing Strategy

### 13.1 Unit Tests
- Lambda function logic
- Eligibility matching algorithm
- Language processing utilities
- Coverage target: 80%

### 13.2 Integration Tests
- API endpoint workflows
- Bedrock integration
- DynamoDB operations
- WhatsApp webhook handling

### 13.3 End-to-End Tests
- Complete user journeys
- Multi-language conversations
- Voice input/output flow
- Bookmark and tracking features

### 13.4 Load Tests
- **Tool:** Artillery, Locust
- **Scenarios:**
  - 1,000 concurrent users
  - 10,000 requests/minute
  - Sustained load for 1 hour
- **Metrics:** Response time, error rate, throughput

### 13.5 Security Tests
- OWASP Top 10 vulnerabilities
- API authentication bypass attempts
- Rate limiting validation
- Data encryption verification

---

## 14. Disaster Recovery

### 14.1 Backup Strategy

**DynamoDB:**
- Point-in-time recovery (35 days)
- Daily backups to S3
- Cross-region replication

**S3:**
- Versioning enabled
- Cross-region replication
- Lifecycle policies

**Configuration:**
- Infrastructure code in Git
- Secrets in AWS Secrets Manager (replicated)

### 14.2 Recovery Objectives

- **RPO (Recovery Point Objective):** <1 hour
- **RTO (Recovery Time Objective):** <4 hours

### 14.3 Failover Plan

**Scenario: Primary region (Mumbai) failure**

1. Route 53 health check detects failure (30 seconds)
2. Automatic DNS failover to Singapore region (60 seconds)
3. Lambda functions auto-deploy in secondary region (5 minutes)
4. DynamoDB global tables sync (real-time)
5. S3 cross-region replication (15 minutes)
6. Full service restoration (10 minutes)

**Total RTO: ~20 minutes**

---

## 15. Future Enhancements

### Phase 2 (Months 4-6)
- Document upload and OCR verification
- DigiLocker integration
- Scheme comparison tool
- Community forums

### Phase 3 (Months 7-9)
- Predictive scheme recommendations (ML)
- Real-time application status tracking
- Video tutorials
- Aadhaar integration

### Phase 4 (Months 10-12)
- Government admin dashboard
- Analytics and reporting
- Additional languages (Kannada, Malayalam, Odia)
- SMS-based interface

---

## 16. Appendix

### 16.1 Technology Stack Summary

| Layer | Technology |
|-------|-----------|
| Frontend | React.js, React Native |
| API | Amazon API Gateway |
| Compute | AWS Lambda (Python 3.11) |
| AI/ML | Bedrock (Claude 3 Sonnet), Translate, Polly, Transcribe |
| Database | DynamoDB |
| Storage | Amazon S3 |
| Cache | ElastiCache (Redis) |
| CDN | CloudFront |
| Monitoring | CloudWatch, X-Ray |
| IaC | AWS CDK (TypeScript) |
| CI/CD | CodePipeline, CodeBuild |

### 16.2 API Response Format

**Success Response:**
```json
{
  "status": "success",
  "data": {
    "schemes": [...],
    "session_id": "uuid"
  },
  "metadata": {
    "timestamp": "2026-02-15T20:00:00Z",
    "language": "hi"
  }
}
```

**Error Response:**
```json
{
  "status": "error",
  "error": {
    "code": "INVALID_INPUT",
    "message": "Age must be between 0 and 120",
    "details": {...}
  },
  "metadata": {
    "timestamp": "2026-02-15T20:00:00Z",
    "request_id": "uuid"
  }
}
```

### 16.3 Glossary

- **DAU:** Daily Active Users
- **NLU:** Natural Language Understanding
- **RAG:** Retrieval Augmented Generation
- **TTS:** Text-to-Speech
- **STT:** Speech-to-Text
- **PWA:** Progressive Web App
- **IVR:** Interactive Voice Response
- **CDN:** Content Delivery Network
- **IaC:** Infrastructure as Code

---

**Document Owner:** Sarkari Saathi Architecture Team  
**Review Cycle:** Quarterly  
**Next Review:** May 15, 2026
