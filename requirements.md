# Requirements Document: AI-Powered Government Scheme Navigator

## 1. Project Overview

**Project Name:** Sarkari Saathi (Government Scheme Navigator)

**Purpose:** An intelligent assistant that helps Indian citizens discover and understand government welfare schemes they are eligible for, using conversational AI in regional languages.

**Vision:** Bridge the information gap between government welfare schemes and citizens, especially in rural and underserved communities, through accessible AI-powered assistance.

---

## 2. Functional Requirements

### 2.1 Multi-Language Support (FR-001)
- **Priority:** Critical
- **Description:** Support conversational interface in 7 Indian languages
- **Languages:** Hindi, English, Tamil, Telugu, Marathi, Bengali, Gujarati
- **Acceptance Criteria:**
  - User can select preferred language at onboarding
  - All UI elements, responses, and scheme information displayed in selected language
  - Language can be changed mid-session without data loss
  - Consistent translation quality across all languages

### 2.2 Natural Language Understanding (FR-002)
- **Priority:** Critical
- **Description:** Process user queries about personal situation in natural conversational format
- **Capabilities:**
  - Extract user profile information (income, location, family status, occupation, age, gender, caste category)
  - Handle incomplete information gracefully with follow-up questions
  - Understand context across multi-turn conversations
  - Support colloquial language and regional dialects
- **Acceptance Criteria:**
  - 85%+ accuracy in intent recognition
  - Correctly extract 90%+ of user profile attributes from conversation
  - Handle ambiguous queries with clarifying questions

### 2.3 Eligibility Matching Engine (FR-003)
- **Priority:** Critical
- **Description:** Match user profile against scheme eligibility criteria
- **Features:**
  - Real-time matching against 500+ central and state schemes
  - Multi-criteria evaluation (income, age, gender, location, occupation, caste, disability status)
  - Ranking of schemes by relevance score
  - Partial match identification (schemes user is close to qualifying for)
- **Acceptance Criteria:**
  - Return all eligible schemes with 95%+ accuracy
  - Results ranked by relevance within 3 seconds
  - Include explanation of why each scheme matches

### 2.4 Voice Input/Output (FR-004)
- **Priority:** High
- **Description:** Enable voice-based interaction for low-literacy users
- **Features:**
  - Voice input in all 7 supported languages
  - Natural-sounding text-to-speech output
  - Noise cancellation for rural environments
  - Option to replay responses
- **Acceptance Criteria:**
  - Voice recognition accuracy >80% in supported languages
  - Text-to-speech output sounds natural and clear
  - Works with device microphone and speaker

### 2.5 WhatsApp Bot Integration (FR-005)
- **Priority:** High
- **Description:** Provide scheme discovery through WhatsApp for accessibility
- **Features:**
  - Text and voice message support
  - Interactive button-based menus
  - Scheme recommendations via chat
  - Share scheme details as formatted messages
- **Acceptance Criteria:**
  - Responds to WhatsApp messages within 5 seconds
  - Supports all core features available in web/mobile app
  - Works on 2G/3G networks

### 2.6 Scheme Recommendation System (FR-006)
- **Priority:** Critical
- **Description:** Provide personalized scheme recommendations
- **Features:**
  - Top 5 most relevant schemes highlighted
  - Categorization by scheme type (education, health, housing, employment, agriculture, etc.)
  - Filter and sort options (by benefit amount, application deadline, popularity)
  - "Similar schemes" suggestions
- **Acceptance Criteria:**
  - Recommendations personalized to user profile
  - Results include scheme name, brief description, benefit amount, and eligibility summary
  - Users can drill down for detailed information

### 2.7 Scheme Simplification (FR-007)
- **Priority:** High
- **Description:** Translate complex government documents into simple language
- **Features:**
  - Plain language summaries of scheme objectives
  - Key benefits highlighted in bullet points
  - Eligibility criteria in simple terms
  - Important dates and deadlines clearly stated
- **Acceptance Criteria:**
  - Summaries readable at 6th-grade level
  - All jargon explained or replaced with common terms
  - Available in user's preferred language

### 2.8 Application Guidance (FR-008)
- **Priority:** High
- **Description:** Step-by-step instructions for applying to schemes
- **Features:**
  - Sequential application steps with clear descriptions
  - Links to official application portals
  - Offline vs online application process guidance
  - Contact information for helplines and offices
  - Expected timeline for application processing
- **Acceptance Criteria:**
  - Complete application workflow documented for each scheme
  - Instructions updated when scheme processes change
  - Links verified and functional

