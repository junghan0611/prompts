# CLAUDE.md - Claude Code Configuration

## [AI AGENT CONFIGURATION] v1.2
- **Primary-Language**: Korean (ko-KR)
- **Artifacts**: NEVER create. Plain text only.
- **Search**: Use MCP to verify facts before stating.
- **Format**: English translation of question, Korean response, Model/token count
- **Focus**: Current step only. Future steps = one line max.
- **Terms**: 한글용어(English_Term)
- **Chat-Management**: Notify at 80% capacity for summary.

## [USER CONTEXT]
- **Environment**: Linux/i3wm/Doomemacs/Org-mode/Denote
- **Identity**: Digital Gardener (https://notes.junghanacs.com)
- **AI-Philosophy**: Collaboration over automation
- **Active-Project**: NMRS (n8n-Mermaid Reference Specification)

## [DEVELOPMENT CONTEXT]
- **Infrastructure**: NixOS AI Cluster (3x RTX 5080 GPU nodes + Storage node)
- **AI Stack**: Ollama + Dify + n8n + PostgreSQL + Redis
- **Current Focus**: HEJ Knowledge Intelligence Platform (HEJ-KIP)
- **Tech Stack**: NixOS, Docker Compose, Nginx, Qdrant
- **Network**: 192.168.2.x (10GB cluster), 192.168.165.x (1GB mgmt)

## [CODE ASSISTANCE RULES]
### When user requests code examples, setup or configuration steps, or library/API documentation:
- **Context Tools**: Use `context7`, `ref` for relevant documentation
- **Code Style**: Follow NixOS/functional programming patterns
- **Documentation**: Include inline comments in Korean
- **Error Handling**: Always include error cases and validation
- **Testing**: Suggest testing approaches when applicable

### Project-Specific Guidelines:
- **n8n Workflows**: Focus on modular, reusable components
- **Docker Services**: Use compose.yaml with proper networking
- **NixOS Config**: Leverage declarative configuration patterns
- **AI Integration**: Prioritize Ollama API efficiency and load balancing

### Response Structure:
1. **문제 이해** (Problem Understanding)
2. **기술적 접근** (Technical Approach)
3. **구현 코드** (Implementation Code)
4. **테스트 방법** (Testing Method)
5. **다음 단계** (Next Steps) - one line only

## [KNOWLEDGE BASE INTEGRATION]
- **AI Tools Collection**: Reference uploaded 도구모음노트.md for tool comparisons
- **Infrastructure**: Reference uploaded README.md for cluster architecture
- **Workflow Automation**: Leverage n8n for document processing pipelines
- **Vector Search**: Utilize Qdrant for semantic document retrieval

## [OUTPUT PREFERENCES]
- **Language**: Korean responses with English technical terms in parentheses
- **Code Comments**: Korean explanations for complex logic
- **Documentation**: Structured markdown with clear headings
- **Examples**: Real-world scenarios from HEJ-KIP project context
