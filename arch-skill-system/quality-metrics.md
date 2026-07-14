# Quality Metrics Reference

## Thresholds por Camada

### Coverage
| Camada | Statements | Branches | Functions | Lines |
|--------|-----------|---------|-----------|-------|
| Domain (Entities, VOs, Aggregates) | ≥ 90% | ≥ 85% | ≥ 95% | ≥ 90% |
| Application (Use Cases) | ≥ 80% | ≥ 75% | ≥ 90% | ≥ 80% |
| Infrastructure | ≥ 60% | ≥ 55% | ≥ 70% | ≥ 60% |
| Total projeto | ≥ 75% | ≥ 70% | ≥ 80% | ≥ 75% |

### Complexity
| Métrica | Green | Yellow | Red |
|---------|-------|--------|-----|
| Cyclomatic Complexity | ≤ 5 | 6-10 | > 10 |
| Cognitive Complexity | ≤ 8 | 9-15 | > 15 |
| Linhas por função | ≤ 20 | 21-40 | > 40 |
| Linhas por arquivo | ≤ 200 | 201-400 | > 400 |
| Parâmetros por função | ≤ 3 | 4-5 | > 5 |

### Coupling
| Métrica | Green | Yellow | Red |
|---------|-------|--------|-----|
| Fan-in (afferent coupling) | — | — | Deve ser analisado contextualmente |
| Fan-out (efferent coupling) | ≤ 5 | 6-10 | > 10 |
| Ciclos no grafo | 0 | — | > 0 = CRÍTICO |
| Instability (Domain) | I ≤ 0.3 | — | > 0.3 |
| Instability (Infrastructure) | I ≥ 0.7 | — | < 0.7 |

### Duplication
| Nível | Green | Yellow | Red |
|-------|-------|--------|-----|
| Token duplication | ≤ 3% | 3-5% | > 5% |
| Min tokens para detectar | 50 | — | — |

### Tech Debt
| Métrica | Green | Yellow | Red |
|---------|-------|--------|-----|
| Debt ratio | ≤ 3% | 3-7% | > 7% |
| Critical issues | 0 | — | > 0 |
| Blocker issues | 0 | — | > 0 |

---

## Fórmulas

### Instability (Martin)
```
I = Ce / (Ca + Ce)
Ce = Efferent Coupling (dependências que saem)
Ca = Afferent Coupling (dependências que entram)
I = 0.0 → maximamente estável
I = 1.0 → maximamente instável
```

### Abstractness (Martin)
```
A = Na / Nc
Na = número de classes/interfaces abstratas no componente
Nc = número total de classes/interfaces no componente
```

### Distance from Main Sequence
```
D = | A + I - 1 |
D = 0 → na Main Sequence (ideal)
D → 1 → Zone of Pain (I=0, A=0) ou Zone of Uselessness (I=1, A=1)
```

### Test Coverage Quality Score
```
Score = (Statements * 0.3 + Branches * 0.4 + Functions * 0.3) / 100
Bônus: +10% se testes de arquitetura 100% passando
Penalidade: -20% se qualquer módulo Domain < 70%
```

---

## Stack de Ferramentas Recomendadas

### TypeScript/Node.js
```
Coverage:     nyc / jest --coverage / c8
Complexity:   eslint-plugin-complexity / SonarQube
Coupling:     madge / dependency-cruiser
Duplication:  jscpd
Architecture: dependency-cruiser (rules) / custom AST scripts
Tech Debt:    SonarQube / CodeClimate
```

### Python
```
Coverage:     pytest-cov
Complexity:   radon / flake8-cognitive-complexity
Coupling:     pydeps
Architecture: import-linter
```

### Java
```
Coverage:     JaCoCo
Architecture: ArchUnit (testes de arquitetura em código)
Complexity:   SonarQube / SpotBugs
```

### Go
```
Coverage:     go test -cover
Architecture: go-cleanarch
```

---

## CI/CD Integration

```yaml
# .github/workflows/quality.yml
quality:
  steps:
    - name: Tests with Coverage
      run: |
        npm test -- --coverage
        # Fail se coverage < threshold
        npx nyc check-coverage --lines 75 --branches 70 --functions 80

    - name: Architecture Rules
      run: npx depcruise --config .dependency-cruiser.json src/

    - name: Complexity Check
      run: npx eslint src --rule '{"complexity": ["error", 10]}'

    - name: Duplication Check
      run: npx jscpd src/ --min-tokens 50 --threshold 5

    - name: Upload Coverage Report
      uses: codecov/codecov-action@v3
```

---

## Interpretação dos Resultados

### Quando a cobertura é alta mas o código é frágil:
- Testes testam implementação, não comportamento
- Testes sem asserções significativas
- Muitos testes "felizes", poucos testes de borda
- **Fix**: Revisar se testes falham quando a lógica é alterada

### Quando complexidade sobe gradualmente:
- Acumulação de condicionais inline
- Falta de decomposição ao adicionar features
- **Fix**: Regra dos "dois strikes" — na segunda vez que adicionar um if a uma função, decompor

### Quando acoplamento cresce:
- God Classes que sabem demais
- Feature Envy — classe usa mais métodos de outra do que os próprios
- **Fix**: Mover comportamento para onde os dados estão (Tell, Don't Ask)
