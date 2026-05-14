---
name: test-best-practices
description: 测试代码质量最佳实践 — F.I.R.S.T/AAA/Page Object 等核心模式与反模式
---
# TEST_BEST_PRACTICES — 测试代码质量最佳实践

## 触发条件（何时使用本 skill）

- 编写或审查测试代码时
- 优化测试结构和可维护性时
- 解决 Flaky Test 问题时
- 设计测试数据管理策略时
- 建立测试编码规范时

## 核心概念

### 1. F.I.R.S.T 原则

测试代码应遵循的五个核心原则：

- **Fast（快速）**：测试应尽可能快，单元测试应在毫秒级完成
- **Independent（独立）**：每个测试相互独立，无执行顺序依赖
- **Repeatable（可重复）**：无论在何种环境、何时执行，结果都一致
- **Self-Validating（自验证）**：测试自己判断通过或失败，无需人工判断
- **Timely（及时）**：测试代码与生产代码同步编写（TDD 或紧随其后）

**常见违规**：
```python
# 违反 Independent - 测试间有状态依赖
class TestOrder:
    def test_create_order(self):
        self.order_service.create(...)
    
    def test_update_order(self):  # 依赖前一个测试创建的数据
        self.order_service.update(self.order_id)  # 假设上一测试的 ID

# 违反 Repeatable - 依赖外部时间
def test_session_expired(self):
    assert is_expired(some_date)  # 结果随时间变化
```

---

### 2. AAA 模式 / Given-When-Then

**AAA 模式（Arrange-Act-Assert）**：
```python
# Arrange - 准备测试数据和前置条件
user_repo = InMemoryUserRepository()
user = User(id=1, name="Alice", email="alice@example.com")
user_repo.save(user)

# Act - 执行被测操作
result = user_repo.find_by_id(1)

# Assert - 验证结果
assert result.name == "Alice"
```

**Given-When-Then（BDD 风格）**：
```python
def test_withdraw_amount_exceeds_balance(self):
    # Given - 账户有 100 元
    account = Account(balance=Money(100))
    
    # When - 尝试取款 150 元
    with pytest.raises(InsufficientFundsError):
        account.withdraw(Money(150))
    
    # Then - 余额仍为 100 元
    assert account.balance == Money(100)
```

**最佳实践**：
- 一个测试只验证一个行为
- AAA 三个部分各占一行注释，增加可读性
- Act 部分应尽可能简洁

---

### 3. Test Data Management

#### 3.1 Test Data Builder

```python
# 不使用 Builder - 创建复杂对象繁琐
user = User(
    id=1,
    name="Alice",
    email="alice@example.com",
    phone="+86-138-0000-0000",
    address=Address(...),
    preferences=Preferences(...),
    created_at=datetime.now(),
    status=UserStatus.ACTIVE
)

# 使用 Builder - 流式构建，按需覆盖
user = UserBuilder() \
    .with_id(1) \
    .with_name("Alice") \
    .with_email("alice@example.com") \
    .with_status(UserStatus.ACTIVE) \
    .build()
```

#### 3.2 Test Data Factory

```python
# Factory - 批量生成测试数据
class UserFactory:
    @staticmethod
    def create_user(**overrides):
        defaults = {
            'id': generate_id(),
            'name': f"User_{random_string(8)}",
            'email': f"test_{random_string(8)}@example.com",
            'status': UserStatus.ACTIVE
        }
        defaults.update(overrides)
        return User(**defaults)

# 使用
active_users = [UserFactory.create_user() for _ in range(10)]
vip_users = [UserFactory.create_user(status=UserStatus.VIP) for _ in range(5)]
```

#### 3.3 Test Fixture

```python
# pytest fixture 最佳实践
@pytest.fixture
def user_repository():
    """提供干净的 repository 实例"""
    return InMemoryUserRepository()

@pytest.fixture
def sample_user():
    """提供标准样本用户"""
    return UserBuilder().with_name("TestUser").build()

# 带 teardown 的 fixture
@pytest.fixture
def transaction(db_connection):
    txn = db_connection.begin()
    yield txn
    txn.rollback()  # 测试后清理

# session-scoped fixture 避免重复创建
@pytest.fixture(scope="session")
def test_config():
    return load_config("test_config.yaml")
```

---

### 4. Test Fixture 管理最佳实践

| 实践 | 说明 |
|------|------|
| 最小化 fixture 作用域 | 优先用 `function` 作用域，按需扩大 |
| 避免隐式全局状态 | 不要在 fixture 中修改全局变量 |
| 显式声明依赖 | 在 fixture 函数参数中声明依赖 |
| 清理副作用 | 使用 yield 或 addfinalizer 确保清理 |
| 避免文件路径硬编码 | 用 `tmp_path` fixture 获取临时目录 |
| 数据库 fixture 策略 | 每个测试用独立事务回滚，或用独立数据库 |

---

### 5. Docker 测试环境

