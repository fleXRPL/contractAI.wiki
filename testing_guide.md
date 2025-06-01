# ContractAI Testing Guide

_Comprehensive guide to testing ContractAI platform components and features_

## Overview

This guide outlines the testing strategy, methodologies, and procedures for ensuring the quality and reliability of the ContractAI platform. It covers all testing levels from unit testing to end-to-end testing, including performance and security testing.

## Testing Strategy

### 1. Testing Levels

#### Test Pyramid

```yaml
# Testing Distribution
- Unit Tests (60%)
  - Individual components
  - Functions and methods
  - Isolated functionality

- Integration Tests (25%)
  - Component interactions
  - Service integration
  - API endpoints

- End-to-End Tests (10%)
  - User workflows
  - System integration
  - Real-world scenarios

- Performance & Security (5%)
  - Load testing
  - Security scanning
  - Penetration testing
```

#### Coverage Requirements

- Unit Tests: >90% code coverage
- Integration Tests: >80% API coverage
- End-to-End Tests: Critical path coverage
- Performance Tests: All major workflows

### 2. Testing Environments

#### Environment Setup

```yaml
# Environment Configuration
environments:
  - name: "local"
    purpose: "Development"
    features:
      - Hot reloading
      - Debug tools
      - Local services

  - name: "ci"
    purpose: "Continuous Integration"
    features:
      - Automated testing
      - Code coverage
      - Performance metrics

  - name: "staging"
    purpose: "Pre-production"
    features:
      - Production-like data
      - Load testing
      - Security scanning

  - name: "production"
    purpose: "Live environment"
    features:
      - Monitoring
      - A/B testing
      - Canary deployments
```

## Unit Testing

### 1. Test Structure

#### Test Organization

```python
# tests/unit/test_agent.py
import pytest
from contractai.agents import Agent

class TestAgent:
    @pytest.fixture
    def agent(self):
        return Agent(
            name="test-agent",
            capabilities=["monitoring"]
        )

    def test_agent_initialization(self, agent):
        assert agent.name == "test-agent"
        assert "monitoring" in agent.capabilities

    def test_agent_health_check(self, agent):
        health = agent.check_health()
        assert health.status == "healthy"
        assert health.components["monitoring"] == "active"
```

#### Test Categories

1. **Component Tests**

   - Agent functionality
   - Knowledge base operations
   - Action execution
   - Monitoring systems

2. **Utility Tests**
   - Helper functions
   - Data processing
   - Format validation
   - Error handling

### 2. Testing Guidelines

#### Best Practices

- Use descriptive test names
- Follow AAA pattern (Arrange, Act, Assert)
- Mock external dependencies
- Use appropriate fixtures
- Maintain test isolation

#### Example Implementation

```python
# tests/unit/test_knowledge_base.py
import pytest
from unittest.mock import Mock, patch
from contractai.knowledge import KnowledgeBase

class TestKnowledgeBase:
    @pytest.fixture
    def mock_aws_client(self):
        with patch("boto3.client") as mock:
            yield mock

    def test_query_knowledge(self, mock_aws_client):
        # Arrange
        kb = KnowledgeBase(aws_client=mock_aws_client)
        mock_aws_client.query.return_value = {
            "results": [{"content": "test content"}]
        }

        # Act
        results = kb.query("test query")

        # Assert
        assert len(results) == 1
        assert results[0]["content"] == "test content"
        mock_aws_client.query.assert_called_once()
```

## Integration Testing

### 1. API Testing

#### Endpoint Testing

```python
# tests/integration/test_api.py
import pytest
from fastapi.testclient import TestClient
from contractai.api import app

client = TestClient(app)

def test_create_agent():
    response = client.post(
        "/api/v1/agents",
        json={
            "name": "test-agent",
            "capabilities": ["monitoring"]
        }
    )
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == "test-agent"
    assert "id" in data
```

#### Service Integration

```python
# tests/integration/test_services.py
import pytest
from contractai.services import AgentService, MonitoringService

class TestServiceIntegration:
    @pytest.fixture
    def services(self):
        agent_service = AgentService()
        monitoring_service = MonitoringService()
        return agent_service, monitoring_service

    def test_agent_monitoring_integration(self, services):
        agent_service, monitoring_service = services

        # Create agent
        agent = agent_service.create_agent("test-agent")

        # Enable monitoring
        monitoring = monitoring_service.enable_monitoring(
            agent_id=agent.id,
            metrics=["cpu", "memory"]
        )

        # Verify integration
        assert monitoring.agent_id == agent.id
        assert monitoring.status == "active"
```

### 2. Database Testing

#### Database Fixtures

```python
# tests/integration/conftest.py
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from contractai.database import Base

@pytest.fixture(scope="session")
def engine():
    return create_engine("sqlite:///./test.db")

@pytest.fixture(scope="session")
def tables(engine):
    Base.metadata.create_all(engine)
    yield
    Base.metadata.drop_all(engine)

@pytest.fixture
def db_session(engine, tables):
    connection = engine.connect()
    transaction = connection.begin()
    Session = sessionmaker(bind=connection)
    session = Session()

    yield session

    session.close()
    transaction.rollback()
    connection.close()
```

## End-to-End Testing

### 1. Workflow Testing

#### Test Scenarios

```python
# tests/e2e/test_workflows.py
import pytest
from contractai.workflows import IncidentResponseWorkflow

class TestIncidentResponse:
    def test_incident_detection_and_response(self):
        # Initialize workflow
        workflow = IncidentResponseWorkflow()

        # Simulate incident
        incident = workflow.detect_incident(
            type="high_cpu",
            severity="critical"
        )

        # Verify response
        assert incident.status == "detected"
        response = workflow.execute_response(incident)
        assert response.status == "resolved"
        assert response.resolution_time < 300  # 5 minutes
```