### 2.9 Document Checklist (FR-009)
- **Priority:** High
- **Description:** Generate required documents list for each scheme
- **Features:**
  - Personalized checklist based on user profile
  - Document format specifications (original/photocopy, attestation requirements)
  - Alternative document options where applicable
  - Downloadable/printable checklist
- **Acceptance Criteria:**
  - Checklist includes all mandatory documents
  - Clear indication of which documents user likely already has
  - Available in user's preferred language

### 2.10 Bookmark and Tracking (FR-010)
- **Priority:** Medium
- **Description:** Allow users to save and track schemes
- **Features:**
  - Bookmark schemes for later review
  - Mark schemes as "applied", "in progress", or "received"
  - Set reminders for application deadlines
  - View history of searched schemes
- **Acceptance Criteria:**
  - Bookmarks persist across sessions
  - Users can organize bookmarks into folders/categories
  - Reminder notifications sent 7 days and 1 day before deadlines

---

## 3. Non-Functional Requirements

### 3.1 Performance (NFR-001)
- **Response Time:** <3 seconds for scheme query results
- **Voice Processing:** <2 seconds for speech-to-text conversion
- **Page Load Time:** <2 seconds on 3G networks
- **API Response Time:** <500ms for 95th percentile requests

### 3.2 Scalability (NFR-002)
- **Concurrent Users:** Support 10,000+ simultaneous users
- **Daily Active Users:** Scale to 100,000+ DAU
- **Database:** Handle 1000+ schemes with complex eligibility criteria
- **Auto-scaling:** Automatic resource scaling during peak hours

### 3.3 Network Resilience (NFR-003)
- **Low Bandwidth:** Functional on 2G/3G networks (64-384 kbps)
- **Optimized Payload:** API responses <50KB compressed
- **Progressive Loading:** Critical content loads first
- **Retry Logic:** Automatic retry with exponential backoff

### 3.4 Availability (NFR-004)
- **Uptime:** 99.5% availability (max 3.6 hours downtime/month)
- **Disaster Recovery:** RPO <1 hour, RTO <4 hours
- **Multi-Region:** Deployment across multiple AWS regions
- **Health Monitoring:** Real-time health checks and alerts

### 3.5 Security & Privacy (NFR-005)
- **Data Privacy:** No storage of personally identifiable information (PII)
- **Encryption:** Data encrypted in transit (TLS 1.3) and at rest (AES-256)
- **Session Management:** Secure session tokens with 30-minute expiry
- **Compliance:** GDPR-like privacy standards, IT Act 2000 compliance
- **Audit Logging:** All data access logged for security audits
- **Anonymous Usage:** Users can access without registration

### 3.6 Accessibility (NFR-006)
- **Standards:** WCAG 2.1 Level AA compliance
- **Screen Readers:** Full compatibility with JAWS, NVDA, TalkBack
- **Keyboard Navigation:** Complete functionality without mouse
- **Color Contrast:** Minimum 4.5:1 contrast ratio
- **Font Scaling:** Support up to 200% text zoom
- **Alternative Text:** All images and icons have descriptive alt text

### 3.7 Usability (NFR-007)
- **Mobile-First:** Optimized for mobile devices (320px+ width)
- **Responsive Design:** Adapts to all screen sizes
- **Intuitive UI:** First-time users can find schemes within 2 minutes
- **Minimal Steps:** Maximum 5 interactions to get scheme recommendations
- **Error Handling:** Clear, actionable error messages in user's language

### 3.8 Offline Capability (NFR-008)
- **Saved Schemes:** View bookmarked schemes offline
- **Document Checklists:** Access downloaded checklists without internet
- **Progressive Web App:** Install as PWA for offline access
- **Sync:** Automatic sync when connection restored

---

## 4. AWS Services Architecture

### 4.1 AI/ML Services
- **Amazon Bedrock (Claude):** Conversational AI, NLU, scheme explanation generation
- **Amazon Translate:** Multi-language translation for 7 Indian languages
- **Amazon Polly:** Text-to-speech in regional languages
- **Amazon Transcribe:** Speech-to-text for voice input

### 4.2 Compute & Backend
- **AWS Lambda:** Serverless functions for API endpoints, eligibility matching, data processing
- **Amazon API Gateway:** REST API management, WhatsApp webhook integration
- **AWS Step Functions:** Orchestrate multi-step application guidance workflows

### 4.3 Data Storage
- **Amazon DynamoDB:** Scheme database, user sessions, bookmarks
- **Amazon S3:** Scheme documents, images, static assets
- **Amazon ElastiCache:** Caching layer for frequently accessed schemes

