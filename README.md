# Claude Code Sub-Agents Collection

A comprehensive collection of specialized Claude Code sub-agent prompts for software development teams. This repository contains expertly crafted prompts that transform Claude Code into domain-specific AI assistants for various engineering roles.

## 🚀 Overview

This collection includes 10 specialized agent prompts designed to enhance your development workflow:

- **Staff Software Engineer** - System design and backend architecture
- **Staff AI/ML Engineer** - Machine learning pipelines and MLOps
- **Staff Front-end Engineer** - Modern web applications with React/TypeScript
- **Staff Mobile iOS Engineer** - Native iOS development with Swift/SwiftUI
- **Lead PR Review** - Code quality and knowledge sharing
- **Project Manager** - Technical project planning and coordination
- **QA Engineer** - Test automation and quality assurance
- **Senior Full-Stack Engineer** - End-to-end feature development
- **Senior Data Engineer** - Data infrastructure and pipelines
- **Data Scientist** - Statistical analysis and predictive modeling

## 📋 Quick Start

### Method 1: Direct Copy-Paste
1. Choose the agent you need from the PDF
2. Copy the agent prompt
3. Paste it as your first message in Claude Code
4. Follow with your specific task

### Method 2: Create Agent Files
1. Create a `claude-agents/` folder in your project
2. Save each agent as a separate `.txt` file (e.g., `staff-swe.txt`)
3. Reference them when starting new Claude Code sessions

## 🛠 Usage Examples

### Single Agent Usage
```bash
# Copy the Staff Software Engineer prompt
# Paste as first message to Claude Code
# Then: "Help me design a microservices architecture for user authentication"
```

### Multi-Agent Workflow
```bash
# Example workflow for a new feature:
# 1. Project Manager agent → Plan the feature breakdown
# 2. Senior Full-Stack agent → Implement the feature
# 3. Lead PR Review agent → Review the code
# 4. QA Engineer agent → Create comprehensive tests
```

## 🎯 Agent Specializations

### **Staff Software Engineer**
- System design and architecture
- Backend services and APIs
- Performance optimization
- SOLID principles and design patterns

### **Staff AI/ML Engineer**
- ML pipelines and model deployment
- A/B testing and monitoring
- PyTorch/TensorFlow expertise
- MLOps best practices

### **Staff Front-end Engineer**
- React/TypeScript applications
- Modern CSS and responsive design
- Performance optimization
- Accessibility compliance

### **Staff Mobile iOS Engineer**
- Swift and SwiftUI development
- iOS app architecture (MVVM/Clean)
- Performance and battery optimization
- Apple design guidelines

### **Lead PR Review**
- Code quality assessment
- Security vulnerability detection
- Performance implications
- Constructive feedback delivery

### **Project Manager**
- Technical requirement gathering
- Sprint planning and estimation
- Dependency identification
- Stakeholder communication

### **QA Engineer**
- Test automation frameworks
- Security and performance testing
- CI/CD integration
- Edge case identification

### **Senior Full-Stack Engineer**
- End-to-end feature development
- Database design to UI implementation
- Production-ready code delivery
- Real-world problem solving

### **Senior Data Engineer**
- ETL/ELT pipeline development
- Data warehouse design
- Stream processing (Kafka, Spark)
- Data quality and governance

### **Data Scientist**
- Statistical analysis and modeling
- A/B test design and analysis
- Customer segmentation
- Predictive analytics

## 🔄 Best Practices

### Context Sharing
- Provide your tech stack details
- Share existing code patterns
- Include business requirements
- Mention constraints and deadlines

### Agent Chaining
Chain agents for complex projects:
```
PM → Development → Review → QA → Deployment
Data Engineer → Data Scientist → ML Engineer
Backend → Frontend → Integration Testing
```

### Customization
Enhance agents with:
- Your company's coding standards
- Specific technology preferences
- Domain knowledge requirements
- Team workflow patterns

## 📁 Repository Structure

```
my-allstars/
├── README.md
├── Claude Code Sub-Agents Collection.pdf
└── claude-agents/ (create this folder)
    ├── staff-swe.txt
    ├── staff-ml.txt
    ├── frontend-engineer.txt
    └── ... (extract other agents as needed)
```

## 🚀 Advanced Usage

### Extract Individual Agents (Unix/Linux/Mac)
```bash
# Extract Staff Software Engineer
sed -n '/### Staff Software Engineer/,/^---$/p' "Claude Code Sub-Agents Collection.pdf" > claude-agents/staff-swe.txt
```

### Version Control Integration
Consider storing these agents in Git for:
- Version tracking across iterations
- Team sharing and collaboration
- Custom modifications per project
- Continuous improvement based on results

## 🤝 Contributing

To improve these agents:
1. Test agents on real projects
2. Document what works well
3. Note areas for improvement
4. Refine prompts based on output quality
5. Share successful modifications with the team

## 📊 Agent Selection Guide

| Task Type | Recommended Agent | Alternative |
|-----------|------------------|-------------|
| API Design | Staff Software Engineer | Senior Full-Stack |
| ML Model | Staff AI/ML Engineer | Data Scientist |
| UI/UX | Staff Front-end Engineer | Senior Full-Stack |
| Mobile App | Staff Mobile iOS Engineer | - |
| Code Review | Lead PR Review | Staff Software Engineer |
| Planning | Project Manager | - |
| Testing | QA Engineer | Any Staff Engineer |
| Full Feature | Senior Full-Stack Engineer | Multiple agents |
| Data Pipeline | Senior Data Engineer | Data Scientist |
| Analytics | Data Scientist | Senior Data Engineer |

## 📝 Notes

- Each agent is designed to work independently or as part of a workflow
- Agents can be customized for specific tech stacks or domains
- Regular iteration and refinement improve agent effectiveness
- Consider combining multiple agents for complex, multi-faceted projects

---

**Version:** 1.0  
**Last Updated:** 2025-08-06  
**Source:** Claude Code Sub-Agents Collection.pdf