<h1 align="center"> Security Scripts</h1>

<p align="center">
  Scripts e provas de conceito desenvolvidos em pesquisas de segurança e bug bounty.<br>
  Automação, exploração e ferramentas de apoio — em Python.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-35E0C9?style=flat-square&logo=python&logoColor=35E0C9&labelColor=0A0F17">
  <img src="https://img.shields.io/badge/Foco-Web_%26_API-F5B84E?style=flat-square&labelColor=0A0F17">
  <img src="https://img.shields.io/badge/Área-Offensive_Security-F2685A?style=flat-square&labelColor=0A0F17">
</p>

---

##  Scripts

| Script | Categoria | Descrição |
|---|---|---|
| [`otp_bypass.py`](./otp_bypass.py/) | Business Logic | Bypass de OTP testando todo o range `000000–999999` via injeção de array |

> Mais scripts e ferramentas sendo adicionados conforme novas pesquisas.

---

##  Estrutura

```
scripts/
├── README.md
└── otp_bypass.py/
    └── otp_bypass.md            # explicação da falha, impacto e correção
```

Cada script fica dentro de `scripts`, com um `README.md` explicando a
vulnerabilidade, o funcionamento e a correção recomendada.

---

##  Como usar

```bash
git clone https://github.com/V1z4rdExec/scripts.git
cd scripts
pip install -r requirements.txt   # ou: pip install requests
```

Cada script tem instruções de uso no seu próprio README.

---

##  Stack

<p>
  <img src="https://img.shields.io/badge/Python-0A0F17?style=flat-square&logo=python&logoColor=35E0C9">
  <img src="https://img.shields.io/badge/Requests-0A0F17?style=flat-square&logo=python&logoColor=F5B84E">
  <img src="https://img.shields.io/badge/Burp_Suite-0A0F17?style=flat-square&logo=burpsuite&logoColor=F5B84E">
</p>

---

<p align="center"><sub> por <a href="https://github.com/V1z4rdExec">V1z4rdExec</a></sub></p>