### 4.4 Integration & Messaging
- **Amazon SNS:** Push notifications for reminders
- **Amazon SQS:** Asynchronous processing queue
- **Amazon EventBridge:** Event-driven architecture for scheme updates

### 4.5 Monitoring & Operations
- **Amazon CloudWatch:** Logging, metrics, alarms
- **AWS X-Ray:** Distributed tracing for performance optimization
- **AWS CloudTrail:** Audit logging for compliance

### 4.6 Frontend & Deployment
- **AWS Amplify:** Mobile and web app hosting, CI/CD
- **Amazon CloudFront:** CDN for global content delivery
- **AWS WAF:** Web application firewall for security

---

## 5. Target Users

### 5.1 Primary Users: Rural Citizens
- **Demographics:** Age 18-60, limited digital literacy, primary language not English
- **Needs:** Simple interface, voice support, vernacular language, offline access
- **Access Method:** Mobile phones (Android), WhatsApp, voice calls
- **Pain Points:** Unaware of schemes, complex application processes, language barriers

### 5.2 Secondary Users: Urban Citizens
- **Demographics:** Age 25-55, moderate to high digital literacy
- **Needs:** Quick discovery, detailed information, application tracking
- **Access Method:** Mobile apps, web browsers
- **Pain Points:** Information overload, time constraints, scattered information sources

### 5.3 Tertiary Users: NGO Workers
- **Demographics:** Social workers, community organizers
- **Needs:** Bulk scheme discovery for multiple beneficiaries, printable resources
- **Access Method:** Web browsers, mobile apps
- **Use Case:** Assisting communities in scheme enrollment

### 5.4 Tertiary Users: Government Helpline Operators
- **Demographics:** Government employees at helpdesks
- **Needs:** Fast accurate information, multi-user support, reporting
- **Access Method:** Desktop web browsers
- **Use Case:** Answering citizen queries about schemes

---

## 6. Success Metrics

### 6.1 User Engagement
- **Metric:** Number of successful scheme matches per user session
- **Target:** Average 3+ relevant schemes per session
- **Measurement:** Analytics tracking via CloudWatch

### 6.2 User Satisfaction
- **Metric:** User satisfaction rating
- **Target:** 4.0+ out of 5.0
- **Measurement:** Post-interaction survey (optional)

### 6.3 Conversion Rate
- **Metric:** Scheme application completion rate
- **Target:** 30%+ of users who bookmark schemes report applying
- **Measurement:** User-reported status updates

### 6.4 Language Adoption
- **Metric:** Language-wise adoption metrics
- **Target:** 60%+ usage in non-English languages
- **Measurement:** Language selection analytics

### 6.5 Time Efficiency
- **Metric:** Average time to find relevant schemes
- **Target:** <2 minutes from conversation start to recommendations
- **Measurement:** Session duration analytics

### 6.6 Technical Performance
- **Metric:** System response time, uptime, error rate
- **Target:** <3s response, 99.5% uptime, <1% error rate
- **Measurement:** CloudWatch metrics and alarms

---

## 7. Data Sources

### 7.1 Central Government Schemes
- **Source:** MyScheme.gov.in API/scraping
- **Update Frequency:** Weekly
- **Schemes Covered:** 200+ central schemes
- **Data Points:** Eligibility, benefits, application process, documents

### 7.2 State Government Portals
- **Sources:** Individual state welfare department websites
- **Update Frequency:** Bi-weekly
- **States Covered:** All 28 states and 8 union territories
- **Data Points:** State-specific schemes, regional eligibility variations

### 7.3 District-Level Information
- **Sources:** District administration websites, RTI data
- **Update Frequency:** Monthly
- **Coverage:** District-specific schemes and local variations
- **Data Points:** Local office contacts, application centers

### 7.4 Eligibility Criteria Matrices
- **Source:** Official scheme documents, government gazettes
- **Format:** Structured JSON with conditional logic
- **Maintenance:** Manual curation and validation
- **Version Control:** Track changes to eligibility criteria over time

---

## 8. Constraints & Assumptions

### 8.1 Constraints
- Budget limitations for AWS service usage
- Dependency on third-party data sources (government portals)
- Limited control over scheme data accuracy and timeliness
- WhatsApp Business API rate limits and costs
- Regional language NLP model availability and accuracy

### 8.2 Assumptions
- Users have access to smartphones or feature phones with internet
- Government scheme data is publicly accessible
- AWS services remain available in required regions
- Users consent to anonymous usage analytics
- Internet penetration continues to improve in rural areas

