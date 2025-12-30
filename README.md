# Jornada Machine Learning: Semana 3
## Árvores de Decisão, Entropia e Controle de Complexidade

> **Foco:** Entender a natureza não-linear das Árvores de Decisão e dominar o trade-off entre Viés e Variância ajustando a profundidade da árvore (Pruning).

---

### Objetivos de Aprendizado
- [x] Compreender a estrutura de **Nós e Folhas** e como a árvore "fatia" o espaço de dados.
- [x] Identificar o risco de **Overfitting** em árvores profundas (memorização de ruído).
- [x] Identificar o risco de **Underfitting** em árvores rasas (incapacidade de capturar padrões).
- [x] Construir e interpretar a **Curva de Validação** (Validation Curve) para achar o ponto ótimo (`max_depth`).
- [x] Tomar decisões de **Interpretabilidade vs. Performance** para diferentes stakeholders.

---

### Stack Tecnológico
* **Modelo:** `DecisionTreeClassifier` (Scikit-Learn).
* **Análise:** Loop de validação (Treino vs Teste em range de profundidades).
* **Visualização:** `matplotlib` para plotar as curvas de aprendizado.

---

### O Experimento

Utilizamos um dataset sintético complexo para testar como a profundidade da árvore afeta a generalização.

#### Resultados da Curva de Validação
Rodamos um loop de `max_depth=1` até `20`.

1.  **Profundidade 1-2 (Underfitting):** O modelo foi simplista demais. Performance ruim no Treino e no Teste.
2.  **Profundidade 15+ (Overfitting):** Acurácia de Treino chegou a ~100%, mas o Teste estagnou ou piorou. O "Gap" (diferença) explodiu, indicando memorização.
3.  **Profundidade 9 (Sweet Spot):** O ponto de equilíbrio escolhido.
    * **Acurácia Teste:** 88.5% (Máxima eficiência).
    * **Gap:** Baixo (~9%), indicando boa generalização.

---

### Decisão de Negócio (Case Jurídico vs Risco)

Foi adotada uma estratégia híbrida para entrega do modelo:
* **Para Automação (Risco):** Modelo Otimizado (Depth 9) para maximizar detecção de fraude.
* **Para Explicação (Jurídico):** Modelo Simplificado (Depth 3) para garantir clareza nas justificativas de recusa (Explainability), aceitando uma leve perda de precisão em troca de transparência.