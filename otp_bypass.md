<h1 align="center"> OTP Array Bypass</h1>

<p align="center">
  Bypass de verificação de OTP explorando falha de validação de tipo.<br>
  Testa <b>1.000.000</b> de combinações em <b>uma única requisição</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-35E0C9?style=flat-square&logo=python&logoColor=35E0C9&labelColor=0A0F17">
  <img src="https://img.shields.io/badge/Classe-Business_Logic-F5B84E?style=flat-square&labelColor=0A0F17">
  <img src="https://img.shields.io/badge/Impacto-Account_Takeover-F2685A?style=flat-square&labelColor=0A0F17">
</p>

---

##  Como funciona

```
┌────────────────────────────────────────────────────────┐
│  Esperado:  { "otp": "123456" }          ← string      │
│  Enviado:   { "otp": ["000000", ...,     ← array com   │
│                        "999999"] }        TODO o range │
└────────────────────────────────────────────────────────┘
```

**1.** Gera todos os códigos possíveis de `000000` a `999999`, com zeros à esquerda:

```python
[f"{i:06d}" for i in range(1_000_000)]
# → ['000000', '000001', '000002', ..., '999999']
```

**2.** Injeta o array inteiro no campo `otp` de uma única requisição:

```json
{ "otp": ["000000", "000001", "...", "999999"] }
```

**3.** Sem validação de tipo, o backend **itera o array** e aceita quando o código
correto aparece — cobrindo 1 milhão de tentativas em uma requisição, sem esbarrar
em rate limit por tentativa.

---

##  A falha

| | |
|---|---|
| **Tipo** | Business Logic — Improper Input Type Validation |
| **Causa** | O servidor espera uma `string`, mas aceita um `array` sem checar o tipo |
| **Efeito** | 1.000.000 de tentativas colapsadas em **1 requisição** |
| **Resultado** | Bypass completo da verificação por OTP |

---

##  Correção

-  Validar o **tipo** do campo no servidor — rejeitar `array` onde se espera `string`
-  Aplicar **rate limiting** e bloqueio após *N* tentativas
-  Limitar o **tamanho do corpo** da requisição
-  Invalidar o OTP após a primeira tentativa incorreta

---

##  Uso

```bash
pip install requests
python3 otp_array_bypass.py
```

> Ajuste `URL`, `TOKEN` e `OTP_LENGTH` conforme o alvo.

---

<p align="center"><sub>por (V1z4rdExec)</sub></p>