```yaml
# docker-compose.test.yml
version: '3.8'
services:
  app:
    build: .
    depends_on:
      - db
      - redis
    environment:
      - DATABASE_URL=postgresql://test:test@db:5432/testdb
      - REDIS_URL=redis://redis:6379/1

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: testdb
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test

  redis:
    image: redis:7-alpine
```

```python
# 测试中使用 Docker
import docker
from docker.errors import ContainerError

@pytest.fixture(scope="module")
def postgres_container():
    client = docker.from_env()
    container = client.containers.run(
        "postgres:15",
        environment={"POSTGRES_DB": "test", "POSTGRES_PASSWORD": "test"},
        ports={"5432/tcp": 5432},
        detach=True
    )
    yield container
    container.remove(force=True)
```

**最佳实践**：
- 测试镜像和生产镜像使用相同的 Dockerfile
- 使用 `depends_on` + `condition: service_healthy` 确保服务就绪
- 测试完成后立即清理容器

---

### 6. Flaky Test 管理

**Flaky Test 定义**：非确定性测试，有时通过有时失败。

**分类**：

| 类型 | 特征 | 原因 |
|------|------|------|
| 环境相关 | 在特定 CI 环境失败 | 时区、文件系统、并发 |
| 数据相关 | 依赖特定数据状态 | 测试数据被污染 |
| 时序相关 | 偶发性超时、竞态条件 | 异步操作、网络延迟 |
| 资源相关 | 内存不足、端口冲突 | 并发执行、资源泄漏 |

**检测方法**：
```python
# 重复执行检测 flaky
import subprocess

def test_detect_flakiness(test_name, runs=10):
    failures = 0
    for _ in range(runs):
        result = subprocess.run(["pytest", test_name, "-q"], capture_output=True)
        if result.returncode != 0:
            failures += 1
    flaky_rate = failures / runs
    if flaky_rate > 0.1:  # 超过 10% 失败率
        return True
    return False
```

**修复策略**：
1. **时序问题**：增加 timeout，用 `pytest-flaky` 标记并修复
2. **数据污染**：使用 fixture + transaction rollback 隔离
3. **并发问题**：添加锁或串行执行关键测试
4. **环境问题**：固定 seed、使用 mock 替代真实服务

**管理流程**：
```python
# 用 pytest-rerunfailures + 告警
# conftest.py
def pytest_configure(config):
    config.addinivalue_line("markers", "flaky: mark test as flaky")

# 标记已知 flaky 测试
@pytest.mark.flaky(reruns=3, reruns_delay=1)
def test_sometimes_fails():
    ...
```

---

### 7. 测试覆盖率标准

| 级别 | 覆盖率指标 | 说明 |
|------|-----------|------|
| 基础 | 行覆盖率 >70% | 防止明显错误 |
| 良好 | 行覆盖率 >85%，分支覆盖率 >75% | 覆盖主要路径 |
| 优秀 | 行覆盖率 >95%，分支覆盖率 >90% | 高可维护性要求 |
| 过度 | 追求 100% 覆盖 | 可能导致为覆盖而覆盖 |

**覆盖率陷阱**：
- 100% 覆盖不等于 100% 测试质量
- 过度关注覆盖率会催生"无效测试"
- 重点测试复杂业务逻辑和边界条件

**推荐工具**：pytest-cov, coverage.py, JaCoCo (Java)

---

### 8. 测试代码质量标准

| 标准 | 描述 |
|------|------|
| 可读性 | 测试即文档，命名清晰，无需注释也能理解 |
| 可维护性 | 测试失败时能快速定位问题代码 |
| 独立性 | 无共享可变状态，测试间互不影响 |
| 真实性 | 测试使用真实的业务逻辑，而非镜像实现 |
| 单一职责 | 每个测试函数只验证一个行为 |
| 快速执行 | 单元测试 <200ms，集成测试 <5s |

**代码审查检查项**：
- [ ] 测试名称描述了被测行为而非实现
- [ ] 测试数据通过 Builder/Factory 创建
- [ ] 没有 `sleep()` 或硬编码超时
- [ ] 没有直接操作生产数据库
- [ ] 错误消息包含足够上下文信息
- [ ] 敏感数据（密码、Token）用环境变量或 mock

---

### 9. Page Object / Screenplay 模式

#### Page Object 模式

```python
# page_objects/login_page.py
class LoginPage:
    def __init__(self, driver):
        self.driver = driver
    
    @property
    def username_input(self):
        return self.driver.find_element(By.ID, "username")
    
    @property
    def password_input(self):
        return self.driver.find_element(By.ID, "password")
    
    @property
    def submit_button(self):
        return self.driver.find_element(By.CSS_SELECTOR, "button[type='submit']")
    
    def login(self, username, password):
        self.username_input.send_keys(username)
        self.password_input.send_keys(password)
        self.submit_button.click()
        return DashboardPage(self.driver)
```

**优点**：
- UI 变更只需修改 Page Object
- 测试代码与页面实现解耦
- 便于共享常用操作

#### Screenplay 模式

