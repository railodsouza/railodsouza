# ⚙️ Raílo Gléria

**`Logística & Supply Chain • Controladoria • Economia Aplicada • Engenharia de Dados`**

Transformo operações físicas complexas e dados financeiros dispersos em **arquiteturas analíticas auditáveis, automatizadas e orientadas à margem**. Onde a operação tradicional enxerga apenas planilhas isoladas e intuição, eu projeto modelos matemáticos, bancos de dados relacionais e pipelines de decisão.

<p align="left">
  <a href="https://www.linkedin.com/in/railo-gleria-b967827a">
    <img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/railodsouza?tab=repositories">
    <img alt="Repositórios" src="https://img.shields.io/badge/Portfólio-Explorar_Projetos-F59E0B?style=for-the-badge&logo=github&logoColor=black"/>
  </a>
</p>

---

### 🧠 Arquitetura de Pensamento & Domínio

```python
from dataclasses import dataclass
from typing import Dict, List

@dataclass(frozen=True)
class OperationalIntelligence:
    """
    Framework transversal aplicado a operações logísticas, frotas, 
    controladoria financeira e auditoria de dados.
    """
    filosofia: str = "O que não é medido em tempo real e modelado matematicamente vira prejuízo invisível."

    def pilares_de_atuacao(self) -> Dict[str, str]:
        return {
            "Engenharia_de_Custos": "Modelagem de P&L, ponto de equilíbrio (Break-even) e precificação dinâmica",
            "Governanca_e_SLA": "Arquitetura de KPIs críticos (OTIF, OTD, Lead Time, Load Factor, Custo/KM)",
            "Integridade_de_Dados": "Substituição de controles manuais por bancos relacionais e trilhas auditáveis",
            "Automacao_Operacional": "Torre de controle preventiva, gatilhos imutáveis e pipelines de BI"
        }

    def ecossistema_tecnico(self) -> Dict[str, List[str]]:
        return {
            "Dados_e_Modelagem": ["Python (Pandas, NumPy)", "SQL (PostgreSQL)", "Excel Avançado / VBA"],
            "Automacao_e_Cloud": ["Google Apps Script", "Docker", "Git / GitHub"],
            "BI_e_Corporativo": ["Power BI", "SAP (Controladoria/Finanças)", "ERP / WMS / TMS"]
        }

if __name__ == "__main__":
    core = OperationalIntelligence()
    assert core.filosofia is not None
