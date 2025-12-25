
🚀 Feature Flag Manager com Spring Boot
<table align="center"> <tr> <td><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="70"/></td> <td><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg" width="70"/></td> <td><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="70"/></td> <td><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="70"/></td> <td>
  <img src="https://raw.githubusercontent.com/h2database/h2database/master/h2/src/docsrc/html/images/h2-logo.png" width="70"/>
</td>
 </tr> </table>
Sistema completo de gerenciamento de feature flags para controle de funcionalidades em tempo de execução, permitindo ativação/desativação de features sem necessidade de redeploy.

✨ Funcionalidades
✅ API REST completa para gerenciamento de feature flags

✅ Controle granular por usuário específico

✅ Rollout gradual com porcentagem configurável (0-100%)

✅ Cache em memória com Caffeine para alta performance

✅ Banco de dados H2 (dev) e PostgreSQL (prod)

✅ Console H2 para visualização de dados em tempo real

✅ Validações automáticas e tratamento de erros

✅ Facilitador de uso (FeatureFlagManager) para código limpo

🏗 Arquitetura
```
Frontend/API → Spring Boot Controller → Service Layer → Repository → Banco de Dados
                    ↑
              FeatureFlagManager (Facilitador)
                    ↑
            Código da Aplicação (ex: PaymentService)
``` 
🚀 Começando Rápido
Pré-requisitos
```
Java 17+

Maven 3.8+

Docker e Docker Compose (opcional para PostgreSQL)
```

1. Iniciar a Aplicação (H2 - Desenvolvimento)
```
# Compilar
mvn clean compile
```
``` 
# Executar
mvn spring-boot:run
```
2. Testar a API
```
# Verificar saúde da API
curl http://localhost:8080/api/feature-flags/test
```
```
# Criar um feature flag
curl -X POST http://localhost:8080/api/feature-flags \
  -H "Content-Type: application/json" \
  -d '{
    "name": "dark-mode",
    "description": "Modo escuro do aplicativo",
    "enabled": true,
    "targetUsers": "user123,user456",
    "percentageRollout": 50
  }'
```
```
# Verificar status
curl http://localhost:8080/api/feature-flags/check/dark-mode/user123
```

3. Usar PostgreSQL (Opcional)
```
# Iniciar PostgreSQL com Docker

docker-compose up -d
```
```
# Atualizar application.properties para usar PostgreSQL
# spring.datasource.url=jdbc:postgresql://localhost:5432/featureflagdb
```
📊 Monitoramento

H2 Console: http://localhost:8080/h2-console

JDBC URL: jdbc:h2:mem:featureflagdb

Usuário: sa

Senha: (deixe em branco)

API Endpoints:
```
GET    /api/feature-flags                     # Listar todos os flags
GET    /api/feature-flags/{id}               # Buscar por ID
POST   /api/feature-flags                    # Criar novo flag
PATCH  /api/feature-flags/{id}/toggle        # Ativar/desativar
DELETE /api/feature-flags/{id}               # Remover flag

GET    /api/feature-flags/check/{name}       # Verificar status geral
GET    /api/feature-flags/check/{name}/{user}# Verificar para usuário específico
GET    /api/feature-flags/status             # Status de todos os flags
GET    /api/feature-flags/test               # Teste de saúde
```
🔧 Configuração
application.properties
properties
```
# Server
server.port=8080
spring.application.name=feature-flag-manager
```
```
# Database (H2 - Development)
spring.datasource.url=jdbc:h2:mem:featureflagdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
```
```
# H2 Console
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```
```
# JPA
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```
```
# Cache
spring.cache.type=caffeine
spring.cache.caffeine.spec=maximumSize=100,expireAfterWrite=60s
```
```
# Best Practices
spring.jpa.open-in-view=false
PostgreSQL Configuration (Produção)
properties
spring.datasource.url=jdbc:postgresql://localhost:5432/featureflagdb
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
```