```python
# 更适合复杂场景的能力导向设计
class BrowseProducts(Ability):
    pass

class ViewProduct(Task):
    def __init__(self, product_id):
        self.product_id = product_id
    
    def perform_as(self, actor):
        actor.attempts_to(
            Navigate.to_product_page(self.product_id),
            WaitFor.element(".product-detail")
        )
        return ProductDetails.from_page(actor)
```

**选择建议**：
- Page Object：UI 相对稳定，页面数量适中
- Screenplay：复杂用户流程，多角色交互，长期维护

---

### 10. 常见测试反模式

| 反模式 | 描述 | 后果 |
|--------|------|------|
| **God Test** | 一个测试包含所有验证逻辑 | 难以定位失败原因，测试极慢 |
| **Test Before Parse** | 用测试来验证内部实现细节 | 测试脆弱，重构即坏 |
| **Lying Test** | 假装测试通过，实际未测核心逻辑 | 虚假安全感 |
| **Local Hero** | 测试依赖本地环境特定状态 | CI 失败率高 |
| **Happy Path Only** | 只测试正常流程，不测异常 | 遗漏大量 bug |
| **Copy-Paste Testing** | 大量重复测试代码 | 维护成本高，一改全改 |
| **Implementation Testing** | 测试函数的内部实现而非行为 | 降低代码重构自由度 |
| **Sleepy Test** | 用 `time.sleep()` 等待异步操作 | 测试执行慢，且不可靠 |

**示例**：
```python
# God Test - 违反单一职责
def test_everything_about_user():
    user = create_user()
    assert user.name == "Alice"
    assert user.email == "alice@example.com"
    update_user(user)
    assert user.status == "updated"
    delete_user(user)
    assert get_user(user.id) is None

# 应该拆分为三个独立测试
def test_create_user():
    ...

def test_update_user():
    ...

def test_delete_user():
    ...
```

---

### 11. Mock/Stub/Fake 策略

| 类型 | 用途 | 示例 |
|------|------|------|
| **Mock** | 验证交互行为（调用次数、顺序、参数） | `mock_user_repo.save.assert_called_once()` |
| **Stub** | 提供预设响应的假实现 | `stub_calculator.calculate(x) returns 42` |
| **Fake** | 轻量级真实实现（内存数据库） | `InMemoryUserRepository` |

**最佳实践**：
- Mock 网络调用、第三方服务、外部系统
- 不要 Mock 值对象（dict, list, datetime）
- 优先用 Fake（内存实现）而非 Mock（验证实现细节）
- 用 Stub 提供复杂依赖的预设数据

```python
# Mock 示例 - 验证交互
def test_order_service_sends_confirmation_email(order_service, email_gateway):
    order = create_sample_order()
    order_service.confirm(order)
    
    email_gateway.send.assert_called_once_with(
        to=order.customer_email,
        subject="Order Confirmed",
        body=ANY
    )

# Stub 示例 - 提供预设响应
def test_calculate_discount(stub_price_service):
    stub_price_service.get_price(product_id=1).returns(Money(100))
    discount = calculator.calculate_discount(product_id=1)
    assert discount == Money(20)

# Fake 示例 - 轻量实现
class InMemoryUserRepository(UserRepository):
    def __init__(self):
        self._users = {}
    
    def save(self, user):
        self._users[user.id] = user
    
    def find_by_id(self, user_id):
        return self._users.get(user_id)
```

## 工具推荐

| 类别 | 工具 |
|------|------|
| 测试框架 | pytest, unittest, Jest, JUnit 5, RSpec |
| Mock | pytest-mock, unittest.mock, Mockito, FakeIt |
| 覆盖率 | pytest-cov, coverage.py, JaCoCo |
| Docker | docker-compose, Testcontainers |
| Fixture | pytest-fixture, Factory Boy, Faker |
| Flaky 管理 | pytest-rerunfailures, Flaky |
| CI 集成 | GitHub Actions, GitLab CI, Jenkins |

## 避坑指南/常见错误

1. **滥用 Mock**：Mock 所有依赖，导致测试与实现紧耦合
2. **过度追求覆盖率**：100% 覆盖率不等于高质量
3. **Fixture 作用域过大**：session-scoped fixture 导致测试间状态污染
4. **硬编码时间**：使用 `datetime.now()` 导致测试时间敏感
5. **忽略异常测试**：只测 happy path，不测边界和异常
6. **测试中的魔法数字**：不用 magic number，用常量或配置
7. **忽视测试执行速度**：CI 超过 30 分钟会拖慢开发节奏
8. **重复创建测试数据**：未使用 factory 导致大量重复代码

## 验证方法

1. **代码审查**：对照本 skill 的检查清单审查测试代码
2. **覆盖率报告**：运行 `pytest --cov` 检查覆盖率
3. **Flaky 检测**：运行 `pytest --reruns 5` 检测 flaky 测试
4. **CI 验证**：确保测试在干净 CI 环境中全部通过
5. **性能基准**：记录测试套件执行时间，设置回归告警阈值