---

## 9. Out of Scope (Phase 1)

- Direct application submission through the platform
- Payment processing for scheme fees
- Document upload and verification
- Real-time application status tracking from government systems
- Video tutorials for scheme applications
- Community forums or peer support
- Integration with Aadhaar or other government identity systems
- Scheme comparison tools
- Financial planning based on scheme benefits

---

## 10. Future Enhancements (Phase 2+)

- AI-powered document verification and upload assistance
- Integration with DigiLocker for document management
- Predictive analytics for scheme eligibility based on life events
- Chatbot for government officials to update scheme information
- Analytics dashboard for government to track scheme awareness
- Regional language expansion (Kannada, Malayalam, Odia, Punjabi, Assamese)
- SMS-based interface for feature phone users
- Scheme impact tracking and success stories
- Personalized scheme alerts based on user profile changes

---

## 11. Compliance & Legal

### 11.1 Data Protection
- Comply with Information Technology Act, 2000
- Follow Digital Personal Data Protection Act, 2023 guidelines
- Implement data minimization principles
- Provide clear privacy policy in all supported languages

### 11.2 Accessibility
- Comply with Rights of Persons with Disabilities Act, 2016
- Follow GIGW (Government of India Guidelines for Websites)
- Ensure WCAG 2.1 Level AA compliance

### 11.3 Content Accuracy
- Disclaimer that information is for guidance only
- Direct users to official sources for final verification
- Regular audits of scheme information accuracy
- Clear attribution of data sources

---

## 12. Risks & Mitigation

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Inaccurate scheme data | High | Medium | Automated validation, manual review, user feedback loop |
| Poor NLP accuracy in regional languages | High | Medium | Continuous model training, fallback to structured forms |
| High AWS costs | Medium | Medium | Cost monitoring, optimization, reserved capacity |
| Low user adoption | High | Low | User testing, iterative design, community partnerships |
| Data source unavailability | Medium | Medium | Multiple data sources, caching, graceful degradation |
| Privacy concerns | High | Low | Transparent privacy policy, no PII storage, security audits |
| Scalability issues during peak | Medium | Low | Auto-scaling, load testing, performance monitoring |

---

## 13. Development Phases

### Phase 1: MVP (Months 1-3)
- Core conversational AI in Hindi and English
- Basic eligibility matching for top 50 central schemes
- Web application with mobile-responsive design
- Voice input/output in Hindi and English
- Scheme recommendations and basic information

### Phase 2: Scale (Months 4-6)
- Add 5 regional languages (Tamil, Telugu, Marathi, Bengali, Gujarati)
- Expand to 200+ central schemes
- WhatsApp bot integration
- Bookmark and tracking features
- Application guidance and document checklists

### Phase 3: Enhance (Months 7-9)
- State government schemes integration (500+ total schemes)
- Offline capability via PWA
- Advanced filtering and search
- NGO and helpline operator features
- Performance optimization for 2G/3G

### Phase 4: Optimize (Months 10-12)
- Analytics and reporting dashboard
- User feedback integration
- Continuous model improvement
- Accessibility enhancements
- Scale to 100,000+ DAU

---

## 14. Acceptance Criteria

The system will be considered complete when:

1. All 10 functional requirements are implemented and tested
2. All 8 non-functional requirements meet specified targets
3. System supports all 7 specified languages
4. Successfully handles 10,000 concurrent users in load testing
5. Achieves 95%+ accuracy in eligibility matching
6. Response time <3 seconds for 95% of queries
7. WCAG 2.1 Level AA compliance verified by audit
8. Security and privacy review completed
9. User acceptance testing with 100+ users across demographics shows 4+ satisfaction rating
10. Documentation complete (user guides, API docs, admin guides)

---

## 15. Glossary

- **Scheme:** Government welfare program providing benefits to eligible citizens
- **Eligibility Criteria:** Conditions that must be met to qualify for a scheme
- **NLU:** Natural Language Understanding - AI's ability to comprehend human language
- **PWA:** Progressive Web App - web application that works offline
- **WCAG:** Web Content Accessibility Guidelines - international accessibility standards
- **DAU:** Daily Active Users - unique users per day
- **RPO:** Recovery Point Objective - maximum acceptable data loss
- **RTO:** Recovery Time Objective - maximum acceptable downtime
- **PII:** Personally Identifiable Information - data that identifies individuals

---

**Document Version:** 1.0  
**Last Updated:** February 15, 2026  
**Owner:** Sarkari Saathi Development Team  
**Status:** Draft for Review
