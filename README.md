# analise-alertas-siem
# Case – Investigação de Alerta em SIEM

## 1. Visão Geral
Um alerta foi gerado no SIEM indicando possível execução de software malicioso em ambiente corporativo.

## 2. Cenário
O alerta envolvia:
- Processo desconhecido
- Execução em host interno
- Usuário legítimo associado

---

## 3. Análise Técnica

### Identificação do Processo
Foi identificado o processo:

    cudominer.exe

Esse tipo de aplicação é comumente associado à mineração de criptomoeda.

---

### Contexto de Execução
- Usuário: chris  
- Host: HR_02  

A execução não estava alinhada com o perfil do usuário.

---

### Validação
A análise indicou que o processo não fazia parte de softwares autorizados no ambiente.

---

## 4. Correlação (Visão do Ataque)

1. Execução de binário suspeito  
2. Uso de recurso da máquina  
3. Possível mineração não autorizada  

---

## 5. Análise de Risco

Riscos identificados:
- Uso indevido de recursos
- Possível entrada inicial de malware
- Persistência não verificada

---

## 6. Conclusão

O alerta foi classificado como verdadeiro positivo, indicando atividade maliciosa no endpoint.

Ações recomendadas:
- Remoção do binário
- Verificação de persistência
- Análise de origem da execução

---

## 7. Habilidades Demonstradas

- Análise em SIEM  
- Validação de Alertas  
- Investigação de Processos  