#### User Journey Tests

```python
# tests/e2e/test_user_journeys.py
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

class TestUserJourney:
    def test_agent_creation_journey(self):
        driver = webdriver.Chrome()
        try:
            # Login
            driver.get("https://app.contractai.com/login")
            driver.find_element(By.ID, "email").send_keys("test@example.com")
            driver.find_element(By.ID, "password").send_keys("password")
            driver.find_element(By.ID, "login-button").click()

            # Create agent
            WebDriverWait(driver, 10).until(
                EC.presence_of_element_located((By.ID, "create-agent"))
            ).click()

            # Fill form
            driver.find_element(By.NAME, "agent-name").send_keys("test-agent")
            driver.find_element(By.NAME, "capabilities").click()
            driver.find_element(By.ID, "submit").click()

            # Verify success
            assert "Agent created successfully" in driver.page_source
        finally:
            driver.quit()
```

### 2. Performance Testing

#### Load Testing

```python
# tests/performance/test_load.py
import locust
from locust import HttpUser, task, between

class ContractAIUser(HttpUser):
    wait_time = between(1, 5)

    @task
    def query_knowledge_base(self):
        self.client.post(
            "/api/v1/knowledge/query",
            json={
                "query": "test query",
                "context": {"environment": "test"}
            }
        )

    @task
    def get_agent_status(self):
        self.client.get(f"/api/v1/agents/{self.agent_id}/status")
```

#### Performance Metrics

```yaml
# Performance Requirements
metrics:
  response_time:
    p95: < 200ms
    p99: < 500ms

  throughput:
    requests_per_second: > 1000

  error_rate:
    maximum: 0.1%

  resource_usage:
    cpu: < 70%
    memory: < 80%
    disk_io: < 1000 IOPS
```

## Security Testing

### 1. Security Scans

#### Automated Scanning

```yaml
# Security Test Configuration
security_tests:
  - type: "dependency_scan"
    tool: "safety"
    schedule: "daily"
    severity_threshold: "high"

  - type: "code_scan"
    tool: "bandit"
    schedule: "on_commit"
    rules: "all"

  - type: "container_scan"
    tool: "trivy"
    schedule: "daily"
    severity_threshold: "critical"
```

#### Penetration Testing

```python
# tests/security/test_penetration.py
import pytest
from security_testing import SecurityTester

class TestSecurity:
    def test_authentication_bypass(self):
        tester = SecurityTester()

        # Test authentication
        result = tester.test_auth_bypass(
            endpoint="/api/v1/agents",
            methods=["GET", "POST"]
        )
        assert result.vulnerabilities == []

        # Test authorization
        result = tester.test_auth_controls(
            endpoint="/api/v1/admin",
            role="user"
        )
        assert result.access_denied
```

### 2. Compliance Testing

#### Compliance Checks

```python
# tests/compliance/test_compliance.py
import pytest
from compliance_testing import ComplianceTester

class TestCompliance:
    def test_data_protection(self):
        tester = ComplianceTester()

        # Test data encryption
        encryption_check = tester.verify_encryption(
            data_type="sensitive",
            storage="database"
        )
        assert encryption_check.passed

        # Test access controls
        access_check = tester.verify_access_controls(
            resource="customer_data",
            role="operator"
        )
        assert access_check.compliant
```

## Test Automation

### 1. CI/CD Integration

#### GitHub Actions Workflow

```yaml
# .github/workflows/test.yml
name: ContractAI Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: [3.12]
        test-type: [unit, integration, e2e]

    steps:
      - uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: ${{ matrix.python-version }}

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements-dev.txt

      - name: Run tests
        run: |
          pytest tests/${{ matrix.test-type }}/
          coverage run -m pytest
          coverage report

      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

### 2. Test Reporting

#### Report Generation

```python
# tools/generate_test_report.py
import pytest
import json
from datetime import datetime

def generate_test_report():
    # Run tests with coverage
    pytest.main([
        "--cov=contractai",
        "--cov-report=json",
        "--junitxml=test-results.xml"
    ])

    # Generate HTML report
    with open("coverage.json") as f:
        coverage_data = json.load(f)

    # Create report
    report = {
        "timestamp": datetime.now().isoformat(),
        "coverage": coverage_data,
        "test_results": parse_junit_xml("test-results.xml")
    }

    # Save report
    with open("test-report.json", "w") as f:
        json.dump(report, f, indent=2)
```

## Best Practices

### 1. Test Development

#### Guidelines

- Write tests before code (TDD)
- Keep tests independent
- Use meaningful assertions
- Maintain test data
- Regular test maintenance

#### Code Quality

- Follow PEP 8
- Use type hints
- Document test cases
- Regular refactoring
- Code review process

### 2. Test Maintenance

#### Maintenance Tasks

- Update test data
- Review test coverage
- Remove obsolete tests
- Update dependencies
- Monitor test performance

#### Continuous Improvement

- Regular test reviews
- Performance optimization
- Coverage analysis
- Test documentation
- Team training

## Additional Resources

### 1. Testing Tools

- [Pytest Documentation](https://docs.pytest.org)
- [Locust Documentation](https://docs.locust.io)
- [Selenium Documentation](https://selenium-python.readthedocs.io)
- [Security Testing Tools](security_tools)

### 2. Learning Resources

- [Testing Best Practices](testing_best_practices)
- [Test Automation Guide](test_automation_guide)
- [Performance Testing Guide](performance_testing_guide)
- [Security Testing Guide](security_testing_guide)

---

_Need help with testing? Contact our QA team at qa@contractai.com or visit our [Testing Portal](https://testing.contractai.com)_