📁 Estrutura do Projeto
```
src/main/java/com/hyus4ki/
├── FeatureFlagManagerApplication.java      # Classe principal
├── config/
│   └── CacheConfig.java                    # Configuração de cache
├── controller/
│   └── FeatureFlagController.java          # API REST endpoints
├── dto/
│   ├── FeatureFlagDTO.java                 # Data Transfer Object
│   ├── FeatureFlagRequest.java             # Request DTO
│   └── FeatureFlagResponse.java            # Response DTO
├── entity/
│   └── FeatureFlag.java                    # Entidade JPA
├── handler/
│   └── GlobalExceptionHandler.java         # Tratamento de exceções
├── repository/
│   └── FeatureFlagRepository.java          # Interface JPA Repository
├── service/
│   ├── FeatureFlagService.java             # Lógica de negócio
│   └── FeatureFlagManager.java             # Facilitador para uso no código
└── example/
    └── ExampleService.java                 # Exemplo de uso
```
🎯 Casos de Uso
1. Rollout Gradual (A/B Testing)
```
# Liberar feature para 30% dos usuários
curl -X POST http://localhost:8080/api/feature-flags \
  -H "Content-Type: application/json" \
  -d '{
    "name": "novo-checkout",
    "description": "Novo fluxo de checkout",
    "enabled": true,
    "percentageRollout": 30
  }'
  ```
2. Usuários Específicos (Beta Testers)
```
# Feature apenas para beta testers
curl -X POST http://localhost:8080/api/feature-flags \
  -H "Content-Type: application/json" \
  -d '{
    "name": "beta-feature",
    "description": "Feature para beta testers",
    "enabled": true,
    "targetUsers": "beta1,beta2,beta3",
    "percentageRollout": 100
  }'
```
3. Combinação de Estratégias
```
# VIPs + 50% dos demais usuários
curl -X POST http://localhost:8080/api/feature-flags \
  -H "Content-Type: application/json" \
  -d '{
    "name": "vip-early-access",
    "description": "Acesso antecipado para VIPs",
    "enabled": true,
    "targetUsers": "vip_user,premium_user",
    "percentageRollout": 50
  }'
```
💻 Uso no Código da Aplicação
```
@Service
public class PaymentService {
    
    @Autowired
    private FeatureFlagManager featureFlagManager;
    
    public void processPayment(String userId, double amount) {
        // Nova funcionalidade com rollout
        if (featureFlagManager.isEnabledForUser("novo-pix", userId)) {
            processWithPix(userId, amount);
        } else {
            processTraditional(userId, amount);
        }
        
        // Funcionalidade condicional
        featureFlagManager.executeIfEnabled("send-receipt", () -> {
            sendReceiptEmail(userId, amount);
        });
        
        // Valores configuráveis por feature flag
        int maxRetries = featureFlagManager.getValue(
            "payment-max-retries",
            5,  // valor se habilitado
            3   // valor se desabilitado
        );
    }
}
```
🔍 Exemplo de Logs
```
2025-12-25 20:23:47.160  INFO - Feature criada: test-simple
2025-12-25 20:24:40.413  INFO - Feature criada: rollout-50
2025-12-25 20:25:07.055  INFO - Feature criada: vip-only
```
🧪 Testando Cenários
```
# Testar rollout 50%
for i in {1..10}; do
  curl -s "http://localhost:8080/api/feature-flags/check/rollout-50/user$i"

# Testar usuários específicos
curl "http://localhost:8080/api/feature-flags/check/vip-only/vip1"
curl "http://localhost:8080/api/feature-flags/check/vip-only/regular_user"

# Monitorar status geral
watch -n 1 'curl -s http://localhost:8080/api/feature-flags/status | jq'
``` 
🐳 Docker Compose para Produção
```
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: feature-flag-postgres
    environment:
      POSTGRES_DB: featureflagdb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  app:
    build: .
    container_name: feature-flag-app
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/featureflagdb
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: postgres
    ports:
      - "8080:8080"
    depends_on:
      - postgres

volumes:
  postgres_data:
```


🚨 Tratamento de Erros
O sistema inclui tratamento abrangente de erros:

```
409 Conflict - Nome de feature já existe

404 Not Found - Feature não encontrada

400 Bad Request - Validação falhou

500 Internal Server Error - Erro inesperado
```

🔐 Considerações de Segurança
Validação de inputs em todos os endpoints

Proteção contra SQL Injection (JPA)

Cache com expiração automática

Configurações sensíveis via environment variables

### Desenvolvido com ❤️ e ☕ por Pablo Carvalho

📧 Contato: devpablocarvalho@gmail.com
🔗 LinkedIn: www.linkedin.com/in/pablo-carvalho-140255260